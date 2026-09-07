# Project Analysis Screenshots

<img width="507" height="311" alt="image" src="https://github.com/user-attachments/assets/7624d345-48c2-4ea8-bcf0-4d8092d6ed46" />

<img width="485" height="228" alt="image" src="https://github.com/user-attachments/assets/92dd1eea-9a3f-46c7-9fb7-2f184d414db8" />

<img width="425" height="446" alt="image" src="https://github.com/user-attachments/assets/c9522b3c-14ec-46a4-bf33-3085da6a3201" />

<img width="424" height="452" alt="image" src="https://github.com/user-attachments/assets/0e87381d-5343-43b9-9e9f-4bade4da4169" />

<img width="468" height="512" alt="image" src="https://github.com/user-attachments/assets/07fcb40d-b29c-4177-a64a-0811860686bf" />


# Course Outcomes Analysis (Antigravity)

## 1. Describe and evaluate how iteration with an agile approach works to create a resilient OO analysis and design process such as the Unified Process.
### Fit: Weak. 
While wger is an iterative, open-source project with a decade-long git history documented in CHANGELOG.md and maintained via continuous integration workflows in .github/workflows/, it was developed using an organic GitHub-flow agile model rather than the disciplined Unified Process (UP). You can examine how features like the workout manager evolved from basic logs into structured routines, but the project has no historical records of formal UP milestones, Inception-phase risk lists, or Elaboration-phase architectural baselines. Fulfilling this outcome requires retrofitting academic UP concepts onto an open-source development lifecycle that never formally followed them.

## 2. Work in teams to design software.
### Fit: Strong. 
The repository’s modular architecture enables a team to partition responsibilities cleanly across decoupled Django applications, such as workout tracking in wger/manager/, exercise management in wger/exercises/, and nutritional planning in wger/nutrition/. Team collaboration standards are directly supported by project artifacts, including pull request conventions in .github/pull_request_template.md, onboarding instructions in .github/contributing.md, and automated test gating in .github/workflows/tests.yml.

## 3. Analyze a software application problem with use cases.
### Fit: Strong. 
wger addresses distinct, goal-oriented fitness problems that map naturally into fully dressed use cases with concrete actors, preconditions, and success guarantees. For example, you can model the primary use case "Execute and Log Workout Session", in which an authenticated user creates a WorkoutSession, steps through exercises defined in SlotEntry, records sets and weights into WorkoutLog, and triggers trophy evaluations. Extensions and alternative flows—such as substituting an exercise or handling validation failures—are explicitly handled in wger/manager/views/routine.py.

## 4. Produce a conceptual domain model with UML class diagram, associations, roles, multiplicities.
### Fit: Strong. 
The project possesses an extensive, highly relational domain model defined via the Django ORM that translates directly into a UML domain model. Within the workout subsystem alone, a User owns 0..* 
Routine objects, each Routine contains 1..* Day entities (related_name='days'), each Day contains 0..* Slot containers, and each Slot aggregates SlotEntry records that reference Exercise instances. Exact multiplicities, foreign key roles, cascade rule (on_delete=models.CASCADE), and composite aggregates are clearly documented in these model files.

## 5. Use System Sequence Diagrams to illustrate operations.
### Fit: Strong. 
System Sequence Diagrams (SSDs) treat the system as a black box to illustrate actor-initiated system events crossing the system boundary. In wger, incoming HTTP POST/PUT requests directly represent Larman-style system events: for example, a mobile or web client invoking the REST endpoint in wger/manager/api/views.py generates system events like createWorkoutSession(date, impression) and logSet(slot_entry_id, reps, weight). The parameters, validation error responses (HTTP 400), and serialized JSON return payloads provide all necessary data to construct rigorous SSDs with return values.

## 6. Produce operation contracts.
### Fit: Strong. 
State-modifying operations in wger allow for clear specification of Preconditions and Postconditions (instances created, attributes mutated, and associations formed or severed). A prime candidate is the copy_routine operation in wger/manager/views/routine.py: the Precondition requires an authenticated User and an existing Routine entity where request.user == routine.user or routine.is_public == True; the Postconditions dictate that a new instance of Routine is created, cloned instances of Day and SlotEntry are instantiated, and foreign key associations are re-pointed to the newly cloned routine.

