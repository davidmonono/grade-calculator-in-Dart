# GradeCalc — Student Grade Calculator

A Flutter app for tracking student grades with Excel import support.

---

## Quick Start (VS Code)

### 1. Prerequisites
- Flutter SDK ≥ 3.0.0 — https://flutter.dev/docs/get-started/install
- VS Code with the **Flutter** extension installed
- Run `flutter doctor` to confirm your setup is healthy

### 2. Run the app

```bash
cd student_grade_calculator
flutter pub get
flutter run
```

Or in VS Code: open the folder, press **F5** (or Run > Start Debugging).

---

## Features

| Feature | Details |
|---|---|
| Excel Import | Supports two formats — auto-detected |
| Manual Entry | Add students with any number of subjects |
| Weighted GPA | Assign different weights per subject |
| Grade Calc | Auto A–F letter grade + 4.0 GPA scale |
| Dashboard | Class avg, top score, custom bar chart |
| Search | Filter students by name |
| Edit / Delete | Tap any student to edit scores inline |
| Sample Data | One-tap demo with 4 pre-loaded students |

---

## Excel File Formats

### Format A — Simple (one student per row)

| Name         | Mathematics | Physics | Chemistry |
|--------------|-------------|---------|-----------|
| Alice Mballa | 88          | 75      | 92        |
| Jean Nguema  | 62          | 70      | 58        |

- First row = headers. First column must be `Name` (or `Student`).
- Each other column = a subject name.
- Scores are out of 100. Weight defaults to 1.

### Format B — Detailed (one subject per row)

| Name         | Subject     | Score | MaxScore | Weight |
|--------------|-------------|-------|----------|--------|
| Alice Mballa | Mathematics | 88    | 100      | 3      |
| Alice Mballa | Physics     | 75    | 100      | 2      |
| Jean Nguema  | Mathematics | 62    | 100      | 3      |

- Required columns: `Name`, `Subject`, `Score`
- Optional: `MaxScore` (default 100), `Weight` (default 1)
- Detected automatically when a `Subject` column is present

---

## Grade Scale

| %      | Grade | GPA |
|--------|-------|-----|
| 90–100 | A     | 4.0 |
| 80–89  | B     | 3.0 |
| 70–79  | C     | 2.0 |
| 60–69  | D     | 1.0 |
| < 60   | F     | 0.0 |

---

## Project Structure

```
lib/
├── main.dart
├── app_theme.dart              ← Colors, ThemeData
├── models/
│   └── models.dart             ← Student, Subject
├── providers/
│   └── grade_provider.dart     ← State + Excel parsing
├── screens/
│   ├── home_screen.dart
│   ├── student_detail_screen.dart
│   └── add_student_screen.dart
└── widgets/
    ├── grade_badge.dart
    ├── grade_chart.dart        ← Custom Canvas chart (no fl_chart)
    ├── progress_bar.dart
    └── stat_card.dart
```

## Dependencies (pubspec.yaml)

| Package     | Version | Purpose                    |
|-------------|---------|----------------------------|
| excel       | ^4.0.6  | Parse .xlsx / .xls files   |
| file_picker | ^8.1.2  | Native OS file picker      |
| provider    | ^6.1.2  | State management           |