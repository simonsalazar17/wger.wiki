# Identify the Architectural Style

wger is best described as a hybrid modular monolith that primarily combines Django’s Model-Template-View pattern, an MVC variant, with layered and client-server elements. The code is divided into feature-oriented Django applications such as manager, nutrition, measurements, and exercises, each containing directories such as models, views, api, and templates, rather than independently deployable microservices. The dependency direction generally moves inward: [wger/urls.py (line 41)](/Users/simonsalazarmarin/Desktop/CSCI 360/wger/wger/urls.py:41) imports API views and mounts all feature endpoints on one REST router; [manager/urls.py (line 23)](/Users/simonsalazarmarin/Desktop/CSCI 360/wger/wger/manager/urls.py:23) maps web routes to views; [manager/api/views.py (line 29)](/Users/simonsalazarmarin/Desktop/CSCI 360/wger/wger/manager/api/views.py:29) imports serializers and domain models; and [manager/api/serializers.py (line 26)](/Users/simonsalazarmarin/Desktop/CSCI 360/wger/wger/manager/api/serializers.py:26) imports those models. This produces a presentation/routing → API/serialization → domain-model dependency flow, although the boundaries are not perfectly strict because viewsets sometimes access models directly. It is also client-server because the server exposes its combined API under /api/v2/ for React, mobile, and third-party clients ([wger/urls.py (line 313)](/Users/simonsalazarmarin/Desktop/CSCI 360/wger/wger/urls.py:313)). Django signals and background tasks add limited event-driven behavior, such as reacting to saved workout data, but they support rather than define the main architecture.

# Logical Architecture

```mermaid
flowchart TB
    subgraph presentation["Presentation and Interface Layer"]
        direction LR
        rootRoutes["wger/urls.py"]
        featureRoutes["wger/*/urls.py"]
        webViews["wger/*/views/"]
        reactHost["wger/core/views/react.py"]
        templates["wger/*/templates/"]
        apiViews["wger/*/api/views.py"]
        apiSupport["wger/*/api/serializers.py<br/>wger/*/api/filtersets.py<br/>wger/*/api/permissions.py"]
    end

    subgraph application["Application and Orchestration Layer"]
        direction LR
        services["wger/trophies/services/<br/>wger/measurements/dynamic/<br/>wger/manager/config_calculations/"]
        events["wger/*/signals.py"]
        jobs["wger/tasks.py<br/>wger/*/tasks.py"]
    end

    subgraph domain["Domain and Persistence Layer (Django Active Record)"]
        direction LR
        coreModels["wger/core/models/"]
        workoutModels["wger/manager/models/<br/>wger/exercises/models/"]
        nutritionModels["wger/nutrition/models/"]
        trackingModels["wger/measurements/models/"]
        otherModels["wger/config/models/<br/>wger/gallery/models/<br/>wger/gym/models/<br/>wger/mailer/models/<br/>wger/trophies/models/"]
    end

    subgraph infrastructure["Shared Infrastructure and External Adapters"]
        direction LR
        utilities["wger/utils/"]
        integrations["wger/nutrition/sync.py<br/>wger/nutrition/extract_info/"]
        celery["wger/celery_configuration.py"]
        configuration["settings/"]
    end

    rootRoutes -->|includes| featureRoutes
    rootRoutes -->|registers REST endpoints| apiViews
    featureRoutes -->|dispatches requests| webViews
    featureRoutes -->|dispatches React pages| reactHost
    webViews -.->|renders| templates
    reactHost -.->|renders| templates
    apiViews -->|uses| apiSupport

    webViews -->|calls| services
    apiViews -->|calls| services
    webViews -->|accesses directly| coreModels
    webViews -->|accesses directly| workoutModels
    webViews -->|accesses directly| nutritionModels
    webViews -->|accesses directly| trackingModels
    webViews -->|accesses directly| otherModels
    apiViews -->|accesses directly| coreModels
    apiViews -->|accesses directly| workoutModels
    apiViews -->|accesses directly| nutritionModels
    apiViews -->|accesses directly| trackingModels
    apiViews -->|accesses directly| otherModels
    apiSupport -->|maps and validates| coreModels
    apiSupport -->|maps and validates| workoutModels
    apiSupport -->|maps and validates| nutritionModels
    apiSupport -->|maps and validates| trackingModels

    services -->|uses| coreModels
    services -->|uses| workoutModels
    services -->|uses| trackingModels
    services -->|uses| otherModels
    events -->|observes changes| coreModels
    events -->|observes changes| workoutModels
    events -->|observes changes| nutritionModels
    events -->|observes changes| trackingModels
    events -->|observes changes| otherModels
    events -->|enqueues| jobs

    jobs -->|uses| coreModels
    jobs -->|uses| trackingModels
    jobs -->|calls| integrations
    jobs -->|registered with| celery
    celery -->|reads| configuration
    apiViews -->|reads| configuration
    services -->|uses| utilities
    events -->|uses| utilities
    coreModels -->|uses| utilities
    workoutModels -->|uses| utilities
    nutritionModels -->|uses| utilities
    trackingModels -->|uses| utilities
```

Arrows point from the package that depends on or calls another package toward the dependency. Dashed arrows represent template rendering. The direct arrows from web and API views to model packages show that wger is not strictly layered: its Django views and REST viewsets frequently use Active Record models without a separate repository or application-service layer. The `models/` packages therefore combine domain behavior and persistence, while signals and Celery tasks provide secondary event-driven and background-job paths.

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

# Architectural Concern: Domain Model Depends on Background Infrastructure

The Ingredient domain model directly imports and dispatches a Celery task in [ingredient.py (line 417)](/Users/simonsalazarmarin/Desktop/CSCI 360/wger/wger/nutrition/models/ingredient.py:417):
from wger.nutrition.tasks import fetch_ingredient_image_task
fetch_ingredient_image_task.delay(self.pk)
The task module then imports fetch_ingredient_image from wger.nutrition.sync ([tasks.py (line 33)](/Users/simonsalazarmarin/Desktop/CSCI 360/wger/wger/nutrition/tasks.py:33)), while that synchronization module imports Ingredient again ([sync.py (line 62)](/Users/simonsalazarmarin/Desktop/CSCI 360/wger/wger/nutrition/sync.py:62)). This couples a domain entity to HTTP state, configuration, and Celery, making its image behavior harder to test without infrastructure or mocking. It also creates an indirect dependency cycle—Ingredient → tasks → sync → Ingredient—that makes imports and execution order harder to reason about. Changing the background-job or image-synchronization mechanism would require coordinated changes across the domain and infrastructure layers.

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
