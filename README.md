# Flutter Admin App: Clean Architecture with BLoC

A company administration app built in Flutter using Clean Architecture and BLoC.

## Highlights

- **Clean Architecture** with separate data, domain and presentation layers
- **Repository pattern and use cases** to keep business logic independent of the UI and the API
- **BLoC** (flutter_bloc) for state management and **go_router** for navigation
- Authentication, profile management and tabbed management screens
- Excel-based data import and file and image uploads against REST APIs

## Project structure

```
lib/
  core/           shared utilities
  data/           data sources, models, repository implementations
  domain/         entities, repository contracts, use cases
  presentation/   blocs, pages, widgets
```

## Tech stack

Flutter, Dart, flutter_bloc, go_router, Provider, http, shared_preferences, excel, file_picker, image_picker

## Running locally

```bash
flutter pub get
flutter run
```

## Author

**Praneeth Vadada**: [LinkedIn](https://www.linkedin.com/in/praneethvadada/) | [GitHub](https://github.com/praneethvadada)
