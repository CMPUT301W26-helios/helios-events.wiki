# Project Part 2:
These are our deliverables for Project Part 2

---
# Object Oriented Analysis
## Overview

This section explains the design decisions behind the CRC cards used for the Helios Events app.

**Helios Events App Summary:**

Helios Events is an Event Lottery System application that allows users to browse events, join waiting lists, and receive organizer notifications. Organizers can create events, run lottery draws, manage entrants, and publish and update event information (including event posters and QR codes). Admins can moderate app content and review notification logs.

**Main goals of this design:**

* Keep the overall system simple enough for a small team (5 people) to build and maintain
* Separate responsibilities so features can be developed and tested independently without breaking other parts of the app
* Support future extension (new features, integrations, or storage changes)
* Map requested user story features clearly to classes and services
* Keep UI code focused on display and user interaction, not feature logic

**Overview at a high level:**

* Domain/Core classes represent key app concepts (Event, WaitingList, UserProfile, etc...)
* Service classes handle workflows and feature logic (LotteryService, EntrantEventService, OrganizerEventService, etc...)
* Integration classes isolate external systems/APIs that are required for core app functionality, but users typically have no **DIRECT** interaction with them (FirebaseRepository, QRCodeService, GeoVerificationService, ImageService)
    * NOTE: This is mostly true, but users do indirectly interact with QR codes and geolocation through the app. The integration classes should provide behaviours to support these features while keeping UI code separate
* UI classes (screens and navigation helpers) handle presentation, user input, and screen flow, and call services/integration classes rather than implementing feature logic directly

---

### Minimal UI layer structure:
The current UI layer plan is designed to be minimal currently, but could be expanded to separate more specialized classes later in development if necessary. Considering the size of our current team (5 people), keeping the number of UI classes low is a good design decision.

Here is the current plan for the UI layer:
* EntrantEventScreen for entrant event browsing, details, waitlist actions, and invitation responses
    * EventListScreen Fragment
    * EventDetailsScreen Fragment
    * EventSampleDetails Fragment *(Full design not determined yet)*
* QRScannerScreen for QR scanning and routing into event details
* ProfileScreen for profile management and event history access
* NotificationScreen for entrant notifications
* OrganizerEventScreen for organizer event creation, setup, draw actions, entrant lists, notifications, and export
    * OrganizerEventEditor Fragment
    * OrganizerWaitingList Fragment(s)
    * OrganizerNotificationComposer Fragment
* OrganizerMapScreen for organizer geolocation map display
* AdminScreen for admin browsing, moderation, and log review
    * AdminDashboard Fragment
    * AdminEventModeration Fragment
    * AdminImageModeration Fragment
    * AdminProfileModeration Fragment
    * AdminNotificationLog Fragment *(Final names TBD at a later date)*
* GeoPermissionHandler for location permission flow
    * Request/check device location permission from our UI
* AppNavigator for screen navigation and route data passing
    * **IMPORTANT**: All UI screens are collaborators with AppNavigator

### Design Principles

#### 1. Single Responsibility

Each class should have one clear purpose.

Examples:

* WaitingList manages entrants and entry states
* LotteryService handles lottery selection
* NotificationService sends notifications and checks notification preferences
* CSVExportService exports final rosters

This reduces coupling and avoids one large class doing everything.

#### 2. Separate App Logic from Platform and Storage Code

Core app behavior should not be mixed with Firebase queries, QR libraries, map code, or Android-specific APIs.

Examples:

* OrganizerEventService asks QRCodeService to generate a QR code
* EntrantEventService uses FirebaseRepository for data access
* GeoVerificationService handles location-related work

This makes the code easier to test and easier to change later.

#### 3. Role-Based Services

The app has three roles:

* Entrant
* Organizer
* Administrator

Instead of one User class with every action inside it, we use:

* UserProfile for shared user data
* Separate services for each role's workflows

This keeps role behaviour clear and prevents a bloated and difficult to update user class

#### 4. State-Based Event Participation

A waiting list entry changes state over time. 
Here is the current idea for a simple state model that captures those changes:

