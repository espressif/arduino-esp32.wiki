
# Release Schedule

## Disclaimers

* All dates are subject to change.
* ESP-IDF information here is a convenience and not the formal source. [Check ESP-IDF Project](https://github.com/espressif/esp-idf/tree/master).

## Release milestone dates

| Milestone                                | 3.3.8      | 4.0        | 4.1        | 4.2        | 4.3        |
|------------------------------------------|------------|------------|------------|------------|------------|
| Planning                                 | 18/03/2026 | 07/10/2026 | 03/03/2027 |            |            |
| 1st Release Candidate (RC1)              | -          | -          | 10/03/2027 |            |            |
| 2nd Release Candidate (RC2)              | -          | -          | 24/03/2027 |            |            |
| Release                                  | 08/04/2025 | 18/11/2026 | 31/03/2027 | Jul/27     | Nov/26     |
| ESP-IDF Base                             | 5.5.4      | 6.1.1      | 6.2        |            |            |

Format: dd/mm/yyyy

# Release Process Information

## ESP-IDF Dependency

Arduino is built on top of ESP-IDF. This is important to realize that ESP-IDF release schedule changes affect and impact Arduino for ESP32 Releases (both the core and the component). It is important to always evaluate [ESP-IDF Plans](https://github.com/espressif/esp-idf/blob/master/ROADMAP.md).

## Release Stages

* Planning: preparations, evaluation if the dates can be kept. Project is branched from master. Usually 1 week.
* RC1: First release candidate, will only accept critical bugfixes. Feature Freeze. Usually 2 weeks.
* RC2: Second release candidates, will only accept blocking bugfixes. Usually 2 weeks.
* Release: Date of Release tag.

## Release Scheme

* Releases follow the format: Major-Minor-Fixes (x.y.z)
  * Major: ESP-IDF major update or breaking changes (along minor changes, new features and fixes).
  * Minor: ESP-IDF minor update, addition of new features (along all fixes).
  * Fixes: bugfixes only.
* The launch of a new Major/Minor will replace the previous release.
* Arduino for ESP32 Releases do not outlive the ESP-IDF they were built upon.
* Back-ports of Arduino Releases are evaluated on case by case.
* No back-ports over outdated/unsupported ESP-IDF releases.
 
## General Information

* Arduino for ESP32 and Arduino Component for ESP-IDF follow the same release schedule.

# Previous Releases

| Release | Date       | ESP-IDF |
|---------|------------|---------|
| 3.2.0   | 26/03/2025 | 5.4     |
| 3.3.0   | 06/08/2025 | 5.5     |
| 4.0.0   | 18/11/2026 | 6.1.1   |


