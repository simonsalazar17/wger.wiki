# Part 1: Three GoF Patterns

## 1. Template Method: PowerSync Upload Handling

### Pattern Roles

- **Abstract class:** `PowerSyncHandler`
- **Template method:** `PowerSyncHandler.handle_create()`
- **Hook methods:** `preprocess_payload()` and `create_save_kwargs()`
- **Concrete classes:** `CategoryHandler`, `MeasurementHandler`, and `UserProfileHandler`

`PowerSyncHandler.handle_create()` defines the standard sequence for processing a synchronized record: confirm that creation is supported, decode and preprocess the payload, check for an existing record, validate foreign keys, construct a serializer, and save the result. Concrete handlers inherit this workflow and customize only the steps that differ. For example, `MeasurementHandler` overrides `create_save_kwargs()` because a measurement is owned through its category rather than through its own `user_id`.

```mermaid
classDiagram
    class PowerSyncHandler {
        <<Abstract Class>>
        +handle_create(payload, user_id)
        +preprocess_payload(payload)
        +create_save_kwargs(payload, user_id)
        -_decode_json_fields(payload)
        -_check_fk(payload, user_id)
    }

    class CategoryHandler {
        +handle_delete(payload, user_id)
    }

    class MeasurementHandler {
        +create_save_kwargs(payload, user_id)
        +handle_delete(payload, user_id)
    }

    class UserProfileHandler {
        +supports_delete
    }

    PowerSyncHandler <|-- CategoryHandler
    PowerSyncHandler <|-- MeasurementHandler
    PowerSyncHandler <|-- UserProfileHandler
```

### Code Evidence

```python
class PowerSyncHandler:
    def create_save_kwargs(self, payload, user_id):
        return {'user_id': user_id}

    def handle_create(self, payload, user_id):
        payload = self.preprocess_payload(self._decode_json_fields(payload))

        serializer = self.serializer_class(
            data=payload,
            context=self._serializer_context(user_id),
        )

        if serializer.is_valid():
            serializer.save(**self.create_save_kwargs(payload, user_id))


class MeasurementHandler(PowerSyncHandler):
    def create_save_kwargs(self, payload, user_id):
        return {}
```

### Problem Solved

This pattern keeps PowerSync uploads consistent across the project. Idempotency, validation, ownership checks, and serializer use remain centralized, while individual table handlers can customize exceptional behavior. Without it, each handler would repeat the same workflow, making synchronization and security behavior more likely to become inconsistent.

**Evidence:** `wger/utils/powersync.py`, `wger/measurements/powersync.py`, and `wger/core/powersync.py`.

---

## 2. Strategy: Dynamic Measurement Calculations

### Pattern Roles

- **Strategy abstraction:** `DynamicMeasurementType`
- **Concrete strategies:** `Bmi`, `WaistToHeightRatio`, `OneRepMax`, and `OneRmTotal`
- **Context data:** `Category`
- **Strategy client:** the module-level `reconcile()` operation

Each subclass of `DynamicMeasurementType` implements `compute()` with a different measurement formula. A `Category` stores the selected `dynamic_type`, and `reconcile()` retrieves the corresponding strategy from the registry before invoking its calculation.

```mermaid
classDiagram
    class Category {
        +dynamic_type
        +dynamic_params
    }

    class DynamicMeasurementType {
        <<Strategy>>
        +slug
        +depends_on
        +compute(category) List~DesiredRow~
        +validate_params(user_id, params)
    }

    class Bmi {
        +compute(category) List~DesiredRow~
    }

    class WaistToHeightRatio {
        +compute(category) List~DesiredRow~
    }

    class OneRepMax {
        +compute(category) List~DesiredRow~
    }

    class OneRmTotal {
        +compute(category) List~DesiredRow~
    }

    DynamicMeasurementType <|-- Bmi
    DynamicMeasurementType <|-- WaistToHeightRatio
    DynamicMeasurementType <|-- OneRepMax
    DynamicMeasurementType <|-- OneRmTotal
    Category ..> DynamicMeasurementType : selects by dynamic_type
```

### Code Evidence

