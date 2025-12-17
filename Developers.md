# Developer Guide

Welcome to the technical documentation for EPFL Life. This guide provides a high-level overview of how the application is built

## Architecture & Data Flow
The application uses a reactive MVVM (Model-View-ViewModel) architecture to ensure a clear separation between the user interface and the underlying business logic.

Data flows from our repositories into ViewModels.
These ViewModels expose the data as observable states.
The UI, built entirely with Jetpack Compose,
observes these states and reacts automatically to changes.

To manage dependencies, we employ a dependency injection strategy.
A central `Db` container is instantiated at the application root
and holds references to all data sources.
This container is passed down the component tree,
ensuring that every screen and ViewModel has access to the single source of truth for user, event, and association data.

Navigation is handled centrally, determining which screen is displayed based on the current route.
The system uses type-safe route definitions to prevent errors when moving between complex flows like the multi-step event creation wizard.

## Codebase Organization
The project structure reflects the architectural separation,
with the codebase divided primarily into the `model` and `ui` packages.

The Model Layer (`model/`) contains the heart of the application:
the data structures, repositories, and authorization rules.
This is where business logic resides, independent of how it is displayed.
Sub-packages like `authentication`, `user`, and `event` organize this logic by feature domain.

The UI Layer (`ui/`) is organized by screen functionality.
Each major feature, such as the Home feed, Settings, or Association administration,
has its own package containing the necessary Compose screens and their corresponding ViewModels.
Shared visual elements, like the custom map components or event cards,
are grouped into a `composables` package to promote reuse across the app.
