# ScheduledMaintenanceComponent.js — Lightning Web Component (LWC)

This file contains the logic for the `ScheduledMaintenanceComponent`, which manages and displays scheduled maintenance alerts in Salesforce. It interacts with Apex methods, handles modal display, manages alert dismissal, and supports navigation and localization.

---

## Properties

- `scheduledMaintenances`: Array of all maintenance records to display.
- `inProgressMaintenances`: Array of maintenance records currently in progress.
- `upcomingMaintenances`: Array of upcoming maintenance records.
- `appId`: App ID for navigation.
- `isModalOpen`: Controls modal visibility.
- `isDismissible`: Determines if the modal can be dismissed.
- `isSystemMaintenance`: True if there is an active system-wide maintenance.
- `isInMaintenance`: True if any record is currently in a maintenance window.
- `isFullLock`: True if the application is fully locked due to maintenance.
- `@api title`: Public property for the modal title (default: 'Scheduled Maintenance Alert').
- `@api currentAppContext`: Public property for application context.
- `activeSectionName`: Tracks the active section in the accordion.
- `userTimeZone`: User's timezone for date formatting.
- `userLocale`: User's locale for date formatting.
- `intervalId`: Stores the interval timer ID for periodic refresh.
- `isAdmin`: True if the current user is a system administrator.
- `profileName`: Stores the user's profile name.

---

## Lifecycle Methods

- **connectedCallback**:  
  - Fetches the App ID for navigation.
  - Fetches the user's profile name to determine admin status.
  - Fetches the user's locale and timezone.
  - Initiates the first fetch of scheduled maintenances and sets up periodic refresh intervals.

- **disconnectedCallback**:  
  - Clears any active interval timers when the component is destroyed.

---

## Core Methods

- **fetchScheduledMaintenances**:  
  Calls the Apex method to retrieve active scheduled maintenances for the current app context, then processes and displays them.

- **processScheduledMaintenances(data, now)**:  
  - Formats and splits records into `inProgressMaintenances` and `upcomingMaintenances`.
  - Sets modal and lock status based on maintenance state.
  - Updates the modal title and visibility.

- **setupIntervals**:  
  - Sets up periodic data refresh: every 5 minutes for the first 30 minutes, then every 30 minutes.

- **updateDismissibleStatus**:  
  - Determines if the modal should be dismissible or fully locked based on current maintenance records and user status.

- **calculateDismissible(record, now)**:  
  - Returns `false` if the record is in progress and not dismissible; otherwise, returns `true` if before start or dismissible.

- **fetchAppId**:  
  - Fetches the App ID for navigation using the Apex method and a developer name (default: 'Welcome').

- **navigateToApp**:  
  - Navigates to another app using the fetched App ID.

- **dismissAllRecords**:  
  - Dismisses all visible maintenance records by updating their last dismissed date in local storage and closes the modal.

- **shouldShowAlert(record, currentDate)**:  
  - Determines if an alert should be shown based on timing, dismissibility, and local storage dismissal history.

- **frequencyAllowsAlert(frequency, lastDismissed, currentDate)**:  
  - Controls alert repetition based on frequency (`Every Visit`, `Daily`, `Weekly`).

- **formatDateTimeLocal(dateTime, locale, timeZone)**:  
  - Formats date/time strings for display in the user's local timezone and locale.

- **parseUTCDate(dateString)**:  
  - Parses a date string as UTC.

---

## Dismissal and Frequency Logic

- Dismissals are tracked per record in local storage under the key `scheduledMaintenance_dismissed`.
- Dismissal frequency is controlled by the `Alert_Frequency__c` field:
  - **Every Visit**: Always shows unless dismissed in the same session.
  - **Daily**: Shows once per day.
  - **Weekly**: Shows once per week.

---

## Localization

- Dates and times are formatted using the user's Salesforce locale and timezone if available, otherwise browser defaults.

---

## Admin and Locking Behavior

- If the user is a System Administrator, additional admin views or controls may be shown (handled in the HTML template).
- If a maintenance record is in progress, applies to 'System', and is not dismissible, the modal is fully locked and cannot be dismissed.

---

## Example Usage

This component is typically placed on Lightning record pages or Experience Cloud pages. It will automatically display alerts and block access as configured by the maintenance records.

---

## Related Files

- **Apex Controller:** `ScheduledMaintenanceService.cls`
- **HTML Template:** `scheduledMaintenanceComponent.html`
- **Meta Configuration:** `scheduledMaintenanceComponent.js-meta.xml`

---

## Code Reference

> See the full implementation in  
> `force-app/main/default/lwc/scheduledMaintenanceComponent/scheduledMaintenanceComponent.js`