```python
class DynamicMeasurementType:
    def compute(self, category) -> list[DesiredRow]:
        raise NotImplementedError


@register
class Bmi(DynamicMeasurementType):
    slug = Category.DynamicType.BMI

    def compute(self, category):
        profile = category.user.userprofile
        height_sq = (Decimal(profile.height) / 100) ** 2
        entries = Measurement.body_weight_for(category.user)

        return [
            DesiredRow(
                external_id=entry.pk,
                date=entry.date,
                value=round(entry.value_in('kg') / height_sq, 2),
            )
            for entry in entries
        ]
```

The common engine selects and executes the strategy:

```python
def reconcile(category: Category) -> None:
    calc = get_type(category.dynamic_type)

    if calc is None:
        return

    for row in calc.compute(category):
        # Reconcile the calculated row with stored measurements.
        ...
```

### Problem Solved

This pattern allows BMI, waist-to-height ratio, one-repetition maximum, and other calculated measurements to share the same reconciliation process while retaining separate formulas and dependencies. Without these strategies, `reconcile()` would require a growing conditional statement containing every formula, making calculation logic harder to extend and test independently.

**Evidence:** `wger/measurements/dynamic/base.py`, `wger/measurements/dynamic/types.py`, and `wger/measurements/dynamic/engine.py`.

---

## 3. Facade: Trophy Evaluation

### Pattern Roles

- **Facade:** `TrophyService`
- **Subsystem registry:** `CheckerRegistry`
- **Subsystem abstraction:** `BaseTrophyChecker`
- **Subsystem implementations:** `StreakChecker`, `VolumeChecker`, and `PersonalRecordChecker`
- **Domain classes managed through the facade:** `Trophy` and `UserTrophy`

`TrophyService` provides one entry point for evaluating and awarding trophies. It hides how checker classes are selected, how trophy conditions are evaluated, how duplicate awards are prevented, and how earned trophies are persisted.

```mermaid
classDiagram
    class TrophyService {
        <<Facade>>
        +evaluate_all_trophies(user) List~UserTrophy~
        +evaluate_trophy(user, trophy) UserTrophy
        +award_trophy(user, trophy, progress, context_data)
    }

    class CheckerRegistry {
        +create_checker(user, trophy) BaseTrophyChecker
        +get_checker_class(class_path)
    }

    class BaseTrophyChecker {
        <<Abstract>>
        +check() bool
        +get_progress() float
        +get_context_data() dict
    }

    class StreakChecker {
        +check() bool
    }

    class VolumeChecker {
        +check() bool
    }

    class PersonalRecordChecker {
        +check() bool
    }

    class Trophy {
        +checker_class
        +checker_params
        +is_active
        +is_repeatable
    }

    class UserTrophy {
        +progress
        +earned_at
        +context_data
    }

    TrophyService --> CheckerRegistry : requests checker
    TrophyService --> Trophy : evaluates
    TrophyService --> UserTrophy : creates
    CheckerRegistry --> BaseTrophyChecker : creates
    BaseTrophyChecker <|-- StreakChecker
    BaseTrophyChecker <|-- VolumeChecker
    BaseTrophyChecker <|-- PersonalRecordChecker
```

### Code Evidence

```python
class TrophyService:
    @classmethod
    def evaluate_trophy(cls, user, trophy):
        if not trophy.is_active:
            return None

        checker = CheckerRegistry.create_checker(user, trophy)
        if checker is None:
            return None

        if checker.check():
            context = checker.get_context_data()
            return cls.award_trophy(
                user,
                trophy,
                progress=100.0,
                context_data=context,
            )

        return None
```

The facade delegates checker creation to the registry:

```python
class CheckerRegistry:
    @classmethod
    def create_checker(cls, user, trophy):
        checker_class = cls.get_checker_class(trophy.checker_class)

        if checker_class is None:
            return None

        return checker_class(
            user=user,
            trophy=trophy,
            params=trophy.checker_params or {},
        )
```

### Problem Solved

