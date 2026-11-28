<div align="center">

<img src="docs/assets/gesture-drone-hero.png" alt="Gesture-Based Drone Control — Fly by Hand." width="100%"/>

</div>

# Gesture-Based Drone Control

### Fly by Hand.

**Turn hand gestures into real-time drone commands using computer
vision.**

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-4285F4?style=flat-square&logo=google&logoColor=white)](https://mediapipe.dev/)
[![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-Build-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#getting-started">Getting Started</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#contributing">Contributing</a>
</p>
<hr/>

## Overview

Gesture-Based Drone Control is a computer-vision application that
interprets a user's hand gestures and translates them into drone-control
commands. A camera captures the user's hand, MediaPipe detects hand
landmarks, and a gesture-recognition pipeline classifies the movement
before passing an accepted command to the selected drone adapter.

The application brings together gesture interaction, drone simulation
and control adapters, a live dashboard, and supporting services. It also
supports alternative input methods so the system can be explored without
relying exclusively on hand gestures.

> **Hardware note:** The repository includes simulator and dummy-adapter
> workflows. Physical-drone support is adapter-dependent and must be
> validated with the target hardware and its safety procedures before
> flight. A successful simulator run does not prove hardware readiness.

## Features

-   **Real-time hand tracking** using a camera feed and MediaPipe hand
    landmarks.
-   **Gesture recognition** using a rule-based recognizer and a
    gesture-stabilization stage to reduce single-frame noise.
-   **Calibration flow** before gesture commands are accepted.
-   **Drone adapter architecture** for connecting supported simulator or
    drone implementations through a shared interface.
-   **Simulation and test support**, including Project AirSim, legacy
    AirSim and a dummy adapter, as described by the project.
-   **Multiple input methods**, including gesture, keyboard, gamepad and
    on-screen dashboard controls.
-   **Live dashboard and telemetry** with REST and WebSocket
    communication.
-   **User accounts** with registration and login functionality.
-   **Interactive learning experiences**, including gesture-controlled
    minigames and drone-licensing practice environments.

## How It Works

``` mermaid
flowchart LR
    A[Camera input] --> B[Hand landmark detection]
    B --> C[Gesture recognition]
    C --> D[Gesture stabilizer]
    D --> E[Calibration and safety gate]
    E --> F[Command translation]
    F --> G[Drone adapter]
    G --> H[Simulator or supported drone]
    G --> I[Telemetry]
    I --> J[Dashboard]
```

1.  The camera provides frames to the computer-vision pipeline.
2.  MediaPipe detects hand landmarks.
3.  The recognizer classifies the observed hand pose.
4.  The stabilizer filters noisy frame-by-frame classifications.
5.  Calibration gates gesture commands before they are sent onward.
6.  The backend translates accepted input into commands for the selected
    drone adapter.
7.  Telemetry is sent to the dashboard for live status updates.

The recognizer also has an `UNKNOWN` state for frames that do not match
a supported gesture with sufficient confidence.

## Architecture

The repository is organised as a monorepo. Its main areas include:

  -----------------------------------------------------------------------
  Area                                Responsibility
  ----------------------------------- -----------------------------------
  `apps/frontend/`                    React application and desktop
                                      frontend

  `apps/backend/`                     FastAPI application and API routes

  `services/cv_pipeline/`             Camera processing, hand detection
                                      and gesture recognition

  `services/drone_control/`           Drone adapter implementations and
                                      command handling

  `services/input/`                   Gesture, keyboard, gamepad and
                                      other input adapters

  `services/telemetry/`               Telemetry handling and storage

  `services/auth/`                    Authentication services

  `services/database_manager/`        Database models and data access

  `packages/`                         Shared contracts, domain models and
                                      utilities

  `landing_page/`                     Public project landing-page source

  `docs/`                             Project documentation, diagrams and
                                      reports

  `tests/`                            Integration and non-functional
                                      tests

  `vendors/`                          Vendored simulator dependencies and
                                      submodules
  -----------------------------------------------------------------------

For detailed design information, consult [`docs/`](docs/) and the
diagrams in [`docs/diagrams/`](docs/diagrams/).

## Technology Stack

  Layer               Technologies
  ------------------- --------------------------------------------
  Computer vision     Python, OpenCV, MediaPipe, NumPy
  Backend             FastAPI, Python, SQLAlchemy, Pydantic
  Frontend            React, Vite, Tailwind CSS, TypeScript
  Communication       REST APIs, WebSockets
  Data                PostgreSQL, SQLite
  Drone integration   Project AirSim, AirSim, adapter interfaces
  Testing             Pytest, Playwright
  Tooling             uv, Yarn, Task, GitHub Actions
  Desktop packaging   Electron, PyInstaller

Versions and optional dependencies may vary by platform. Refer to
project configuration files before installing or upgrading dependencies.

## Getting Started

### Prerequisites

The project documentation specifies these core tools:

-   **Python 3.11**
-   **uv** --- Python package and workspace manager
-   **Node.js 22**
-   **Yarn 1.22**
-   **Task** --- cross-platform task runner
-   Git

Some simulator workflows require additional platform-specific
dependencies. Review the relevant documentation before setting up a
simulator.


### 1. Configure environment variables

Create your local environment file from the example:

``` bash
cp .env.example .env
```

Review `.env` and configure the backend port, database connection and
any simulator paths required for your environment. **Do not commit
`.env` or secrets.**

### 2. Install dependencies

``` bash
task install
```

This uses the repository's Taskfile to install the Python workspace and
frontend dependencies. If installation fails, check prerequisite
versions and the setup instructions in `docs/`.

### 3. Run the application

``` bash
task dev
```

The Taskfile provides the project's development commands. To run the
frontend or backend separately, consult the root `Taskfile.yml` and the
relevant application instructions.

### 4. Open the application

Use the local frontend and backend addresses printed by the development
processes. The FastAPI application exposes interactive API documentation
at `/docs` when the backend is running.

## Testing and Code Quality

The repository includes backend, frontend, integration and end-to-end
tests. Common Taskfile commands documented by the project include:

``` bash
task test
task unit-test
task backend-unit-test
task frontend-unit-test
task integration-test
task e2e-test
task lint
```

Run the relevant checks after making changes. Some end-to-end or
simulator tests may require additional services or simulator
dependencies.

## Documentation

Project documentation and supporting materials are maintained in
[`docs/`](docs/). Start with:

-   [`docs/MANUAL.md`](docs/MANUAL.md) --- user guidance and application
    usage.
-   [`docs/diagrams/`](docs/diagrams/) --- architecture and design
    diagrams.
-   [`docs/reports/`](docs/reports/) --- project reports and supporting
    documents.
-   [`mkdocs.yml`](mkdocs.yml) --- documentation-site configuration, if
    you want to build the documentation locally.

The documentation website and hosted links may depend on a separate
GitHub Pages deployment. Until a deployment is configured and verified
for this personal repository, use the repository files as the source of
truth.

## Repository

This project is maintained in the personal repository:

**[yash1th-gowda/Gesture-Drone-Control](https://github.com/yash1th-gowda/Gesture-Drone-Control)**

Issues and bug reports can be submitted through the repository's
[Issues](https://github.com/yash1th-gowda/Gesture-Drone-Control/issues)
page.

## Acknowledgements

This project builds upon an earlier version developed as part of the
COS 301 Software Engineering project at the University of Pretoria,
in collaboration with EPI-USE Labs.

We acknowledge the original contributors for their work, foundational
implementation, and contributions to the project. This repository
continues that work with subsequent maintenance, modifications, and
documentation updates.

## Contributing

Contributions are welcome. Before opening a pull request:

1.  Create a branch for your change.
2.  Keep changes focused and document behaviour that affects setup or
    usage.
3.  Run the relevant tests and lint checks.
4.  Do not commit secrets, local databases, virtual environments or
    generated build output.
5.  Describe the change and include screenshots or logs when they help
    explain it.


------------------------------------------------------------------------

<div align="center">

**Gesture-Based Drone Control**

*Fly by Hand.*

</div>
