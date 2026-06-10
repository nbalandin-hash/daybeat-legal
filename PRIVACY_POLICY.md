# Daybeat Privacy Policy

**Effective date:** June 10, 2026  
**App:** Daybeat (Bundle ID: `app.cadence.tasks`)  
**Contact:** [GitHub Issues](https://github.com/nbalandin-hash/daybeat-legal/issues)

## Overview

Daybeat is a task manager for iPhone, iPad, and Mac. We designed it to keep your data on your devices and in your private iCloud account. We do not sell your personal information.

## Information we process

### Data you create

When you use Daybeat, you may store:

- Tasks, projects, areas, tags, notes, checklists, reminders, and attachments
- App settings (for example App Lock preferences)

This content is stored locally on your device. If you are signed in to iCloud and iCloud sync is available, the same data is stored in your **private CloudKit database** tied to your Apple ID (`iCloud.app.cadence.tasks`). We do not operate our own servers for your task data.

### Optional device permissions

Daybeat may request access to:

| Permission | Why | Stored by us? |
|------------|-----|----------------|
| **Notifications** | Task reminders | No — scheduled on your device |
| **Calendar** (optional) | Show calendar events in Today | No — read on device when you grant access |
| **Face ID / Touch ID** (optional) | Unlock App Lock | No — handled by iOS/macOS Secure Enclave |
| **Photos** (optional) | Attach images to tasks | Files saved locally / in your iCloud container |
| **Location** (optional) | Geofence reminders when you arrive or leave a place you set per task | Coordinates stored with the reminder on device; may sync via your iCloud container. We do not receive your location on our servers. |

Location is used only if you add a location reminder to a task and grant permission. You can use Daybeat without location access.

### Data we do not collect

- No advertising identifiers
- No analytics SDKs
- No account system separate from your Apple ID (for sync)
- No sale of personal data

## iCloud sync

Sync uses Apple CloudKit. Apple’s privacy policy applies to data stored in iCloud: [apple.com/legal/privacy](https://www.apple.com/legal/privacy/).

You can disable iCloud for Daybeat in **Settings → Apple ID → iCloud** on your device. Daybeat will continue to work with local data on that device.

## App Lock

If you enable App Lock, your PIN is stored on device as a cryptographic hash. Biometric unlock uses system APIs only; we never receive your fingerprint or face data.

## Data export

You can export your data to JSON or CSV from **Settings → Data** inside the app.

## Data retention & deletion

- **On device:** Delete the app to remove local data.
- **In iCloud:** Removing the app from all devices and disabling iCloud for Daybeat stops further sync. You may delete CloudKit data from your iCloud account per Apple’s documentation.
- **Demo sample tasks** on first launch can be deleted like any other task.

## Children

Daybeat is not directed at children under 13. We do not knowingly collect information from children.

## Changes

We may update this policy for new features (for example location-based reminders). We will update the effective date above. Continued use after changes means you accept the updated policy.

## Contact

Questions about privacy: [github.com/nbalandin-hash/daybeat-legal/issues](https://github.com/nbalandin-hash/daybeat-legal/issues)

---

**Published at:** https://nbalandin-hash.github.io/daybeat-legal/
