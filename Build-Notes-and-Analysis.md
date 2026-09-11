# Build Notes

## Overview

For this project, I built and ran wger locally from my own fork of the source repository. I used wger's official Docker development environment with SQLite. The Docker development environment is configured to use the source code from my local wger repository rather than a prebuilt production version of the application.

## Prerequisites

The following tools were installed before starting the build:

* Git
* Docker Desktop
* Docker Compose
* Web browser
* Code editor

Docker Desktop provides the Docker environment used to run the application's dependencies locally.

## Repository Setup

I already had my fork of the wger repository cloned locally:

```text
CSCI 360/
├── wger/
└── docker/
```

The `wger` directory contains my fork and is the repository where I will make my changes throughout the semester.

I cloned wger's separate Docker repository alongside my wger repository:

```bash
git clone https://github.com/wger-project/docker.git
```

I used the `dev` environment because it is the development configuration that uses SQLite:

```bash
cd docker/dev
```

I then created the environment configuration file:

```bash
cp .env.example .env
```

## Configuring the Development Environment

The Docker development environment needs to know the location of the wger source code. I configured `WGER_CODEPATH` inside `.env` to point to my local wger repository:

```text
WGER_CODEPATH=/Users/simonsalazarmarin/Desktop/CSCI 360/wger
```

This allows the Docker development environment to run and watch the source code from my own local clone.

## Starting the Docker Environment

With Docker Desktop running, I started the development environment from `docker/dev`:

```bash
docker compose up --watch
```

Docker downloaded the required images, built the wger development image, and started the required containers.

I verified that the containers were running with:

```bash
docker compose ps
```

The development environment included the `web` container for wger and the `cache` container running Redis.

## Entering the Development Container

In a second terminal, I navigated to the Docker development directory:

```bash
cd "/Users/simonsalazarmarin/Desktop/CSCI 360/docker/dev"
```

I then entered the running wger web container:

```bash
docker compose exec web /bin/bash
```

This opened a shell inside the development environment:

```text
wger@<container-id>:~/src$
```

## Bootstrapping wger

Inside the container, I initialized the application with:

```bash
wger bootstrap
```

The bootstrap process initializes the application and its database and installs/builds the required frontend dependencies.

### Problem Encountered During Bootstrap

My first attempt to run `wger bootstrap` failed during the Django database migrations with the following error:

```text
ImportError: cannot import name 'validate_timezone'
from 'wger.core.models.profile'
```

The migration:

```text
wger/core/migrations/0029_userprofile_timezone.py
```

expected a `validate_timezone` function that was not present in my local version of:

```text
wger/core/models/profile.py
```

After checking my Git repository, I determined that my fork was behind the current upstream wger repository.

My repository was configured with:

```text
origin   -> my GitHub fork
upstream -> official wger repository
```

I downloaded the latest upstream changes:

```bash
git fetch upstream
```

Then merged the current upstream `master` branch into my local `master` branch:

```bash
git merge upstream/master
```

I also synchronized any changes from my GitHub fork when necessary:

```bash
git fetch origin
git merge origin/master
```

After confirming the working tree was clean, I pushed the synchronized branch back to my fork:

```bash
git push origin master
```

Because Docker was running with `--watch`, it detected the source changes and automatically rebuilt the wger development image.

The rebuild completed successfully, and I verified that both containers were running:

```bash
docker compose ps
```

I then entered the rebuilt container again:

```bash
docker compose exec web /bin/bash
```

and reran:

```bash
wger bootstrap
```

This time the bootstrap completed successfully.

During the frontend build, Dart Sass displayed multiple deprecation warnings related to Bootstrap's Sass code. These were warnings rather than build errors and did not prevent wger from building successfully.

## Loading Exercise Data

After successfully bootstrapping the application, I populated the local installation with exercise data:

```bash
python3 manage.py sync-exercises
```

This provides exercise information that can be used when creating workouts in the local application.

## Running wger

Inside the web container, I started Django's development server with:

```bash
python3 manage.py runserver 0.0.0.0:8000
```

The locally built application was then accessible in a web browser at:

```text
http://localhost:8000
```

The development login credentials are:

```text
Username: admin
Password: adminadmin
```

I successfully accessed the locally running wger application through my browser.

## Starting the Application Again

To run the application again after stopping it, first make sure Docker Desktop is running.

From the Docker development directory:

```bash
cd "/Users/simonsalazarmarin/Desktop/CSCI 360/docker/dev"
docker compose up --watch
```

Leave this terminal running.

In a second terminal:

```bash
cd "/Users/simonsalazarmarin/Desktop/CSCI 360/docker/dev"
docker compose exec web /bin/bash
```

Then start the Django development server:

```bash
python3 manage.py runserver 0.0.0.0:8000
```