## 7. Describe and evaluate the most common logical architectures for software systems and the nature of message passing among architectural components.
### Fit: Strong. 
wger is a multi-tier, decoupled architecture with synchronous and asynchronous message-passing mechanisms. The presentation tier serves HTML templates and REST APIs defined in wger/urls.py; the domain tier consists of modular applications like wger/manager/and wger/exercises/; and the persistence tier utilizes the Django ORM connected to PostgreSQL. Message passing is demonstrated synchronously via Django's in-process signals in wger/trophies/signals.py and asynchronously across independent processes via Celery message queues (wger/celery_configuration.py
and wger/tasks.py), orchestrated across containers in extras/docker/production/docker-compose.yml.

## 8. Explain the nature and use of software patterns and give at least one illustrative example complete with code.
### Fit: Strong. 
Multiple design patterns are readily identifiable, including Model-View-Template (architectural), Active Record (persistence), and Strategy (checkers). A clear, illustrative example is the Observer (Publish-Subscribe) pattern implemented with Django signals in wger/trophies/signals.py: the handler @receiver(post_save, sender=WorkoutLog) subscribes to save events on WorkoutLog, completely decoupling the logging subsystem from trophy evaluation by delegating to TrophyService to update user statistics and award badges whenever a workout is recorded.

## 9. Demonstrate the basics of software object design and the assignment of responsibilities and collaborations with reference to GRASP.
### Fit: Strong. 
GRASP principles are readily demonstrated across wger: Controller is exemplified by API ViewSets in wger/manager/api/views.py handling system events; Information Expert is seen in domain methods on Routine that compute aggregate volume and structure because they hold the underlying day and slot collections; Creator governs how Routine spawns Day entities; and Low Coupling / High Cohesion can be defended by examining app boundaries (such as isolating nutrition in wger/nutrition/ from weight tracking in wger/weight/), while also critiquing the high coupling between models and Django's ORM.

## 10. Use UML activity diagrams to analyze and model processes.
### Fit: Strong. 
The project contains multi-step, branching workflows well suited for UML activity diagrams featuring decision diamonds, fork bars, and swimlanes. A prime candidate is the workout session completion process: an actor submits logged sets to wger/manager/api/views.py, input validation is performed in wger/manager/api/validators.py, the database commits the transaction, and the system forks into parallel execution—synchronously rendering the response while firing an asynchronous Celery task in 
wger/tasks.py and triggering trophy evaluations in wger/trophies/signals.py.

## 11. Use UML state diagrams to analyze and model states.
### Fit: Weak. 
This is a distinct weak spot in wger. The domain models are primarily CRUD records and historical event logs (WorkoutLog, WeightEntry, NutritionPlan) rather than finite-state machines (FSMs) with complex lifecycles, transition guards, and entry/exit actions. Neither 
WorkoutSession nor Routine utilizes a state-machine engine (like django-fsm) or discrete lifecycle states (such as Draft -> Submitted -> Approved -> Archived). While one could construct a trivial two-state diagram (e.g., session in-progress vs. finished), the codebase lacks the event-driven state complexity required to rigorously demonstrate advanced state modeling.

## 12. Demonstrate basic design principles.
### Fit: Strong. 
SOLID and core design principles can be demonstrated and evaluated directly. The Single Responsibility Principle (SRP) is reflected in the separation between data models (wger/manager/models/), serialization/validation (wger/manager/api/serializers.py), and authorization rules (
wger/manager/api/permissions.py). The Open/Closed Principle (OCP) is demonstrated by the pluggable trophy registry in 
wger/trophies/checkers/registry.py, where new achievement rules can be registered without altering core evaluation code, while Django's "fat model" design offers opportunities to discuss where design principles are intentionally traded off for framework convenience.

## 13. Explain and implement test-driven development.
### Fit: Moderate to Weak. 
wger possesses an automated regression test suite located across directories like wger/manager/tests/ and wger/core/tests/subclassing 
WgerTestCase. However, the existing codebase was not authored using strict Test-Driven Development (TDD). You cannot prove TDD simply by pointing to existing tests written post-hoc; to fulfill this outcome, you must independently write a new feature or bugfix (e.g., adding a custom validator in wger/manager/api/validators.py) and demonstrate the red-green-refactor cycle through a sequence of git commits.

## 14. Exhibit a basic working knowledge of GUI development using an IDE.
### Fit: Bad / Poor. 
This outcome is a severe misfit for wger. The project is a web application that generates its user interface through server-side Django HTML/CSS templates in wger/core/templates/ and JavaScript assets managed via package.json. It contains no desktop GUI created with visual, drag-and-drop IDE form designers (such as JavaFX Scene Builder, NetBeans GUI Builder, Visual Studio WinForms/WPF designers, or Qt Designer). Writing HTML/CSS in an IDE text editor does not satisfy traditional "GUI development using an IDE" competencies.

