# Timbr

Timbr is a billing app for a timber sawmill. The operator enters each log's length and girth, and Timbr works out its volume in cubic feet (CFT), prices it at the rate for that wood species, and adds up the order. The finished order prints as a PDF receipt and is saved to a searchable history.

Everything stays on the device. There are no accounts and no server, and the app works the same with no connection.

Built with Flutter and SQLite. Runs on Android phones and tablets.

## Contents

- [Features](#features)
- [How the price is worked out](#how-the-price-is-worked-out)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Testing](#testing)

## Features

**New order**
- Enter the customer's name and phone number, pick the wood species, then add one row per log with its length and girth.
- Volume and price update live for every log as you type, with running totals for the whole order.
- Add a cutting charge and a discount; the final price is shown before you confirm.
- An unfinished order is saved as a draft automatically, so closing the app or getting interrupted mid-order loses nothing.
- Removing a log or clearing the order asks for confirmation first.

**Species and rates**
- Comes with Teak, Coconut and Others, each with its Malayalam name shown alongside.
- Add new species, edit names and rates per CFT, or reset all rates to the defaults from Settings. Rate changes ask for confirmation.

**Receipts**
- Confirming an order opens a receipt popup, and any order can be printed or shared as a PDF receipt.
- The receipt lists customer details, the species, every log's measurements, volume and price, then the subtotal, cutting charge, discount and final price.

**History**
- Every order is listed with search by customer name, phone or species.
- Filter by date (today, this week, this month or all time) and by species.
- Open an order to see its full breakdown, reprint the receipt, or delete it.
- Export the history as a CSV spreadsheet or a formatted PDF summary report.

**Data and backup**
- Create a backup of all orders as a JSON file and restore it later, on the same phone or a new one. Settings shows when the last backup was made.

**Appearance**
- Light, dark or system theme, and six colour themes: Timber, Forest, Emerald, Ocean, Indigo and Slate, plus a Plain monochrome option.
- Four display sizes (Compact, Recommended, Large and Extra Large) for easier reading on the shop floor.
- Phone layouts, plus side-by-side multi-pane layouts on tablets.

## How the price is worked out

Each log's volume uses the quarter-girth formula common in the timber trade:

```
volume (CFT) = length × girth² ÷ 16
log price    = volume × rate per CFT for the species
final price  = sum of log prices + cutting charge − discount
```

For example, a log 10 long with a girth of 2 gives 10 × 2² ÷ 16 = 2.5 CFT. At a teak rate of ₹4,800 per CFT, that log costs ₹12,000.

The calculation lives in [`lib/core/utils/volume_calculator.dart`](lib/core/utils/volume_calculator.dart) and is covered by unit tests.

## Tech stack

| Area | Used |
| --- | --- |
| Framework | Flutter, Dart, Material 3 |
| Storage | SQLite (`sqflite`), `shared_preferences` for settings and drafts |
| Navigation | `go_router` |
| Receipts and reports | `pdf`, `printing` |
| Formatting | `intl` (Indian rupee formatting) |

## Project structure

```
lib/
  main.dart                 App start-up, theme and router setup
  core/
    constants/              App version and default wood species and rates
    controllers/            Wood species and rate management
    router/                 go_router routes
    theme/                  Colour themes, light/dark mode, display size
    utils/                  Volume calculator, PDF receipts, CSV/PDF export, responsive layout
  database/db_helper.dart   SQLite schema: Orders and LogDimensions tables
  models/                   Order and log measurement models
  repositories/             Orders, drafts, wood species and backup/restore
  screens/
    home/                   New order screen and its controller
    history/                Order history with search and filters
    details/                Single order view, reprint and delete
    settings/               Species and rates, backup, export, appearance
  widgets/                  Shared cards, badges, stat tiles and adaptive scaffold
test/widget_test.dart       Unit tests
```

## Getting started

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3.12 or later) and an Android device or emulator.

```bash
git clone https://github.com/AzimAbdulla10/wooden-mill-app.git
cd wooden-mill-app
flutter pub get
flutter run
```

To build an APK to install on a phone:

```bash
flutter build apk --release
```

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`.

## Testing

```bash
flutter test
```

The tests cover the volume and price formulas (including zero and negative inputs), the new order controller (adding and removing log rows, live recalculation, form validation, and saving an order then clearing its draft), and the theme and display settings.

## Version

Current version: 1.0.6 (build 7).
