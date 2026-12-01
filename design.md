# ShiftMate: design

## Overview
ShiftMate is a native Android app for people paid by the hour. Users clock in and out, review past shifts, and see hours worked with estimated take-home pay after UK income tax and National Insurance, using England, Wales, Northern Ireland or Scottish bands. Workers on variable hours can check what they will earn, which supports UN SDG 8 (decent work). It differs from the lab apps by combining a database, a downloaded tax-rates file and background reminders.

## Screens and navigation
A bottom bar links four tabs, and Shift detail opens from History.

- **Clock:** live timer, Clock in/out button and a "This week" card.
- **History:** a LazyColumn of shifts; tapping one opens its detail.
- **Shift detail:** times, hours worked and delete.
- **Summary:** week or month hours, gross pay, tax, NI, take-home, and the tax-rate source, with a refresh button.
- **Profile:** name, hourly rate and tax region.

Screens use white cards on a pale background, a teal accent, large key numbers and a red Clock out button. Summary scrolls vertically so it fits in landscape. Money is labelled an estimate.

![Clock portrait](screenshots/clock-out-portrait.png)
![Clock landscape](screenshots/clock-landscape.png)
![Summary](screenshots/summary-portrait.png)

## Architecture
The app uses MVVM with unidirectional data flow. Each screen has a stateful wrapper that collects a ViewModel's `StateFlow<UiState>` and passes it to a stateless composable with callbacks (state hoisting). State lives in ViewModels, so it survives rotation. Room is the source of truth: an open shift means "clocked in", so the timer is restored even after the process is killed. Shift detail reads its id from `SavedStateHandle`.

`PayCalculator` is pure Kotlin and unit tested. It annualises pay (weekly x 52, monthly x 12), applies bands from a `TaxRates` object and scales back. It ignores student loans, tax codes and the allowance taper, so results are estimates.

## Requirements
- **Must:** Clock screen with responsive buttons and state kept on rotation.
- **Should:** LazyColumn list, ViewModel with UiState and StateFlow, five screens with Navigation Compose, downloaded tax rates used in calculations, and error handling.
- **Could:** Room, a WorkManager reminder job, and a notification with runtime permission.

## Error handling
Tax rates load from the internet, then a saved copy, then built-in defaults, and Summary shows which was used. Database failures show a message, and Profile input is validated.