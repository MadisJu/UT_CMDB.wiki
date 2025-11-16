# Functional Requirements – High Level (User Stories)

## Personas
* **Customer**: The requesting organization (Bank of Estonia), wanting an automated solution to reduce manual work.
* **IT Administrator**: Responsible for managing servers and needs accurate, up-to-date data.
* **IT Infrastructure Manager**: Needs consolidated views and lifecycle tracking for strategic planning.
* **End User (IT staff)**: Needs to look up information quickly and run reports.
* **Finance Officer**: Needs procurement and cost data for budgeting and contract renewals.

---

<a id="FR-1"></a>
## Feature 1 - Automatic Data Collection
Related use cases: [UC-1](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-1), [UC-2](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-2), [UC-3](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-3), [UC-4](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-4), [UC-5](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-5)

| Priority      | User Story                                                                                                                              | Persona         | Scenario   | Done by Jira                                                                |
| :------------ | :-------------------------------------------------------------------------------------------------------------------------------------- | :-------------- | :------------------------------------------------------------------------- | :------- |
| **Must-have** | As a customer, I want an automatic CMDB (via Jira Asset Manager) so that I always have up-to-date infrastructure information without manual effort. | Customer        | The Bank wants to replace yearly manual updates with daily/weekly automatic updates. |
| **Must-have** | As an IT administrator, I want the system to collect server hardware details automatically so I can rely on it for troubleshooting and planning.   | IT Administrator| IT team needs inventory accuracy for capacity planning.                      |
| **Must-have** | As an IT administrator, I want the system to collect OS and key software versions so that patch management can be automated.                  | IT Administrator| Security patches must be tracked for compliance.                           |
| **Must-have** | As an IT administrator, I want the system to schedule regular updates (e.g., nightly sync) so that data is never outdated.                    | IT Administrator| Avoids stale CMDB data during audits.                                      |
| **Should-have**| As an IT administrator, I want to manually trigger a refresh of data when needed so that I can update after changes outside the schedule.      | IT Administrator| When new servers are deployed, data should be pulled instantly.            |
| **Should-have**| As an IT administrator, I want to manually edit or override data fields in Jira when automated data is incomplete or incorrect.             | IT Administrator| Fixes edge cases where automation fails.                                   | Yes |

---

## Feature 2 - Department & Scope Coverage

| Priority      | User Story                                                                                                                                           | Persona         | Scenario                                                                    | Done by Jira   |   
| :------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------- | :-------------------------------------------------------------------------- | :------- |
| **Should-have**| As a customer, I want to see information about servers used by the accounting department so I can monitor their status.                                | Customer        | Customer checks department systems once per quarter.                        | Partially |
| **Should-have**| As a customer, I want to see information about servers used by supporting IT services so I can monitor their status.                                   | Customer        | IT support team needs health status.                                        | Partially |
| **Should-have**| As a customer, I want to see information about servers used by information system services so I can monitor their status.                                | Customer        | Critical business services depend on these systems.                         | Partially |
| **Must-have** | As an IT administrator, I want the CMDB to include servers owned by other entities but located in our server rooms so that the physical asset inventory is complete. | IT Administrator| Bank must track all physical servers for security and fire safety compliance. |

---

<a id="FR-3"></a>
## Feature 3 - Data Consolidation in Jira Asset Manager
Related use cases: [UC-1](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-1), [UC-3](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-3), [UC-4](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-4), [UC-5](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-5), [UC-6](https://github.com/MadisJu/UT_CMDB/wiki/Use-cases#UC-6)

| Priority      | User Story                                                                                                                            | Persona         | Scenario                                        | Done by Jira |
| :------------ | :------------------------------------------------------------------------------------------------------------------------------------ | :-------------- | :---------------------------------------------- | :------- |
| **Must-have** | As an IT administrator, I want gathered data automatically populated into Jira Asset Manager objects so I can use Jira’s native asset tracking features. | IT Administrator| Jira is the single source of truth for assets.  |
| **Must-have** | As an IT administrator, I want Jira Asset Manager to keep records synchronized with new data so that I never see outdated information.          | IT Administrator| No more manual merges of spreadsheets.            |
| **Should-have**| As an IT administrator, I want missing or inconsistent data to be flagged so that I can correct it proactively.                             | IT Administrator| Prevents blind spots in asset tracking.           |
| **Should-have** | As an IT administrator, I want to add new fields to asset records in Jira Asset Manager so that I can store additional information when needed. | IT Administrator | Allows flexibility to capture new types of data. | Yes |


---

<a id="FR-4"></a>
## Feature 4 - Search, Filtering & Reporting

| Priority      | User Story                                                                                                                                 | Persona         | Scenario                                                  | Done by Jira |
| :------------ | :----------------------------------------------------------------------------------------------------------------------------------------- | :-------------- | :-------------------------------------------------------- | :------- |
| **Must-have** | As an end user, I want to filter servers by OS version, department, or lifecycle status so that I can quickly find what I need.       | End User        | Example: Find all Windows 2012 servers to plan upgrades.  | Yes |
| **Must-have** | As an end user, I want to search servers by OS version, department, or lifecycle status so that I can quickly find what I need.       | End User        | Example: Find all Windows 2012 servers to plan upgrades.  | Yes |
| **Should-have**| As an end user, I want to generate lifecycle reports (e.g., end-of-support dates) so I can plan migrations and renewals.                         | End User        | Used during quarterly IT planning meetings.               | Yes |
| **Should-have**| As an IT administrator, I want Jira to create automated dashboards showing hardware and software status so that I can monitor overall health.      | IT Administrator| Daily dashboard check by IT team.                         | Yes |
| **Could-have** | As an IT administrator, I want Jira to notify me when license expiration or support end dates approach so that I can act early.                   | IT Administrator| Avoids service downtime.                                  | Yes |

---

## Feature 5 - Procurement & Financial Data

| Priority      | User Story                                                                                                                                   | Persona                   | Scenario                                    | Done by Jira |
| :------------ | :------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------ | :------------------------------------------ | :------- |
| **Must-have** | As the IT Infrastructure Manager, I want to import procurement data (purchase/booking dates) automatically from accounting so lifecycle data stays accurate. | IT Infrastructure Manager | Reduces manual Excel lookups.               |
| **Should-have**| As the finance officer, I want to see aggregated costs per department in Jira so that I can plan budgets.                                        | Finance Officer           | Financial planning cycle uses this data.    | Yes |
| **Could-have** | As the finance officer, I want to get notifications when support contracts are about to expire so I can renew in time.                           | Finance Officer           | Helps avoid late renewal penalties.         |

---

<a id="FR-6"></a>
## Feature 6 - Visualization & Dashboards

| Priority      | User Story                                                                                                                              | Persona                   | Scenario                                            | Done by Jira |
| :------------ | :-------------------------------------------------------------------------------------------------------------------------------------- | :------------------------ | :-------------------------------------------------- | :------- |
| **Must-have** | As the IT Infrastructure Manager, I want a consolidated dashboard that lists hardware details, OS, software, and purchase dates so that I can plan renewals. | IT Infrastructure Manager | Used in monthly IT management meetings.             | Yes |
| **Should-have**| As an end user, I want a simple UI view in Jira for non-technical staff so they can easily browse servers without training.                | End User                  | Improves adoption by non-IT users.                  | Yes |
| **Could-have** | As an end user, I want to visualize server distribution (e.g., by department or location) on charts so that I can present data to management. | End User                  | Adds visual insights for management reports.        | Yes |

