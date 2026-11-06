# Part 1: Misuse Case Diagram

```mermaid
flowchart LR
    User([Fitness User])
    OFF([Open Food Facts])
    Regulator([Data Regulator])
    Attacker([Attacker])

    subgraph Wger["wger system"]
        direction TB
        UC1([Create Workout Routine])
        UC2([Create Nutrition Plan])
        UC3([Track Body Weight])

        MC1{{Bypass Authentication}}
        MC2{{Read Another User's Data}}
        MC3{{Change Another User's Records}}

        C1[[Require Authenticated Access]]
        C2[[Restrict Access to Owned Data]]
        C3[[Validate Ownership of Submitted References]]
    end

    User --> UC1
    User --> UC2
    User --> UC3
    OFF -. ingredient data .-> UC2
    Regulator -. privacy interest .- UC1
    Regulator -. privacy interest .- UC2
    Regulator -. privacy interest .- UC3

    Attacker --> MC1
    Attacker --> MC2
    Attacker --> MC3

    MC1 -. threatens .-> UC1
    MC1 -. threatens .-> UC2
    MC1 -. threatens .-> UC3
    MC2 -. threatens .-> UC1
    MC2 -. threatens .-> UC2
    MC2 -. threatens .-> UC3
    MC3 -. threatens .-> UC1
    MC3 -. threatens .-> UC2
    MC3 -. threatens .-> UC3

    C1 -. mitigates .-> MC1
    C2 -. mitigates .-> MC2
    C2 -. mitigates .-> MC3
    C3 -. mitigates .-> MC3

    classDef misuse fill:#ffe5e5,stroke:#b42318,color:#7a271a
    classDef control fill:#e8f5e9,stroke:#27834a,color:#174b2a
    class MC1,MC2,MC3 misuse
    class C1,C2,C3 control
```

## Security Control Evidence

- **Require Authenticated Access:** the measurement endpoints require `IsAuthenticated`; `RoutinePermission` also rejects unauthenticated requests. See `wger/measurements/api/views.py` and `wger/manager/api/permissions.py`.
- **Restrict Access to Owned Data:** measurement queries are filtered by the requesting user, and `RoutinePermission` limits private routines and workout history to their owner. See `wger/measurements/api/views.py` and `wger/manager/api/permissions.py`.
- **Validate Ownership of Submitted References:** `WgerOwnerObjectModelViewSet` checks foreign-key ownership before create and update operations. See `wger/utils/viewsets.py`.


# Part 2: Two Fully-Dressed Misuse Cases

## Misuse Case: Bypass Authentication

**Attacker:** An unauthenticated person who wants to use wger’s private API without signing in.

**Preconditions:**
- The attacker can reach the wger API.
- The attacker does not have a valid authenticated session or token.

**Attack Scenario:**
1. The attacker sends a request to a protected endpoint, such as the measurement API, without authentication.
2. The attacker tries to retrieve or change user data through that endpoint.
3. If the request is accepted, the attacker uses the returned data or the unauthorized change.

**Intervention Points:**
- **Step 1:** The measurement endpoints require `IsAuthenticated`. `RoutinePermission` also checks that the requester is authenticated. These controls reject anonymous requests before they reach the protected operation. See `wger/measurements/api/views.py` and `wger/manager/api/permissions.py`.

**Consequence:** If the attack succeeded, the attacker could access or alter private information without an account. The users would lose control over their workout, nutrition, or measurement data. The authentication checks are intended to stop the attack at step 1.

## Misuse Case: Read Another User’s Data

**Attacker:** A signed-in wger user who wants to view another user’s private measurements or workout history.

**Preconditions:**
- The attacker has a valid account and is signed in.
- The attacker knows or guesses an identifier for another user’s data.

**Attack Scenario:**
1. The attacker sends a request for another user’s measurement or routine data, using the known identifier.
2. The attacker attempts to retrieve the private record or its history.
3. If the request is accepted, the attacker reads and keeps the returned information.

**Intervention Points:**
- **Step 2:** `CategoryViewSet` and `MeasurementViewSet` filter their querysets to the signed-in user. `RoutinePermission` restricts private routines and owner-only history actions to the owner. These checks prevent another user’s identifier from granting access. See `wger/measurements/api/views.py` and `wger/manager/api/permissions.py`.