* WAITING
* INVITED
* ACCEPTED
* DECLINED
* CANCELLED
* NOT_SELECTED

This supports all of the user stories in a consistent and extensible way.

---

## User Stories Mapping

### Entrant stories

Entrant stories map mainly to:

* UserProfile
* AuthDeviceService
* EntrantEventService
* WaitingList
* NotificationService
* QRCodeService

This matches the entrant workflow:

* identify device
* manage profile
* browse events
* join waiting lists
* receive and respond to invitations

### Organizer stories

Organizer stories map mainly to:

* OrganizerEventService
* Event
* WaitingList
* LotteryService
* QRCodeService
* ImageService
* GeoVerificationService
* CSVExportService
* NotificationService


### Admin stories

Admin stories map to:

* AdminService
* AuditLogService
* ImageService
* ProfileService
* FirebaseRepository

---

## Future Improvements:

These CRC cards are an initial design and may change as the project progresses.

Potential future improvements:

* Split FirebaseRepository into separate smaller repositories
* Add additional admin helper services if moderation needs change
* Improved QR and geolocation interfaces
* etc...

The current design delivers a MVP, while still remaining flexible for future changes and improvements.

---

# Class and Service Summary

## Layering Summary

* Domain/Core: app data and state
* Services: workflows and feature behavior
* Integration/Data Access: external APIs, platform behavior, storage
* UI: screens, input handling, permissions, navigation

---

## Domain/Core Classes

### Event

Stores event data and settings (details, registration window, organizer, capacity, poster/QR references, geolocation option, lottery guidelines).

### WaitingList

Tracks entrants for an event and their states (waiting, invited, accepted, declined, cancelled, not selected), including counts and membership changes.

### UserProfile

Stores user profile data (name, email, optional phone), role, and notification preferences.

---

## Service Classes

### AuthDeviceService

Handles device-based user identification and links device identity to a user profile.

### EntrantEventService

Handles entrant workflows: browse/filter events, view event details, join/leave waiting lists, accept/decline invitations, view history/counts.

### OrganizerEventService

Handles organizer workflows: create/edit/publish events, configure registration and waitlist options, view entrant lists, manage rosters, trigger exports.

### LotteryService

Runs lottery draws and replacement draws, and updates waiting-list entry states consistently.

### ProfileService

Handles profile create/update/delete flows and profile validation.

### NotificationService

Sends entrant and organizer notifications and enforces notification preferences.

### AuditLogService

Stores and retrieves notification logs for admin review.

### AdminService

Handles admin moderation workflows (events, profiles, images, organizers, logs).

### CSVExportService

Exports final enrolled entrant lists as CSV.

---

## Integration and Data Access Classes

### FirebaseRepository

Central data access layer for reading/writing events, profiles, waiting lists, logs, and real-time updates.

### QRCodeService

Generates event QR codes and resolves scanned QR/barcode content to event references.

### GeoVerificationService

Handles geolocation checks, join-location capture, and map-ready location data.

### ImageService

Handles event poster upload/update and image metadata access for organizer/admin features.

---

## UI Classes

### EntrantEventScreen

Entrant event UI for browsing/filtering, viewing details, joining/leaving waitlists, accepting/declining invites, and showing waitlist counts.

### QRScannerScreen

Scanner UI for QR/barcode reading and routing to event details.

### ProfileScreen

Profile UI for create/update/delete, notification preference toggle, and event history access.

### NotificationScreen

Displays entrant notifications and opens related events.

### OrganizerEventScreen

Organizer UI for event setup, poster/QR management, draw actions, entrant lists, notifications, and CSV export.

### OrganizerMapScreen

Map UI for viewing entrant join locations.

### AdminScreen

Admin UI for moderation (events/profiles/images/organizers) and notification log review.

### GeoPermissionHandler

UI-side location permission handling for geolocation features.

### AppNavigator

Handles all screen navigation and passing data between screens.

