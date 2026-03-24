## Overview

The HTML template for the `ScheduledMaintenanceComponent` defines the visual structure and dynamic rendering of scheduled maintenance alerts in Salesforce using Lightning Web Components (LWC). It displays modals, accordions, and badges based on the component's state managed in the JavaScript file.

## Structure

### Modal Dialog

- **Modal Container**: Encloses all modal content.
  - **Header**: Shows the modal title and, if allowed, a close button.
  - **Content**: Displays maintenance details using an accordion when `isInMaintenance` is true, or as separate blocks otherwise.
  - **Footer**: Contains navigation and dismiss buttons, conditionally rendered.

### Key Properties

- `isModalOpen`: Controls modal visibility.
- `isDismissible`: Determines if the modal can be closed by the user.
- `isFullLock`: Indicates if the app is fully locked for maintenance.
- `title`: Modal title.
- `isInMaintenance`: True if any record is currently in a maintenance window.
- `activeSectionName`: Tracks the open section in the accordion.
- `scheduledMaintenances`: Array of maintenance records to display.
- `inProgressMaintenances`: Array of maintenance records currently in progress.
- `upcomingMaintenances`: Array of upcoming maintenance records.

## Elements

- **Section**: The modal dialog, with ARIA roles for accessibility.
  - **Header**:
    - **Close Button**: Shown if `isDismissible` and not `isFullLock`. Uses `lightning-icon`.
    - **Title**: Displays the value of `title`.
    - **Warning Badge**: Shown if the modal is not dismissible.
  - **Content**:
    - **Accordion**: Renders maintenance records in an accordion if `isInMaintenance` is true, with sections for "In Progress" and "Upcoming".
    - **Blocks**: Renders each maintenance record in a separate block if not in maintenance.
    - **Badges**: Shows badges for applicable apps and lock status.
  - **Footer**:
    - **Navigate Button**: Shown if navigation is allowed (not fully locked and not dismissible).
    - **Dismiss Button**: Shown if the modal is dismissible and not fully locked.

## Conditional Rendering

- **Modal Visibility**: Controlled by `isModalOpen`.
- **Close and Dismiss Buttons**: Rendered based on `isDismissible` and `isFullLock`.
- **Accordion vs. Blocks**: Determined by `isInMaintenance`.
- **Badges**: Rendered for each record based on its `Dismissible__c` property and `Applicable_Apps__c` values.

## Accessibility

- Uses ARIA roles and attributes for modal dialogs and accordions to ensure accessibility for all users.

## Usage

The template works with the component's JavaScript to dynamically display and update maintenance alerts. It ensures the UI reflects the current maintenance state and responds to user actions in real time, providing a seamless and accessible user experience.