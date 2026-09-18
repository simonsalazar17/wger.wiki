# Requirements (FURPS+)

| Category | Requirement | Evidence |
|---|---|---|
| Functional | The system shall allow users to create workout routines and track diet plans, body weight, and custom measurements. | The project README lists custom workout routines and comprehensive tracking as core capabilities in `README.md` (line 15). |
| Usability | The web interface shall provide accessible labels and alternative text for important navigation controls and images. | The main navigation gives the logo alternative text and the collapsible menu an `aria-label` in `wger/core/templates/navigation.html` (line 5). The ingredient pagination control also has a translated accessible label in `wger/nutrition/templates/ingredient/overview.html` (line 54). |
| Reliability | When a PowerSync upload fails because of a temporary database problem, the system shall return a retryable error instead of silently discarding the update. | The upload view converts deadlocks, timeouts, and dropped connections into HTTP 503 responses so that clients retry in `wger/core/api/views.py` (line 455). This behavior is verified by a test in `wger/core/tests/test_powersync.py` (line 77). |
| Performance | For overview resources configured to use caching, a repeated request shall require no database queries for the underlying resource. | The shared API test first populates the cache and then asserts that the second request performs zero resource queries in `wger/core/tests/api_base_test.py` (line 168). The API also applies a configurable cache lifetime in `wger/core/api/views.py` (line 287). |
| Suportability | The application shall be localizable and support multiple configured languages without changing its core business logic. | Django’s locale middleware is enabled in `settings/settings_global.py` (line 176), and the same file defines the supported languages and translation-file location at `settings/settings_global.py` (line 388). The repository also contains translation directories for 37 locales under `wger/locale/`. |
| + (Licensing) | The application shall be distributed under the AGPL-3.0-or-later license | This implementation constraint is stated in [README.md (line 30)] `wger/README.md:30`, and the complete license text is included in `LICENSE.txt `(line 1)|


# Actors

**Primary actor:** A fitness user is the primary actor because they use wger to create workout routines and track exercise, nutrition, body weight, and other measurements.

**Supporting actor:** Open Food Facts is a supporting actor because its external food database supplies ingredient and nutritional information to wger.

**Offstage actor:** A data-protection regulator is an offstage actor because they care about how wger protects users’ personal and health-related information even though they do not interact with the application directly.## 


# Brief Use cases

**Create Workout Routine:** A registered fitness user opens the **Add Routine** screen, enters the routine’s name and schedule, adds training days and exercises with their desired sets, repetitions, weights, and rest periods, and saves the routine so it can guide future workouts. This behavior is implemented by the `RoutineViewSet` class in `manager/api/views.py` (line 91) and the `routine/add` UI route in `manager/urls.py` (line 65).

**Create Nutrition Plan:** A registered fitness user creates a nutrition plan, adds meals to it, selects ingredients and quantities for each meal, and saves the completed plan so that the system can calculate and display its nutritional values. This behavior is implemented by the `NutritionPlanViewSet`, `MealViewSet`, and `MealItemViewSet` classes in `nutrition/api/views.py` (line 269) and displayed through the nutrition plan screens defined in `nutrition/urls.py` (line 31).

**Track Body Weight:** A registered fitness user records their current weight and date, after which the system stores the measurement using the user’s preferred weight unit and displays it with previous entries so they can monitor changes over time. This behavior is implemented by the `WeightEntryViewSet` class in `weight/api/views.py` (line 30) and the **Weight Overview** screen defined in `weight/urls.py` (line 40).

# Fully-Dressed Use Cases

## Use Case: Create Workout Routine

**Primary Actor:** Registered fitness user.

**Stakeholders and Interests:** The fitness user wants an organized workout schedule that matches their training goals. A trainer may want the routine to contain clear exercises and progression settings. The system owner wants routine data to remain valid and associated with the correct user.

**Preconditions:** The user is authenticated and has opened the Add Routine screen.

**Success Guarantee:** A new routine belongs to the user and contains the selected schedule, training days, exercises, and exercise parameters.

**Main Success Scenario:**

1. The user opens the Add Routine screen.
2. The system displays the routine form.
3. The user enters a name, description, start date, and end date.
4. The user submits the routine.
5. The system validates the dates and creates the routine under the user’s account.
6. The user adds training days to the routine.
7. The user adds exercises and specifies parameters such as sets, repetitions, weight, and rest.
8. The system saves the routine structure and displays the completed schedule.

**Extensions:**

3a. The end date is earlier than the start date:

