## Overview

The `ScheduledMaintenanceService` Apex class manages and retrieves scheduled maintenance records for Salesforce applications. It exposes methods for Lightning Web Components (LWC) and Aura to fetch active maintenances for a given app context and to look up an app's durable ID by its developer name.

---

## Methods

### getActiveScheduledMaintenances

Retrieves active scheduled maintenances for a specified application context.

**Signature:**
- `@AuraEnabled(cacheable=false)`
- `public static List<Object> getActiveScheduledMaintenances(String appContext)`

**Parameters:**
- `appContext` (`String`): The application context (e.g., app name or 'System'). If not provided, defaults to 'System'.

**Returns:**
- A list of maps representing active `Scheduled_Maintenance__c` records, with date fields formatted as UTC ISO strings for LWC compatibility.

**Details:**
- Captures the current date and time.
- Builds a filter list including 'System' and the provided app context.
- Escapes filter values to prevent SOQL injection.
- Constructs a dynamic SOQL query to fetch scheduled maintenance records:
  - Status must be 'Scheduled'.
  - Start and end times must include the current time.
  - `Applicable_Apps__c` must include one of the filter values.
- Orders results by start date.
- Converts date fields to UTC ISO strings for client-side formatting.
- Handles exceptions gracefully and returns an empty list if an error occurs.

**Example Usage:**
```apex
List<Object> maintenances = ScheduledMaintenanceService.getActiveScheduledMaintenances('CRM');

---

### getAppIdByDeveloperName

Retrieves the durable ID of an app based on its developer name.

**Signature:**
- `@AuraEnabled(cacheable=true)`
- `public static String getAppIdByDeveloperName(String developerName)`

**Parameters:**
- `developerName` (`String`): The developer name of the Salesforce app.

**Returns:**
- The durable ID (`String`) of the app if found, otherwise `null`.

**Details:**
- Queries the `AppDefinition` object for a matching developer name.
- Returns the durable ID of the first matching app.
- Returns `null` if no match is found.

**Example Usage:**
`String appId = ScheduledMaintenanceService.getAppIdByDeveloperName('MyCustomApp');`

**Additional Notes**
* The service is designed for use with Lightning Web Components and supports dynamic, context-aware maintenance alerting.
* Date fields are formatted for easy consumption and display in LWC, supporting locale-aware rendering on the client side.
* The SOQL query is dynamically constructed and protected against injection by escaping filter values.