The application can then be accessed at:

```text
http://localhost:8000
```

The bootstrap and exercise synchronization commands do not need to be repeated every time unless the development environment or database needs to be recreated.

## Build Result

wger was successfully built from the source code in my fork and is running locally using the project's Docker development environment. The application is functional and can be used to perform normal user actions such as creating and managing workout routines.

# Analysis and Design

For my wger project, analysis would focus on understanding how the existing fitness application works before deciding how I would change it. For example, if I wanted to improve the workout-planning functionality, I would investigate how wger currently represents workout routines, exercises, sets, and repetitions, and trace what happens when a user creates or edits a workout. This would involve examining the relevant Django models, views or API endpoints, and frontend components and determining how information moves between them. The goal of the analysis would be to understand the current behavior, constraints, and relationships in the existing system without yet deciding how I am going to modify it.

Design would begin once I understand that existing behavior and have identified what needs to change. Using the same workout-planning example, I might decide that a new feature should be implemented by extending an existing workout model rather than creating a separate model, determine what new fields or relationships are necessary, decide which API endpoints or user-interface components need to change, and determine how the feature should fit into wger's existing architecture. In other words, my analysis would answer questions such as "How does wger currently create and store a workout?", while my design would answer "How should I modify that existing structure to implement the new behavior without disrupting the rest of the application?"

# Initial Domain Model

<p align="center">
   <img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/f970fe8d-dd80-4d9a-837c-4c06b1edcc7a" />
</p>

# The Representational Gap

| Domain concept | Where it lives in the code | How close is the match? |
|---|---|---|
| Training Plan | `Routine` in `routine.py`; `RoutineSerializer` in `serializers.py`; `RoutineViewSet` in `views.py` | **Very close.** `Routine` directly represents a user-owned, named, date-bounded workout plan. It also supports templates and public plans, which still fit naturally with the real-world idea of a reusable training plan. |
| Exercise Prescription | `Slot` in `slot.py`; `SlotEntry` in `slot_entry.py`; `SetsConfig`, `RepetitionsConfig`, `WeightConfig`, `RestConfig`, and `RiRConfig`; nested structures in `serializers.py` | **Poor to moderate.** The domain concept is simple: an exercise planned for a workout with targets such as sets, repetitions, weight, rest, and RIR. In the code, that idea is split across `SlotEntry`, its parent `Slot`, and several configuration classes. This representational gap makes the system harder to understand because developers and API clients must combine several objects to reconstruct one planned exercise prescription. |
| Exercise Performance | `WorkoutLog` in `log.py`; `WorkoutLogSerializer` in `serializers.py`; `WorkoutLogViewSet` in `views.py` | **Close, but not exact.** `WorkoutLog` represents the actual performance of an exercise and stores values such as repetitions, weight, rest, RIR, and target values. However, the real-world concept of one performed set is not represented as a separate domain object; instead, that information is bundled into `WorkoutLog`. This keeps the implementation compact, but it can make the boundary between a performed exercise and an individual performed set less explicit. |

# Iteration in a live project

wger’s current development most resembles the Construction phase, with some Transition activity. The system has a mature architecture, established Django applications, extensive tests, API serializers, migrations, mobile synchronization, and multiple previous releases, so it is clearly beyond Inception and the initial architectural risk-solving of Elaboration. Recent commits continue adding and refining functionality, such as timezone-aware workout sessions, measurement synchronization, OAuth2, API improvements, password hashing, and progression behavior. However, it also has Transition characteristics because release 2.7 includes breaking-change documentation, migration instructions, compatibility handling for older mobile clients, and deployment guidance. The project is therefore best described as iterative Construction while continuously preparing and supporting real users in Transition. Evidence includes CHANGELOG.md, SECURITY.md, and the release history on [GitHub](https://github.com/wger-project/wger/releases).

A single iteration appears to begin with an enhancement, bug report, dependency update, or release task from the issue tracker, then proceed through a focused code change, tests, migrations or API compatibility work where necessary, and finally merge into the main branch or release branch. The recent history shows tightly scoped commits such as “Mark labels further fields as explicitly nullable,” “Cache the generated OpenAPI schema,” and “Stamp body weight entries with the unit they were written in,” mixed with translation updates, dependency upgrades, and pull-request merges. A larger iteration groups many such changes into a release: version 2.7 combines new health-data synchronization, revamped measurements, calculated categories, OAuth2, timezone handling, workout-session changes, bug fixes, and upgrade instructions. The public issue tracker shows the continuing input stream: open requests range from double-progression behavior and per-set notes to PowerSync reliability and new exercise filters. Thus, an iteration is not a single fixed-length cycle; it is a sequence of issue or maintenance changes validated by tests and review, followed by periodic release packaging and deployment support.




