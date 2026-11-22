# Final Project: Code Complete

## Feature

This feature adds standalone cardio activity logging to wger, following [issue #2510](https://github.com/wger-project/wger/issues/2510). An authenticated user can log an activity such as running, walking, hiking, or swimming without adding it to a strength routine first.

## Acceptance Criteria

- Users can create, view, update, and delete their cardio activities through the web page and REST API.
- Each entry records an activity name and date/time, with optional duration in minutes, optional distance in meters, kilometers, or miles, and optional notes.
- An entry must include a duration, a distance, or both. Zero is accepted; negative values are rejected. A distance must have a unit.
- Entries are associated with the signed-in user. Users cannot view or change another user’s entries.
- The cardio page is linked under the Training menu and displays completed activities.
- Existing strength workout logs and API behavior remain unchanged.

This version does not include routine scheduling, PowerSync/mobile synchronization, intervals, heart-rate data, calorie estimates, or health-platform imports.

## Project Rules Followed

The project’s [contribution guide](https://wger.readthedocs.io/en/latest/contributing.html) says, “Before starting working on a new feature, please open an issue to discuss it with us.” Issue #2510 provided that discussion context. The guide also asks contributors to use a feature branch, add tests, run Ruff, and consider UI/UX. I worked on `feature/cardio-logging`, added tests, used wger’s Crispy/Bootstrap form styling, and updated `CHANGELOG.md`.

The repository’s pull request template also calls for tests, formatting, and a changelog entry for substantial features. I found no DCO sign-off or CLA requirement in the checked contribution materials. No upstream pull request was opened.

## Test Output

Full suite, run with the project’s CI settings:

```text
DJANGO_SETTINGS_MODULE=settings.ci ./.venv/bin/python manage.py test --verbosity 1

Ran 2282 tests in 177.079s

OK (skipped=36)
```

Ruff checks passed. `makemigrations manager --check --dry-run` reported no model/migration drift.

## Self-Review Notes

- I added database constraints after reviewing that field validators alone would not protect direct database writes. The database now rejects negative duration and distance values as well.
- I added `CardioLog.get_owner_object()` after the API update test exposed that wger’s generic permission class uses this hook to verify ownership.
- I fixed a nested form discovered during the UI review: Crispy was generating an inner form, leaving the submit button outside the browser’s submitted form. I disabled the Crispy form wrapper and added a regression test for the rendered markup.
- I made blank dates default to the current time after testing showed Django’s generated form still treated the field as required, despite the model default.

The design choice most likely to draw review feedback is using a server-rendered page instead of integrating with wger’s React workout flow. The React source is maintained in a separate package; this implementation keeps the model, form, and tests in the backend repository, while leaving React integration and routine scheduling for later work.