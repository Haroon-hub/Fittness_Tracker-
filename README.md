# FitTrack - Flutter Fitness Tracker App

A beautiful, feature-rich fitness tracking app built with Flutter and Hive local database.

## Features
- 📊 **Dashboard** — Daily stats (steps, calories, active time, distance) with progress bars
- 📅 **Weekly Chart** — Bar chart showing 7-day calorie history (fl_chart)
- ➕ **Log Activities** — Running, Walking, Cycling, Gym, Yoga, Swimming, Other
- ✏️ **Edit/Delete** — Full CRUD on activity records
- 🎯 **Daily Goals** — Set & track personalized targets with a pie chart summary
- 📜 **History** — Filterable activity log grouped by date
- 🔢 **Auto Calorie Calc** — Estimates calories from activity type & duration
- 💾 **Hive Database** — All data stored locally, no internet required

## Getting Started

### Prerequisites
- Flutter SDK ≥ 3.0.0
- Dart SDK ≥ 3.0.0

### Setup
```bash
# 1. Install dependencies
flutter pub get

# 2. Run the app
flutter run
```

> **Note:** The Hive adapter files (`*.g.dart`) are already pre-generated in this project.
> If you need to regenerate them:
> ```bash
> dart run build_runner build --delete-conflicting-outputs
> ```

## Project Structure
```
lib/
├── main.dart                    # App entry point
├── models/
│   ├── activity_model.dart      # Hive activity model
│   ├── activity_model.g.dart    # Generated adapter
│   ├── daily_goal_model.dart    # Hive goal model
│   └── daily_goal_model.g.dart  # Generated adapter
├── services/
│   └── hive_service.dart        # Database CRUD operations
├── screens/
│   ├── dashboard_screen.dart    # Home + bottom nav
│   ├── add_activity_screen.dart # Log/edit activity form
│   ├── history_screen.dart      # Activity history
│   └── goals_screen.dart        # Goals tracker
├── widgets/
│   ├── stat_card.dart           # Metric card widget
│   └── activity_tile.dart       # Activity list item
└── utils/
    ├── app_theme.dart            # Colors, theme, icons
    └── helpers.dart              # Date/duration formatters
```

## Dependencies
| Package | Purpose |
|---------|---------|
| hive + hive_flutter | Local NoSQL database |
| fl_chart | Bar & pie charts |
| percent_indicator | Circular progress |
| uuid | Unique activity IDs |
| intl | Date formatting |