## 15. Produce a Software Architecture Document.
### Fit: Strong. 
wger is an ideal candidate for a comprehensive Software Architecture Document (SAD) structured around Kruchten's 4+1 View Model. You can detail the Logical View through Django's modular app decomposition; the Process View through concurrency and Celery background workers in 
wger/celery_configuration.py and wger/tasks.py; the Deployment View via multi-container configurations in extras/docker/production/dockercompose.yml; the Implementation View using packaging specifications in pyproject.toml; and the Use Case View via workout and nutrition tracking scenarios.

## 16. Write and present orally analyses of topics in software analysis and design.
### Fit: Moderate (Context-Dependent). 
This is a communication-oriented outcome evaluated on your presentation delivery and written reports rather than a technical artifact in the repository. Nonetheless, wger provides substantial architectural case studies to defend orally: you can analyze the architectural tradeoffs between Active Record ORM coupling and domain purity, the performance impact of offloading tasks to Celery in 
wger/tasks.py, or how authorization boundaries are enforced in wger/manager/api/permissions.py. The codebase supplies the engineering substance, but achieving this outcome depends entirely on your own oral and written presentations.

## 17. Incorporate misuse/abuse cases in the system design.
### Fit: Strong. 
Because wger manages private health, weight, and workout logs, it provides direct examples of misuse and abuse modeling. A major threat is Insecure Direct Object References (IDOR) and cross-tenant privilege escalation, where an attacker attempts to view, mutate, or link another user's workout data. This misuse case is explicitly defended in RoutinePermission in wger/manager/api/permissions.py via OWNER_ONLY_ACTIONS, and is verified by dedicated automated security tests such as test_create_with_foreign_slot_entry_is_forbidden in wger/manager/tests/test_api_ownership_checks.py

## Strongest Outcomes:
1. Outcome 4: Produce a Conceptual Domain Model with UML Class Diagram, Associations, Roles, Multiplicities
Why it fits: The core workout tracking subsystem has a rich, multi-level hierarchy that mirrors classic Larman-style domain modeling textbooks.
Codebase Evidence:
wger/manager/models/routine.py: Routine model acting as an aggregate root owned by a Django User.
wger/manager/models/day.py: Day has an explicit ForeignKey('Routine', related_name='days', on_delete=models.CASCADE), creating a 
1 to 1..∗
1 to 1..∗ composition.
wger/manager/models/slot.py and slot_entry.py: SlotEntry links each slot to Exercise with explicit ordering, multiplicities, and configuration constraints.

2. Outcome 7: Describe and Evaluate Logical Architectures & Message Passing
Why it fits: Many student projects are simple monolithic apps with no real message passing. wger demonstrates a true distributed multi-tier architecture with both in-process synchronous event dispatching and cross-process asynchronous message passing.
Codebase Evidence:
In-process synchronous messaging: Django signals in wger/trophies/signals.py use @receiver(post_save, sender=WorkoutLog) to notify the trophy service whenever a workout is saved.
Asynchronous inter-process messaging: Background message brokers and workers configured via Celery in wger/celery_configuration.py and executed in wger/tasks.py.
Tier decoupling: REST APIs in wger/urls.py, application logic in modular apps, and container topology defined in extras/docker/production/docker-compose.yml.

## Weakest Outcomes

1. Outcome 14: Exhibit a Basic Working Knowledge of GUI Development Using an IDE
Why it's a bad fit: wger is a web application, not a desktop application. It has no graphical user interface built with visual, drag-and-drop IDE form designers (such as JavaFX Scene Builder, NetBeans Swing Designer, or Visual Studio WPF/WinForms Designer).
Codebase Evidence:
Presentation is rendered via Django HTML templates in wger/core/templates/ and JavaScript packages configured via package.json.

2. Outcome 11: Use UML State Diagrams to Analyze and Model States
Why it's a weak fit: wger is a CRUD- and event-log-driven system, not a finite-state machine (FSM). Models record historical events (WorkoutLog, WeightEntry) rather than stateful entities with complex transitions, guards, and transition actions.
Codebase Evidence:
Neither Routine nor WorkoutSession has a status lifecycle machine or uses libraries like django-fsm. They simply store raw timestamps, foreign keys, or booleans (is_public).

