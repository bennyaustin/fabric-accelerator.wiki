The Fabric Accelerator leverages real-time Fabric events to monitor and alert significant occurrences, enhancing the observability of your data platform. This observability encompasses all activities within OneLake and Fabric workspaces, as well as the execution of data pipelines and Spark notebooks. Currently, the following monitoring and alerts are available:

* Frequently used Fabric workspaces, item types, items, users, and user actions.
* Frequently run data pipelines and Spark notebooks, including elapsed duration, execution status, trigger types, job types, and schedules.
* Frequently used OneLake actions by users.
* Alerts for job execution anomalies.
* Alerts for jobs showing regression trends compared to the last 60 days.
* Alerts for OneLake usage anomalies.
* Alerts for new users, among others.

## How this is done.
![Fabric Events and Alerts](https://github.com/bennyaustin/fabric-accelerator/blob/main/images/Observability.png)
Event Stream
KQL Database
Update Policies
Materialized Tables
Real-Time Dashboards
Alerts
## What's the output look like?
## Alerts