**Consequence:** If the attack succeeded, the attacker would learn private fitness information, and the affected user would lose privacy. The user-scoped querysets and routine permissions are intended to prevent access at step 2.

# Trust Boundary Diagram

The numbered arrows mark data crossings. A number can represent traffic in both directions when the arrow is bidirectional; the findings table describes the validation at each crossing.

```mermaid
flowchart LR
    subgraph External["External and untrusted systems"]
        Client["Browser or mobile client"]
        Upstream["Configured upstream wger API"]
        OFF["Open Food Facts"]
        ImageHost["Image URL supplied by upstream"]
    end

    subgraph Web["wger web application process"]
        Ingress["Django and DRF request ingress"]
        Auth["DRF authentication and permissions"]
        Public["Public or unauthenticated handlers"]
        subgraph AuthenticatedPath["Authenticated API path (logical trust boundary)"]
            Protected["Authenticated API views and viewsets"]
            Serializers["DRF serializers"]
            Domain["Application logic and Django models"]
            Producer["Celery task producer"]
        end
    end

    subgraph BrokerZone["Task broker service"]
        Broker["Redis / Celery broker"]
    end

    subgraph WorkerZone["Background worker process"]
        Tasks["wger/*/tasks.py"]
        Integrations["wger/nutrition/sync.py and extractors"]
        WorkerORM["Django ORM"]
    end

    subgraph DataZone["Persistent data store"]
        Database[("PostgreSQL or configured database")]
    end

    Client <-->|"1. HTTP request and response"| Ingress
    Ingress --> Auth
    Auth -->|"2. identity verified before protected handling"| Protected
    Ingress --> Public
    Protected --> Serializers
    Serializers --> Domain
    Domain --> Producer

    Domain <-->|"3. SQL queries and returned rows"| Database
    Producer -->|"4. serialized task arguments"| Broker
    Broker -->|"5. queued task message"| Tasks
    Tasks --> Integrations
    Integrations <-->|"6. API request and response"| Upstream
    Integrations <-->|"7. product and image data"| OFF
    Integrations <-->|"8. fetch URL and image response"| ImageHost
    Tasks --> WorkerORM
    WorkerORM <-->|"9. SQL queries and returned rows"| Database

    classDef external fill:#fff4e5,stroke:#b54708,color:#7a2e0e
    classDef security fill:#e8f5e9,stroke:#27834a,color:#174b2a
    class Client,Upstream,OFF,ImageHost external
    class Auth security
```

## Crossing Findings

| # | Data crossing | What is validated, and by which component |
| --- | --- | --- |
| 1 | Client and web ingress: requests, credentials, and responses | DRF authentication classes validate supported session and token credentials. Endpoint serializers validate request fields after parsing. The repository does not establish that TLS is enabled at the deployment proxy, so transport encryption must be verified in deployment configuration. |
| 2 | Unauthenticated request path to authenticated API path | DRF authentication establishes the request identity; `IsAuthenticated` and `RoutinePermission` gate protected operations. Authentication does not make the request body trustworthy; serializers still validate it. |
| 3 | Web application and database | Django ORM constructs database operations; database field types, foreign keys, and constraints validate stored structure. Serializer and application rules validate many business constraints before writes, but the database does not enforce every business rule. |
| 4 | Web process and task broker | Celery serializes task arguments. The application does not validate each message at the broker boundary; broker access is trusted to deployment configuration and network restrictions. |
| 5 | Task broker and background worker | Celery deserializes and dispatches task messages. No application-level publisher identity check is visible at the task consumer; the worker relies on the broker being restricted to trusted publishers. |
| 6 | Background worker and configured upstream wger API | `requests` retrieves the API response. The ingredient sync extractor maps fields into `IngredientData` and runs sanity checks; malformed records are skipped by the sync loop. This validates imported values, but does not validate every URL contained in the response. |
| 7 | Background worker and Open Food Facts | The Open Food Facts client handles API access. Imported ingredient values pass through the ingredient extraction and sanity-check path; downloaded image content is checked by the image validator after retrieval. |
| 8 | Background worker and the image URL supplied by upstream data | **Finding:** `fetch_image_from_wger_instance()` passes `image_data['image']` directly to `requests.get()`. The code does not first restrict the scheme or host. `BaseImageMixin` validates the downloaded bytes as an image only after the request has already been made. |
| 9 | Background worker and database | Django ORM operations are subject to database schema constraints. Imported ingredient values are also normalized and sanity-checked in the integration layer before persistence. |

