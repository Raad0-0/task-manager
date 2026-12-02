# Task Manager

A simple Flutter to-do app.

The home screen lists tasks, and the app supports a light/dark theme (use the sun icon on top to change modes). The task list starts with three sample tasks hardcoded in `lib/todo.dart`.

## Structure

```
.
├── lib/
│   ├── main.dart       # App entry point; Provider + ThemeProvider, title "Task Manager"
│   ├── Home.dart       # Home screen
│   ├── todo.dart       # ToDo model and the sample task list
│   ├── todo_item.dart  # Single task row
│   └── Theme/          # Theme data and theme provider
├── test/
├── pubspec.yaml        # name: task_manager, version 1.0.0+1, Dart SDK >=3.3.0 <4.0.0
└── android/ ios/ web/ windows/ linux/ macos/
```

Dependencies (from `pubspec.yaml`): `flutter`, `cupertino_icons`, and `provider` for theme state.

## How to run it

```bash
flutter pub get
flutter run
```

Requires a Flutter SDK (Dart `>=3.3.0 <4.0.0`).

## Repository

https://github.com/Raad0-0/task-manager