The facade lets tasks and other callers request trophy evaluation without knowing which checker class is needed or how a `UserTrophy` is created. Without `TrophyService`, callers would need to coordinate checker selection, evaluation, duplicate-award rules, error handling, and persistence themselves. This would spread trophy logic across several parts of the application and make it more difficult to change consistently.

**Evidence:** `wger/trophies/services/trophy.py`, `wger/trophies/checkers/registry.py`, and `wger/trophies/checkers/base.py`.


# Part 2: Find a Pattern That Is Missing

## Missing Strategy Pattern in Exercise Synchronization

A **Strategy pattern** should be applied to the deletion processing in `handle_deleted_entries()` in `wger/exercises/sync.py`. The function currently reads the `model_type` from each remote deletion record and uses a long `if`/`elif` chain to decide how to delete an exercise, translation, image, or video.

### Current Code

```python
if model_type == DeletionLog.MODEL_EXERCISE:
    old_exercise = Exercise.objects.get(uuid=uuid)
    old_exercise.delete(
        replace_by=replaced_by_uuid if obj_replaced else None
    )

elif model_type == DeletionLog.MODEL_TRANSLATION:
    obj = Translation.objects.get(uuid=uuid)
    obj.delete()

elif model_type == DeletionLog.MODEL_IMAGE:
    obj = ExerciseImage.objects.get(uuid=uuid)
    obj.delete()

elif model_type == DeletionLog.MODEL_VIDEO:
    obj = ExerciseVideo.objects.get(uuid=uuid)
    obj.delete()
```

**Evidence:** `wger/exercises/sync.py`, in the `handle_deleted_entries()` function.

## Concrete Problem

`handle_deleted_entries()` is responsible for fetching deletion records, selecting the correct behavior, accessing several different models, handling exercise replacement, and reporting results. Every time another synchronized model becomes deletable, this function must be modified with another branch and another model dependency. The exercise branch is already substantially more complicated than the others because it also redirects routine and workout-log references before deletion.

This makes the function less cohesive and increases the chance that a change for one model will affect deletion processing for the others.

## Proposed Strategy Pattern

A common `DeletionStrategy` interface could define a method such as `delete(entry, print_fn)`. Each model type would then have its own strategy:

- `ExerciseDeletionStrategy`
- `TranslationDeletionStrategy`
- `ImageDeletionStrategy`
- `VideoDeletionStrategy`

A registry would associate each `DeletionLog` model type with the appropriate strategy. The synchronization loop would select a strategy and invoke the same operation regardless of the model being deleted.

```python
class DeletionStrategy:
    def delete(self, entry, print_fn):
        raise NotImplementedError


class ExerciseDeletionStrategy(DeletionStrategy):
    def delete(self, entry, print_fn):
        # Handle replacement references and delete the exercise.
        ...


class TranslationDeletionStrategy(DeletionStrategy):
    def delete(self, entry, print_fn):
        Translation.objects.filter(uuid=entry['uuid']).delete()


DELETION_STRATEGIES = {
    DeletionLog.MODEL_EXERCISE: ExerciseDeletionStrategy(),
    DeletionLog.MODEL_TRANSLATION: TranslationDeletionStrategy(),
    DeletionLog.MODEL_IMAGE: ImageDeletionStrategy(),
    DeletionLog.MODEL_VIDEO: VideoDeletionStrategy(),
}
```

The main function would then contain only the shared synchronization workflow:

```python
strategy = DELETION_STRATEGIES.get(data['model_type'])

if strategy is not None:
    strategy.delete(data, print_fn)
```

## GRASP Connection

The current design violates **Protected Variations** because `handle_deleted_entries()` depends directly on every supported model type and its deletion details. Adding a new deletion type requires the central synchronization function to change.

Applying Strategy restores **Protected Variations through Polymorphism**. The synchronization function would depend on the stable `DeletionStrategy` interface, while each varying deletion algorithm would be isolated in its own cohesive class. New deletion types could then be introduced by adding and registering another strategy without rewriting the existing synchronization workflow.

# Part 3: Implement the Strategy Pattern

## Before

Previously, `handle_deleted_entries()` contained an `if`/`elif` branch for every supported deletion type:

```python
if model_type == DeletionLog.MODEL_EXERCISE:
    old_exercise = Exercise.objects.get(uuid=uuid)
    old_exercise.delete(replace_by=replaced_by_uuid)

elif model_type == DeletionLog.MODEL_TRANSLATION:
    obj = Translation.objects.get(uuid=uuid)
    obj.delete()

elif model_type == DeletionLog.MODEL_IMAGE:
    obj = ExerciseImage.objects.get(uuid=uuid)
    obj.delete()

elif model_type == DeletionLog.MODEL_VIDEO:
    obj = ExerciseVideo.objects.get(uuid=uuid)
    obj.delete()
```

This function had to know how every model was deleted. Adding another deletion type required modifying the central synchronization function.

## After

A common strategy interface and separate concrete strategies now encapsulate the deletion behavior:

```python
class DeletionStrategy(ABC):
    @abstractmethod
    def delete(self, entry, print_fn):
        pass


class ExerciseDeletionStrategy(DeletionStrategy):
    def delete(self, entry, print_fn):
        exercise = Exercise.objects.get(uuid=entry['uuid'])
        exercise.delete(replace_by=entry['replaced_by'])


class ImageDeletionStrategy(ModelDeletionStrategy):
    model = ExerciseImage
    label = 'image'


class VideoDeletionStrategy(ModelDeletionStrategy):
    model = ExerciseVideo
    label = 'video'
```

The concrete strategies are selected through a registry:

```python
DELETION_STRATEGIES = {
    DeletionLog.MODEL_EXERCISE: ExerciseDeletionStrategy(),
    DeletionLog.MODEL_TRANSLATION: TranslationDeletionStrategy(),
    DeletionLog.MODEL_IMAGE: ImageDeletionStrategy(),
    DeletionLog.MODEL_VIDEO: VideoDeletionStrategy(),
}
```

The synchronization function now performs only strategy selection and dispatch:

```python
for data in get_paginated(url, headers=wger_headers()):
    strategy = deletion_strategy_for(data['model_type'])

    if strategy is not None:
        strategy.delete(data, print_fn)
```

## What Is Easier to Change

Each deletion algorithm is now isolated in its own class. Adding another deletable model requires creating a new `DeletionStrategy` implementation and registering it, rather than adding another branch to `handle_deleted_entries()`.

The exercise-specific replacement behavior can also change without affecting translation, image, or video deletion. Each strategy can be tested independently, while the synchronization function remains small and stable.

## Verification

The exercise synchronization test suite contains tests for:

- Registration of every `DeletionLog` model type
- Exercise deletion and reference replacement
- Routine-cache invalidation
- Translation deletion
- Image and video deletion

All 13 tests passed, and Ruff reported no linting or formatting problems.

## Commit

```text
A8: Apply Strategy to DeletionLog
```

<img width="700" height="386" alt="image" src="https://github.com/user-attachments/assets/5c544555-4967-4dfe-9096-6528a356706f" />

# Part 4: A GRASP Refactoring

`RoutineSerializer` previously enforced the maximum duration and date-order rules using data owned by `Routine`, which violated **Information Expert**. I moved this validation into `Routine.clean()`, while the serializer now delegates to the model and translates any validation errors into API responses. This arrangement keeps the domain rule with the class that owns `start`, `end`, `duration`, and `MAX_DURATION_DAYS`, making it reusable outside the API and keeping the serializer focused on input conversion.

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/4cc9f262-38ef-4f3d-83e1-a8f0a98a0113" />

# Part 5: GoF and GRASP

GRASP principles guide decisions about which object should receive a responsibility, while GoF patterns provide reusable structures for organizing those responsibilities. In this project, the original `handle_deleted_entries()` function selected and performed deletion behavior for exercises, translations, images, and videos, violating GRASP **Protected Variations** because it depended directly on every deletion type. Applying the GoF **Strategy pattern** created separate `DeletionStrategy` classes behind a common interface, using GRASP **Polymorphism** to isolate each deletion algorithm and protect the synchronization process from future variations. GRASP therefore identified the responsibility problem, while the GoF pattern supplied a proven structure for correcting it.