## Trust Finding

The image sync worker trusts the destination URL supplied in an upstream API response. If that upstream response is compromised or contains a malicious URL, the worker could make a server-side request to an internal address or service. The later image-format check can reject the returned bytes, but it cannot undo the request; the worker should validate the URL scheme and allowed host before fetching it.

## Code Evidence

- Authentication classes: `settings/settings_global.py`
- Protected measurement routes and owner-scoped querysets: `wger/measurements/api/views.py`
- Routine authentication and object permissions: `wger/manager/api/permissions.py`
- Celery broker settings: `settings/main.py`
- Worker tasks: `wger/nutrition/tasks.py`
- Upstream image URL fetch: `wger/nutrition/sync.py`, `fetch_image_from_wger_instance()`
- Image-byte validation after download: `wger/utils/helpers.py`, `BaseImageMixin.save_image()`

# Part 4: Threat Model

These likelihood and impact ratings are estimates based on the code. Actual exposure depends on deployment settings and network access. OWASP mappings use the 2025 Top 10.

## 1. Unrestricted Image Fetch

**Asset:** The background worker’s access to the server’s internal network and services.

**STRIDE:** Elevation of privilege. An attacker could use the worker’s network access by influencing an upstream response.

**OWASP:** **A01:2025 Broken Access Control**. OWASP includes SSRF under this category: [OWASP A01](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/).

**Likelihood: Medium. Impact: High.** The ingredient image task must process a malicious or compromised upstream response, but the worker fetches the supplied image URL without checking its host or scheme. Image-format validation happens only after the request, so it cannot prevent a request to an internal service. The fetch is in `wger/nutrition/sync.py`; later image validation is in `wger/utils/helpers.py`.

**Architectural mitigation:** Validate the destination in the **nutrition integration layer**, immediately before the worker makes the request. In `fetch_image_from_wger_instance()`, require HTTPS and an allowlisted host, reject private or local IP addresses, and recheck redirect destinations. Add outbound network restrictions for workers as a second layer. This belongs at the integration boundary because that component has both the URL and authority to make the network request.

## 2. Default PowerSync Storage Credential

**Asset:** The PowerSync database credential and its storage schema.

**STRIDE:** Spoofing. Someone with the known password could impersonate the PowerSync storage role.

