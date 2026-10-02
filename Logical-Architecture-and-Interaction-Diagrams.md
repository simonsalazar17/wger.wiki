# Identify the Architectural Style

wger is best described as a **modular monolith** built primarily around Django’s **Model-Template-View (MTV)** pattern, with additional layered and client-server characteristics. The system is organized into feature-focused Django applications such as `manager`, `nutrition`, `measurements`, and `exercises`. Each application contains its own models, views, API components, templates, and supporting logic, but all of these modules are deployed together as one application rather than as separate microservices.

The code also shows a layered dependency structure. Routing files such as `wger/urls.py` and `manager/urls.py` direct requests to views and API viewsets. Those viewsets rely on serializers and domain models, while serializers in turn use the models to validate and transform application data. This creates a general flow of **routing/presentation → API/serialization → domain models**, although the layers are not completely strict because some views and viewsets access models directly. wger is also a **client-server system** because it exposes a REST API under `/api/v2/` for web, mobile, and third-party clients. Django signals and background tasks introduce some event-driven behavior, but these are supporting mechanisms rather than the project’s main architectural style.

**Evidence:**
- `wger/urls.py` — mounts the application and API routes.
- `manager/urls.py` — maps web routes to views.
- `manager/api/views.py` — connects API requests to serializers and models.
- `manager/api/serializers.py` — validates and transforms model data.

# Logical Architecture

```mermaid
flowchart TB

    subgraph presentation["Presentation & Interface Layer"]
        routes["URL Routing<br/>wger/urls.py<br/>wger/*/urls.py"]
        web["Web Views & Templates<br/>wger/*/views/<br/>wger/*/templates/"]
        api["REST API<br/>wger/*/api/views.py<br/>serializers / filters / permissions"]
    end

    subgraph application["Application & Orchestration Layer"]
        services["Application Services<br/>trophies/services/<br/>measurements/dynamic/<br/>manager/config_calculations/"]
        signals["Signals<br/>wger/*/signals.py"]
        tasks["Background Tasks<br/>wger/tasks.py<br/>wger/*/tasks.py"]
    end

    subgraph domain["Domain & Persistence Layer"]
        core["Core Models<br/>wger/core/models/"]
        workout["Workout Domain<br/>manager/models/<br/>exercises/models/"]
        nutrition["Nutrition Domain<br/>nutrition/models/"]
        tracking["Tracking Domain<br/>measurements/models/"]
        supporting["Supporting Domains<br/>config / gallery / gym / mailer / trophies"]
    end

    subgraph infrastructure["Infrastructure & External Integration"]
        utils["Shared Utilities<br/>wger/utils/"]
        integrations["External Integrations<br/>nutrition/sync.py<br/>nutrition/extract_info/"]
        celery["Celery<br/>celery_configuration.py"]
        settings["Configuration<br/>settings/"]
    end

    routes -->|dispatches| web
    routes -->|registers API| api

    web -->|calls| services
    api -->|calls| services

    web -->|accesses| core
    web -->|accesses| workout
    web -->|accesses| nutrition
    web -->|accesses| tracking

    api -->|accesses| core
    api -->|accesses| workout
    api -->|accesses| nutrition
    api -->|accesses| tracking

    services -->|uses| core
    services -->|uses| workout
    services -->|uses| tracking
    services -->|uses| supporting

    signals -->|observes| core
    signals -->|observes| workout
    signals -->|observes| nutrition
    signals -->|observes| tracking
    signals -->|enqueues| tasks

    tasks -->|uses| tracking
    tasks -->|calls| integrations
    tasks -->|runs through| celery

    celery -->|reads| settings
    services -->|uses| utils
    signals -->|uses| utils
    core -->|uses| utils
    workout -->|uses| utils
    nutrition -->|uses| utils
    tracking -->|uses| utils
```

Participants are implemented by `MealItemViewSet` in `wger/nutrition/api/views.py`, `MealItemSerializer` in `wger/nutrition/api/serializers.py`, and `Meal`, `NutritionPlan`, `Ingredient`, and `MealItem` in `wger/nutrition/models/`.

# Architectural Concern: Domain Model Depends on Background Infrastructure

The `Ingredient` domain model directly imports and dispatches a Celery task in `nutrition/models/ingredient.py` (line 417):

```python
from wger.nutrition.tasks import fetch_ingredient_image_task
fetch_ingredient_image_task.delay(self.pk)

```

This is an architectural concern because the problem crosses layer boundaries (Ingredient → tasks → sync → Ingredient). A domain model should ideally focus on business behavior, but here the Ingredient model directly triggers Celery infrastructure. That increases coupling, creates a dependency cycle, and makes the system harder to test and change independently.

# Interaction Diagrams

## Record Body Weight

This diagram expands the SSD event `recordBodyWeight(weightValue, measurementDate)`.

