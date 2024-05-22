The goal of the **Scheduled Maintenance Component** is to notify users of upcoming system maintenance and block their access to certain parts of the system during maintenance without preventing login entirely.

In many organizations, including mine, different parts of the system operate independently, and users often move between these areas. Simply freezing all activity during deployments is not an option, especially for long, major deployments.

Basic communication is also a challenge. This component not only restricts access to parts or all of Salesforce but also informs users about ongoing activities and what to expect. While other communication platforms like Email and Slack are used, nothing beats a popup message directly on the system.

The **Scheduled Maintenance Component** serves three main functions:
1. Notifying users of an upcoming release or system state change.
2. Informing users that a release or system state change is in progress.
3. Restricting access to the system during a release or system state change.

The component's functionality is driven by records in the **Scheduled Maintenance** object, where field data can be defined and records can be created and modified by anyone with access. This means records can be automatically created based on other DevOps data in the system or managed by non-system admins.

Key features include dynamic updates of maintenance information at specified intervals, ensuring users remain informed without needing to refresh the page. Authorized admins can restrict app or system usage as long as the component is placed on the appropriate Lightning pages and experience sites. The app context can be defined on the component located on the Lightning page, and targeted system maintenance can be adjusted in the maintenance record based on the values of the multi-select picklist called **Applicable Apps**.

The component enhances user experience by providing timely alerts and essential information about maintenance activities, ensuring users are informed about potential disruptions.

***

_**Note**: The term **"block"** is used throughout the explanations, but it's not a complete prevention of user actions. A **"block"** is created by making a modal popup window non-dismissible during maintenance, effectively preventing any actions on the page where the component is active. This approach works on all Lightning customizable record pages and experience site pages but does not block access to stock pages like list views. Therefore, the component does not achieve a complete **"block"** of user actions in the app or system as defined by the maintenance record._