1. The system rejects the routine and reports that the end date cannot be before the start date.
2. The user corrects the dates and submits the routine again.

3b. The selected duration exceeds the maximum permitted routine duration:

1. The system rejects the routine and reports the maximum allowed duration.
2. The user selects a shorter date range and submits it again.

**Special Requirements:** Only the owner or an authorized trainer may modify the routine, and private workout history must remain inaccessible to other users.

**Implemented in:** The Add Routine route in `manager/urls.py` (line 65), `RoutineViewSet` in `manager/api/views.py` (line 91), and `RoutineSerializer` in `manager/api/serializers.py` (line 51).

## Use Case: Create Nutrition Plan

**Primary Actor:** Registered fitness user.

**Stakeholders and Interests:** The fitness user wants to organize meals and understand their nutritional totals. The system owner wants every meal to belong to the correct user’s plan and all quantities to be valid.

**Preconditions:** The user is authenticated, and ingredients are available in the food database.

**Success Guarantee:** A nutrition plan containing the user’s meals and ingredients is saved, and its nutritional totals are available.

**Main Success Scenario:**

1. The user opens the nutrition plan overview and chooses to create a plan.
2. The system displays the nutrition plan form.
3. The user enters the plan’s description, dates, and nutritional goals.
4. The system creates the plan and assigns it to the user.
5. The user adds a meal with a name and approximate time.
6. The system saves the meal under the nutrition plan.
7. The user selects an ingredient, quantity, and weight unit for the meal.
8. The system saves the meal item and calculates the plan’s energy, protein, carbohydrate, fat, fiber, and sodium totals.
9. The system displays the completed nutrition plan.

**Extensions:**

5a. The submitted meal contains a missing or malformed plan reference:

1. The system rejects the request with a validation error identifying the plan field.
2. The user returns to their plan and adds the meal again.

5b. The submitted meal references another user’s nutrition plan:

1. The system denies the request and does not create the meal.

7a. The ingredient amount is below 1 or above 1,000:

1. The system rejects the meal item with a validation error.
2. The user enters an allowed quantity and submits it again.

**Special Requirements:** Nutrition plans, meals, and meal items must remain private to their owner.

**Implemented in:** `NutritionPlanViewSet`, `MealViewSet`, and `MealItemViewSet` in `nutrition/api/views.py` (line 269); their serializers in `nutrition/api/serializers.py` (line 212); and nutritional calculations in `nutrition/models/plan.py` (line 129).

## Use Case: Track Body Weight

**Primary Actor:** Registered fitness user.

**Stakeholders and Interests:** The fitness user wants to record weight consistently and monitor changes over time. The system owner wants measurements to be plausible, private, correctly ordered, and stored with the appropriate unit.

**Preconditions:** The user is authenticated and has selected kilograms or pounds as their preferred weight unit.

**Success Guarantee:** The new weight measurement is saved under the user’s official body-weight category and appears in their weight history.

**Main Success Scenario:**

1. The user opens the Weight Overview screen.
2. The system displays the user’s weight history in chronological order using their preferred unit.
3. The user enters a weight and measurement date.
4. The user submits the measurement.
5. The system validates the value according to the user’s preferred unit.
6. The system saves the measurement and records the unit used.
7. The system displays the new entry with the user’s previous measurements.

**Extensions:**

3a. The entered weight is outside the permitted range for the selected unit:

1. The system rejects the entry and displays the allowed range.
2. The user corrects the weight and submits it again.

6a. The user does not yet have an official body-weight category:

1. The system creates an official category using the user’s preferred unit.
2. The system saves the measurement in the new category.

**Special Requirements:** Weight records must be visible only to their owner. Kilogram values must be between 20 and 350, while pound values must be between 44 and 770.

**Implemented in:** The Weight Overview route in `weight/urls.py` (line 40), `WeightEntryViewSet` in `weight/api/views.py` (line 30), `WeightEntrySerializer` in `weight/api/serializers.py` (line 31), and the unit-specific limits in `measurements/limits.py` (line 62).

# Use Case Diagram

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/be13ca2f-79a4-4e27-95c0-863acc1af707" />

# AI Use Log

- Tool used: OpenAI Codex
- Used AI to examine the wger repository and identify evidence for the FURPS+ requirements.
- Used AI to help identify the project’s actors and draft three brief and fully dressed use cases.
- Used AI to generate the PlantUML use-case diagram.
- I corroborated and double-checked the AI’s responses against the project’s source code, tests, configuration files, and documentation.
- I reviewed and revised the final responses before including them in the assignment.




