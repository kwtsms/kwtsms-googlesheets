# Changelog

## [Unreleased]

## [1.0.3] - 2026-12-20

### Changed
- Sidebar colours now come from --kwtsms-* theme tokens (look unchanged; Sheets on the web has no dark theme).
- Section titles use dark text on the blue bar, easier to read.

### Fixed
- The Logs sheet now shows decimal credits per recipient (for example 1.5) instead of rounding to a whole number.
- When a send gets no usable answer from kwtSMS (timeout, network or server error), the row now shows "Not confirmed" and asks you to check the Sending Queue before you send again. Before, it showed "Failed" and "try again", and sending again could deliver the SMS twice.
- Own copy of the script (not the Marketplace add-on): copy the updated Api.gs, i18n.gs and Send.gs into the Apps Script project.

## [1.0.2] - 2026-11-19

### Fixed
- Arabic: the test mode label uses the same term as the kwtSMS account.

## [1.0.1] - 2026-11-18

### Changed
- Requests to kwtSMS name the add-on and its version.
- Examples use the 965XXXXXXXX placeholder.

## [1.0.0] - 2026-04-04

### Added
- Bulk SMS from Google Sheets with column placeholders.
- English and Arabic UI with RTL.
- Delivery status tracking and a logs tab.
- Test mode.
- Integration name and version sent with requests.