**OWASP:** **A07:2025 Authentication Failures**, which includes hard-coded credentials and default passwords: [OWASP A07](https://top10.owasp.org/2025/A07_2025-Authentication_Failures/).

**Likelihood: Medium. Impact: Medium.** `settings/main.py` supplies a fixed username and password when `PS_STORAGE_PG_URI` is unset. The setup command uses that value to create or update the database role. Exposure depends on whether a deployment overrides the default and whether an attacker can reach the database. Compromise could let an attacker access or alter PowerSync storage and disrupt synchronization.

**Architectural mitigation:** Handle this in the **deployment configuration and PowerSync setup**. Remove the fixed fallback for production, require a unique secret when PowerSync is enabled, and provide it through a deployment secret manager. Keep the database network private and limit the role to the PowerSync schema. The setting is in `settings/main.py`; role setup is in `wger/core/management/commands/setup-powersync-storage.py`.

## 3. Unrestricted Host Header

**Asset:** The integrity of host-based links and attribution generated from requests.

**STRIDE:** Spoofing.

**OWASP:** **A02:2025 Security Misconfiguration**, for an application security setting that accepts untrusted host values: [OWASP A02](https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/).

**Likelihood: Medium. Impact: Medium.** `settings/main.py` sets `ALLOWED_HOSTS` to `'*'`. If deployed with that value, Django accepts arbitrary `Host` headers. Request-based absolute URLs, such as the URL included in a workout PDF, could then use an attacker-chosen domain. `wger/manager/views/pdf.py` builds that URL from the request.

**Architectural mitigation:** Set an explicit, deployment-specific host allowlist in the **Django configuration layer**, and configure the reverse proxy to accept only those hosts. This belongs there because host validation must happen when a request enters the application, before views use its host to create links.


# Part 5: Security Bug History

## 1. Cross-Tenant Password Reset

**Issue:** [GHSA-mhc8-p3jx-84mm](https://github.com/wger-project/wger/security/advisories/GHSA-mhc8-p3jx-84mm), tracked as CVE-2026-43948. The issue affected versions through 2.5.0 and was fixed in [wger 2.6](https://github.com/wger-project/wger/releases/tag/2.6).

**Architectural root cause:** Several views made gym authorization decisions by comparing nullable gym values. When both values were `None`, the comparison could treat users without a gym as belonging to the same gym. The underlying problem was that authorization checks were implemented in individual views and did not fail closed for missing gym data.

**Fix and recurrence:** The fix introduced a shared `is_same_gym()` helper, which only returns true when both users have the same non-null gym. This is a structural improvement for that rule because views can share one check. The same bug could reappear if a new view uses its own gym comparison instead of the helper. Evidence: [`wger/gym/helpers.py`](https://github.com/wger-project/wger/blob/master/wger/gym/helpers.py) and [`wger/core/views/user.py`](https://github.com/wger-project/wger/blob/master/wger/core/views/user.py).

**OWASP mapping:** [A01:2025 Broken Access Control](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/), because the flaw allowed a user to act on another user’s account without the required authorization.

## 2. Stored Cross-Site Scripting in License Attribution

**Issue:** [GHSA-6f54-qjvm-wwq3](https://github.com/wger-project/wger/security/advisories/GHSA-6f54-qjvm-wwq3), tracked as CVE-2026-40353. The issue affected versions through 2.4 and was fixed in [wger 2.5](https://github.com/wger-project/wger/releases/tag/2.5).

**Architectural root cause:** User-supplied license attribution data was stored and later assembled into HTML. The presentation path marked the resulting content as safe, allowing attacker-controlled data to be interpreted as HTML or JavaScript. The issue crossed the data and presentation layers without reliable contextual escaping.

**Fix and recurrence:** The shared model code now uses Django’s `format_html()` to escape values while constructing the attribution link. This fixes the shared attribution path structurally. Similar XSS could still occur in other code that manually builds HTML from user data or marks content as safe. Evidence: [`wger/utils/models.py`](https://github.com/wger-project/wger/blob/master/wger/utils/models.py).

**OWASP mapping:** [A05:2025 Injection](https://top10.owasp.org/2025/A05_2025-Injection/), which includes cross-site scripting caused by untrusted input being interpreted as executable content.

# Part 6: Supply Chain and Dependency Analysis

### SBOM and dependency counts

I generated a combined **CycloneDX 1.6 SBOM** from the locked Python and npm dependency sets. It contains **342 third-party package components**: 111 Python packages from `uv.lock` and 231 npm packages from `package-lock.json.** The project declares **53 direct dependencies** across runtime and development groups: 40 Python runtime, 8 Python development/Docker, 4 npm runtime, and 1 npm development dependency. The gap is due to transitive dependencies and optional packages recorded in the lockfiles.

The SBOM is committed at [docs/sbom.json](/Users/simonsalazarmarin/Desktop/CSCI%20360/wger/docs/sbom.json), commit `3d927da05` (`A9: Add CycloneDX SBOM`).

### Vulnerable dependency and reachability

The SBOM includes **Pillow 12.3.0**, declared in [pyproject.toml](/Users/simonsalazarmarin/Desktop/CSCI%20360/wger/pyproject.toml:64). GitHub Advisory [[GHSA-5x8w-8jj5-q52h / CVE-2026-112398](https://github.com/python-pillow/Pillow/security/advisories/GHSA-5x8w-8jj5-q52h)](https://github.com/python-pillow/Pillow/security/advisories/GHSA-5x8w-8jj5-q52h) says versions through 12.3.0 are affected and 13.0.0 is patched. The critical FlashPix decoder heap overflow can lead to code execution, threatening **confidentiality, integrity, and availability**.

wger calls Pillow’s `Image.open()` while validating uploaded images in [wger/utils/images.py](/Users/simonsalazarmarin/Desktop/CSCI%20360/wger/wger/utils/images.py:30). The vulnerable FlashPix decoder requires the optional `olefile` package, which is absent from this checkout’s lockfile and environment. **I found no current call path to the vulnerable decoder under the locked dependencies.** The issue could become reachable if `olefile` is added later, because `Image.open()` runs before the upload validator checks the accepted format.

This maps to [[OWASP A06:2021, Vulnerable and Outdated Components](https://owasp.org/Top10/en/A06_2021-Vulnerable_and_Outdated_Components/)](https://owasp.org/Top10/en/A06_2021-Vulnerable_and_Outdated_Components/). The current Pillow requirement, `~=12.3.0`, also needs to be updated to permit the patched 13.0.0 release.

### Release provenance and OWASP integrity

The Docker build passes a commit value into the image as `APP_BUILD_COMMIT` ([workflow](/Users/simonsalazarmarin/Desktop/CSCI%20360/wger/.github/workflows/docker.yml:109), [Dockerfile](/Users/simonsalazarmarin/Desktop/CSCI%20360/wger/extras/docker/production/Dockerfile:76)). That records a claimed source revision, but I found no signing or attestation step in the checked-in workflows. The [[latest release page](https://github.com/wger-project/wger/releases/latest)](https://github.com/wger-project/wger/releases/latest) also did not show a published provenance attestation. **Users can see the commit label, but cannot use a cryptographic signature or build attestation to prove the image was built from that commit.**

This maps to [[OWASP A08:2021, Software and Data Integrity Failures](https://top10.owasp.org/2021/A08_2021-Software_and_Data_Integrity_Failures/)](https://top10.owasp.org/2021/A08_2021-Software_and_Data_Integrity_Failures/). I used the 2021 OWASP labels because those are the categories specified in the assignment.

### Recommendation

Add a protected release job that scans locked dependencies with OSV-Scanner and publishes a build provenance attestation for each release image. This would help catch known vulnerable versions and let users verify an image’s source and build workflow. It would cost maintainers additional CI time and require them to maintain release permissions and respond to newly reported vulnerabilities.

The European Commission says manufacturer reporting duties under the Cyber Resilience Act began **11 September 2026**, while duties for open-source software stewards begin **11 December 2027**. Whether either applies depends on the project’s role in distributing the product. [[European Commission CRA reporting guidance](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting)](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting).

## Part 7: Implement One Control

I added same-origin validation to ingredient image synchronization. Before downloading an image URL supplied by the upstream API, wger checks that its scheme, hostname, and port match the configured `WGER_INSTANCE`. Redirects are disabled for that image download.

### Before and After

**Before** — `wger/nutrition/sync.py`, line 196:

```python
retrieved_image = requests.get(image_data['image'], headers=wger_headers())
```

**After** — `wger/nutrition/sync.py`, line 220:

```python
image_url = image_data['image']
if not _is_trusted_wger_image_url(image_url, instance_url):
    logger.warning('Skipping ingredient image from an untrusted URL')
    return

retrieved_image = requests.get(
    image_url,
    headers=wger_headers(),
    allow_redirects=False,
)
```

This validation belongs in the nutrition sync integration layer, immediately before the outbound request. That component knows the configured upstream address and can reject an untrusted destination before making a network request.

### What changed: 
Before downloading an image, the worker now checks that its URL uses the same scheme, hostname, and port as the configured wger instance. It also turns off automatic redirects. If the URL doesn’t pass the check, the worker skips the download.

### Why: 
The image URL comes from an upstream response. If that response contained a URL pointing somewhere unexpected, the worker could make a request to an internal or otherwise unintended service. Checking the URL before the request reduces that risk.

### How it works: 
_is_trusted_wger_image_url() compares the image URL’s origin with the configured instance URL. Only a match is passed to requests.get(); untrusted URLs are logged and skipped. This protects that specific image-fetch path, but it doesn’t validate every URL the project may fetch.

Suppose a gym runs wger on a server that can also reach its private admin dashboard at http://admin.internal. An attacker compromises the upstream wger server that supplies ingredient data and changes one image link to point to that dashboard. Before our fix, the wger sync worker could follow that link and make a request from inside the gym’s network. The attacker might learn whether the dashboard is reachable or cause it to receive an unintended request. Our change rejects the link because it doesn’t point to the configured wger instance.

### Threat and Boundary Addressed

This defends against **SSRF through an upstream-supplied ingredient image URL**, identified at **boundary crossing #8** in `docs/trust-boundary-diagram.md`.

It does not cover other image-fetching paths, such as Open Food Facts or exercise synchronization. It also assumes the configured upstream is trusted and does not verify the IP address its hostname resolves to.

### Verification

- Targeted tests: **3 passed**.
- Ruff check: **passed**.
- Django system check: completed with one warning because the configured `node_modules` directory is absent.
- Full suite: **2,251 tests run; 1 failed**. `test_sync_exercises` attempted to connect to `wger.de`, which could not be resolved in this offline environment.
