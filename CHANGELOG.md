## 3.0.0 - 2026-12-08
* **BREAKING:** Migrated from `package:flutter/material.dart` to the standalone `material_ui` package. Apps using the package must also migrate to `material_ui`. Thanks to Nico Mexis.
* **BREAKING:** Minimum Flutter version is now 3.47.0 (Dart 3.13).

## 2.0.0 - 2026-06-29
* **BREAKING:** Removed deprecated `ProgressType` values `normal` and `valuable`. Use `indeterminate` and `determinate` instead.
* **BREAKING:** Replaced individual text styling parameters (font size, weight, color) with `valueStyle` and `msgStyle` `TextStyle` properties for cleaner and more flexible customization. Thanks to Nico Mexis.
* **BREAKING:** Color parameters are now nullable and fall back to theme defaults instead of hardcoded values. Thanks to Nico Mexis.
* Updated dependencies and modernized the project structure. Thanks to Nico Mexis.

## 1.2.0 - 2024-12-10
* Added `completedMsgFuture` support for asynchronous completion messages.
* Added `dispose()` method to properly release resources.
* Deprecated old `ProgressType` values: `normal` and `valuable`.

## 1.1.4 - 2024-03-09
* Added `useRootNavigator` parameter to the `ProgressDialog` constructor.
* Replaced deprecated `WillPopScope` with `PopScope`.
* `surfaceTintColor` is now customizable.

## 1.1.3 - 2023-02-08
* Fixed issues #22 and #28.
* Updated README.
* Removed required fields in the `update` method.

## 1.1.2 - 2023-01-22
* Added auto hide.
* Updated README.

## 1.1.1 - 2023-01-21
* Updated README.

## 1.1.0 - 2023-01-21
* Bug fixes.
* Added cancel option.
* Added dialog status callback.

## 1.0.9 - 2022-12-09
* Updated assets path.
* The close function can now be used with a delay.
* Added `closeWithDelay` property.

## 1.0.8 - 2022-05-20
* Bug fixes.

## 1.0.7 - 2022-05-01
* Bug fixes.

## 1.0.6 - 2022-03-28
* Updated README.
* Added completed type.

## 1.0.3 - 2021-08-15
* Bug fixes.

## 1.0.2 - 2021-05-04
* The back button no longer closes the dialog.
* Added border radius.

## 1.0.1 - 2021-04-01
* Updated example.
* Updated README.

## 1.0.0 - 2021-03-31
* Migrated to null safety.
* Bug fixes.

## 0.0.5 - 2021-02-14
* Added new properties.

## 0.0.4 - 2021-01-29
* Added progress type.
* Updated documentation and example code.

## 0.0.3 - 2021-01-21
* Added `msg` to the `update` method.

## 0.0.2 - 2021-01-16
* Updated README and description.

## 0.0.1 - 2021-01-16
* Initial release of the `sn_progress_dialog` package.