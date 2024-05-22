# Scheduled Maintenance Component

## Overview

The `ScheduledMaintenanceComponent` is a Salesforce Lightning Web Component (LWC) designed to manage and display scheduled maintenance alerts within a Salesforce ORG. It leverages the `Scheduled_Maintenance__c` object to retrieve and display relevant maintenance records based on their field values directly to the use on page view.

Key features include dynamic updates of maintenance information at specified intervals, ensuring users remain informed without needing to refresh the page. Authorized admins can block apps or the system usage as long as the component is placed on the appropriate Lightning pages and experience sites. The app context can be defined on the component located on the Lightning page. The targeted system maintenance can be adjusted in the maintenance record based on the values of the multi-select picklist called `Applicable Apps`.

The component enhances user experience by providing timely alerts and essential information about maintenance activities, ensuring users are informed about potential disruptions. This can be done before the actual maintenance time if you want using the `Alert Buffer` field.

![Modal Popup Example](https://github.com/edunzer/ScheduledMaintenanceComponent/blob/main/img/Screenshot%202024-05-21%20155756.png)
