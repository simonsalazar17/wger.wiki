# Testing, Defects, and Design

## Part 1: Coverage Baseline

Coverage.py measured **line coverage**; branch coverage was not enabled. The original baseline was **91%**. After adding characterization tests, coverage measured **92%**. Coverage shows which lines ran, not whether tests asserted their results.

```mermaid
flowchart LR
    A["Baseline<br/>91% line coverage"] -->|Added characterization tests| B["New run<br/>92% line coverage"]
```

The latest full run attempted 2,261 tests: 36 were skipped and one errored because `test_sync_exercises` could not resolve `wger.de` without network/DNS access. The focused characterization tests passed.

## Part 2: Characterization Tests

I added tests for three previously uncovered components. Each test group covers normal behavior, a boundary, and an error or failure path.

**AllowRegisterUser**: controls who can register through the API, so mistakes affect access and security.

**setup_periodic_tasks**: schedules exercise synchronization and caching jobs, which keep important app data current.

The USDA import command brings nutrition data into the database and handles external files and malformed records.

```mermaid
flowchart TD
    P["AllowRegisterUser"] --> P1["Registration allowed"]
    P --> P2["Registration denied / anonymous"]
    P --> P3["Missing profile"]

    T["setup_periodic_tasks"] --> T1["All jobs enabled"]
    T --> T2["All jobs disabled"]
    T --> T3["Scheduler error"]

    U["USDA import command"] --> U1["Valid archive"]
    U --> U2["Empty archive"]
    U --> U3["Malformed or incomplete records"]
```


- **`AllowRegisterUser`** — registration allowed, denied, anonymous, and missing-profile behavior.
- **`setup_periodic_tasks`** — all jobs enabled, all disabled, and scheduler registration failure.
- **USDA import command** — valid archive, empty archive, and malformed or incomplete records.

The tests are in `wger/core/tests/test_api_permission_characterization.py`, `wger/exercises/tests/test_task_characterization.py`, and `wger/nutrition/tests/test_import_usda_products.py`. They describe observed behavior; no production code changed for this part.

## Part 3: Red, Green, Refactor

A characterization test revealed that `AllowRegisterUser` raised `AttributeError` when an authenticated user had no `userprofile`. The red test reproduced the failure at `request.user.userprofile.can_add_user`. The green change checks for a missing profile and denies registration.

```mermaid
flowchart LR
    R["RED<br/>Test expects denial<br/>Actual: AttributeError"] --> G["GREEN<br/>Missing profile returns False"]
    G --> F["Focused tests pass<br/>10 tests"]
    F --> N["No refactor commit<br/>Method is already cohesive"]
```

- **Red commit:** `7f7507435` — `A7-Red: Failing test for missing registration profile`
- **Green commit:** `b6f3df3be` — `A7-Green: Deny registration when profile is missing`

Ruff passed. The full suite had one network/DNS-related error, as described above. I did not make a refactor commit because further restructuring would be cosmetic.

## Part 4: What the Code Revealed

Testing exposed dependencies on Django’s user-profile relationship, global settings and Celery scheduling, and the database and filesystem used by the USDA importer. These create **Low Coupling** and **Protected Variations** concerns; the importer’s combination of reading, parsing, and processing also challenges **High Cohesion**. Injected scheduling and data-source interfaces would make those dependencies easier to isolate.

The missing-profile defect is worth reporting upstream if the same permission code is present there: an incomplete user record should result in a denial rather than a server error.

## Part 5: Reflection

The AI helped identify important untested paths and draft the characterization tests. It initially used the wrong Django app path, `nutrition`, when loading the USDA command. Running the tests exposed that setup error; I corrected it to `wger.nutrition`. I also checked the test failures and coverage run rather than assuming the generated code worked.

I would be least comfortable changing ingredient synchronization in `wger/nutrition/sync.py` without focused tests. It combines remote data, local database updates, and transformations, so a small change can affect many imported ingredients.