---
# Object‐Oriented Analysis ‐ CRC Cards
## Here is a preview of the full CRC graph + OO planning doc: 
View it [here](https://www.figma.com/board/OQkCIJC9w5Vzq1opT3Bcut/CRC-User-Stories-Graph?node-id=0-1&t=kc606gGw2hRcrXwS-1) in Figma

### Full Quality Image (Right click and "open image in new tab")
<img width="7081" height="5045" alt="crc full" src="https://github.com/user-attachments/assets/3cc4d4d8-b34a-45ed-8cbb-739d9c797e8d" />

---
<img src="https://github.com/user-attachments/assets/7cb46908-7fe3-4976-9d19-19089e5c4fa3" alt="CRC User Stories Graph (ADMIN SERVICES)" width="1500"/>


<img src="https://github.com/user-attachments/assets/038c029a-adf2-43da-ac52-5909955e9e6c" alt="CRC User Stories Graph (INTEGRATION SERVICES)" width="1500"/>

<img src="https://github.com/user-attachments/assets/4325b58f-9bb1-45d1-bb8d-4972285ad8e7" alt="CRC User Stories Graph (CORE SERVICES)" width="1500"/>

<img src="https://github.com/user-attachments/assets/63100643-c6b6-4f48-a955-b667a032ce5b" alt="CRC User Stories Graph (CORE CLASSES)" width="1500"/>

<img src="https://github.com/user-attachments/assets/0106d12d-60cd-437d-9f39-501f91a062ac" alt="CRC User Stories Graph (UI)" width="1500"/>

---
# Priority Key
* ## P0: Critical
    * MVP blocker (must be completed for the core lottery flow to work)
* ## P1: High
    * Important feature, should be in core release if possible
* ## P2: Medium
    * Valuable feature, but it can come after the MVP is complete
* ## P3: Low
    * Nice-to-have features, final polish, admin extras and convenience
---
# Risk Key (Risk Levels)
This page defines how the team assigns risk levels to user stories in the product backlog.
Risk is tracked separately from story points:
- Story points estimate implementation effort/complexity
- Risk level estimates uncertainty, integration risk, and likelihood of blockers or complex issues

## Low Risk
#### Definition
Straightforward implementation with clear requirements and limited dependencies.
#### Typical characteristics
* Simple UI or CRUD behavior
* Little to no external integration
* Easy to test
#### Examples
* Displaying a list of events
* Updating profile information
* Showing lottery guidelines text
* Viewing invited/final entrant lists

## Medium Risk
#### Definition
Moderate uncertainty or coordination required, but still manageable
#### Typical characteristics
* Multiple screens/components involved
* State transitions (waiting -> invited -> accepted)
* Backend rules or validation required
* Moderate dependencies on features requested by other stories
* Requires testing and analysis of edge cases
#### Examples
* Joining or leaving a waiting list for an event
* Setting registration periods
* Optional waiting list limits
* Cancelling entrants who did not sign up
* Bulk notifications to different groups

## High Risk
#### Definition
Significant uncertainty, complex logic, or integration challenges. Likely to cause delays if not planned around early.
#### Typical characteristics
* Complex domain logic (lottery, replacement draws, fairness)
* Third-Party or device/platform integration
* Async events (notifications)
* Geolocation features
* Generation and use of QR codes
* Event Logging + Auditing
#### Examples
* Device-based identity (no username/password)
* QR creation + scanning flow
* Event creation, deletion
* Lottery sampling / replacement draws (edge cases)
* Notification delivery and notification audit logs
* Map view and proper geolocation integration

---
# Story points key

| Story points | Effort         | Description                                                                   |
|--------------|----------------|-------------------------------------------------------------------------------|
| 1            | Very Small     | Basically no complexity (e.g. fixing a typo, updating a var)                  |
| 2            | Small          | Simple task (e.g. adding input validation)                                    |
| 3            | Medium         | Moderate difficulty & risk. (e.g. implementing a standard form submission     |
| 5            | Large          | More complex, multiple components involved (e.g. creating a complicated page) |
| 8            | Very Large     | High complexity (e.g. integrating a 3rd-party API into the project)           |

---