```mermaid
sequenceDiagram
    autonumber
    actor User as Fitness User
    participant V as weightEntries:WeightEntryViewSet
    participant S as serializer:WeightEntrySerializer
    participant P as profile:UserProfile
    participant C as Category
    participant M as measurement:Measurement

    User->>V: recordBodyWeight(weightValue, measurementDate)
    V->>S: is_valid(weightValue, measurementDate)
    S->>P: read weight_unit
    P-->>S: preferredWeightUnit
    S->>S: validate_weight(weightValue)

    alt weightValue is outside the limits for preferredWeightUnit
        S-->>V: ValidationError
        V-->>User: HTTP 400, allowed weight range
    else weightValue is valid
        S-->>V: validated_data
        V->>P: read weight_unit
        P-->>V: preferredWeightUnit
        V->>C: get_or_create_body_weight(user, unit=preferredWeightUnit)

        alt official body-weight category exists
            C-->>V: existing category:Category
        else official body-weight category does not exist
            C->>C: get_or_create_official(user, BODY_WEIGHT, name, unit)
            C-->>V: new category:Category
        end

        V->>S: save(category, extra_data={unit})
        S->>M: objects.create(validated_data, category, extra_data)
        M-->>S: saved measurement:Measurement
        S-->>V: saved measurement:Measurement
        V-->>User: HTTP 201, savedMeasurement
    end
```

Participants are implemented by `WeightEntryViewSet` in `wger/weight/api/views.py`, `WeightEntrySerializer` in `wger/weight/api/serializers.py`, `UserProfile` in `wger/core/models/profile.py`, and `Category` and `Measurement` in `wger/measurements/models/`.

## Add Meal Item

This diagram expands the SSD event `addMealItem(mealId, ingredientId, amount, weightUnit)`.

```mermaid
sequenceDiagram
    autonumber
    actor User as Fitness User
    participant V as mealItems:MealItemViewSet
    participant S as serializer:MealItemSerializer
    participant M as meal:Meal
    participant P as plan:NutritionPlan
    participant I as ingredient:Ingredient
    participant MI as mealItem:MealItem

    User->>V: addMealItem(mealId, ingredientId, amount, weightUnit)
    V->>V: _check_owner_permission(request)
    V->>M: objects.get(pk=mealId)
    M-->>V: meal:Meal
    V->>M: get_owner_object()
    M-->>V: plan:NutritionPlan
    V->>P: read user_id
    P-->>V: ownerId

    alt plan is not owned by the authenticated user
        V-->>User: HTTP 403, permission denied
    else plan is owned by the authenticated user
        V->>S: is_valid(mealId, ingredientId, amount, weightUnit)
        S->>I: objects.get(pk=ingredientId)
        I-->>S: ingredient:Ingredient

        alt amount is outside 1 through 1000
            S-->>V: ValidationError
            V-->>User: HTTP 400, invalid amount
        else meal-item data is valid
            S-->>V: validated_data
            V->>S: save(order=1)
            S->>MI: objects.create(meal, ingredient, amount, weightUnit, order)
            MI-->>S: saved mealItem:MealItem
            S-->>V: saved mealItem:MealItem
            V-->>User: HTTP 201, mealItem
        end
    end
```

Participants are implemented by `MealItemViewSet` in `wger/nutrition/api/views.py`, `MealItemSerializer` in `wger/nutrition/api/serializers.py`, and `Meal`, `NutritionPlan`, `Ingredient`, and `MealItem` in `wger/nutrition/models/`.

# GRASP in wger

## 1. Information Expert Applied Well

**Pattern:** Information Expert  
**Class/method:** `BaseMealItem.get_nutritional_values()` in `wger/nutrition/helpers.py`

```python
if self.weight_unit:
    item_weight = self.amount * Decimal(self.weight_unit.gram)
else:
    item_weight = self.amount

values.energy = self.ingredient.energy * item_weight / 100
values.protein = self.ingredient.protein * item_weight / 100
values.carbohydrates = self.ingredient.carbohydrates * item_weight / 100
values.fat = self.ingredient.fat * item_weight / 100

```

`BaseMealItem` has the ingredient, quantity, and weight-unit information required to calculate nutritional values. Assigning the calculation to this class keeps the responsibility close to the data and prevents views or controllers from duplicating nutritional formulas.

## 2. Controller Applied Well

**Pattern:** Controller  
**Class/method:** `WeightEntryViewSet.perform_create()` in `wger/weight/api/views.py`

```python
def perform_create(self, serializer):
    profile = self.request.user.userprofile
    category = Category.get_or_create_body_weight(
        self.request.user,
        unit=profile.weight_unit,
    )
    serializer.save(
        category=category,
        extra_data={'unit': profile.weight_unit},
    )
```

`WeightEntryViewSet` acts as the controller for the record-body-weight system event by coordinating the request, user profile, category, and serializer. It delegates category management to `Category` and validation and creation to the serializer instead of implementing those responsibilities itself.

## 3. Low Coupling Violated

**Pattern violated:** Low Coupling  
**Class/method:** `Ingredient.get_image()` in `wger/nutrition/models/ingredient.py`

```python
def get_image(self, request: HttpRequest):
    if not settings.WGER_SETTINGS['USE_CELERY']:
        return

    from wger.nutrition.tasks import fetch_ingredient_image_task
    fetch_ingredient_image_task.delay(self.pk)
```

The `Ingredient` domain model is coupled to an HTTP request, application configuration, and the Celery task system. This makes the model harder to reuse and test independently and creates an indirect dependency cycle through `Ingredient → tasks → sync → Ingredient`.

# AI Use Log
AI tool used: OpenAI Codex
Dates used: September 16 and September 18, 2026
Project: wger Workout Manager
I used Codex to help analyze the wger source-code repository and prepare the written portions of this assignment. I first asked the AI to identify the repository’s documentation and current working directory. I then provided the assignment instructions and asked it to identify evidence for requirements in each FURPS+ category. Codex searched the project’s documentation, configuration files, source code, and automated tests and suggested requirements with specific file and line references.
