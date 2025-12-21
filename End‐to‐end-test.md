| Test ID | Scenario Name | Use Cases Involved | Description & Preconditions | Execution Type | Steps to Reproduce | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **E2E-01** | **Initial Asset Discovery**<br>(Provisioning & Creation) | **UC-03** (Trigger Sync)<br>**UC-05** (Add Target)<br>**UC-06** (Attribute Mapping) | **Goal:** Verify that a new, previously unknown server is correctly discovered and created in Jira.<br><br>**Preconditions:**<br>- System running.<br>- Target is reachable via SSH.<br>- Target does NOT exist in Jira Assets. | Manual | 1. **Configuration:** Add the target's IP address to the Discovery List (UC-05).<br>2. **Trigger Sync:** Trigger a manual Sync operation.<br>3. **Verification:** Open Jira Asset Management and search for the server by its Hostname. | 1. Configuration is saved successfully.<br>2. Sync job logs show Success and "**Records Created: 1**".<br>3. **New Asset is created** in Jira with correct attributes (OS, CPU, RAM). | **Passed** |
| **E2E-02** | **Asset Attribute Update**<br>(Idempotency & Data Freshness) | **UC-03** (Trigger Sync)<br>**UC-06** (Attribute Mapping) | **Goal:** Verify that changes on an existing server are propagated to Jira without creating duplicates.<br><br>**Preconditions:**<br>- System running.<br>- **Target already exists in Jira** (Result of E2E-01).<br>- Target configuration has changed (e.g. RAM/CPU increased). | Manual | 1. **Modify Target:** Simulate a change in target's attributes (e.g., change RAM or CPU count to a new static value).<br>2. **Trigger Sync:** Trigger Sync again (UC-03).<br>3. **Verification:** Refresh the existing Asset record in Jira. | 1. Sync job starts.<br>2. Sync job logs show Success and "**Records Updated: 1**" (Records Created: 0).<br>3. **Asset is updated** in Jira (new values visible), "Last Updated" timestamp is changed, and **no duplicate records exist**. | **Passed** |
| **E2E-03** | **Automated Synchronization**<br>(Scheduler Verification) | **UC-01** (Automated Sync)<br>**UC-02** (Config Interval) | **Goal:** Verify that the system automatically triggers synchronization based on the configured time interval.<br><br>**Preconditions:**<br>- System is running.<br>- At least one reachable target is configured. | Automated | 1. **Reconfigure:** Change synchronization interval to a short duration (e.g., 60 seconds) via Settings (UC-02).<br>2. **Wait:** wait for the interval to pass.<br>3. **Verify:** Check the Last Updated timestamp of the asset in Jira. | 1. Interval configuration is applied immediately.<br>2. Scheduler triggers the job automatically. <br>3. Asset timestamp in Jira reflects the automatic run time. | **Passed** |


**1. Creating Asset:**

<img width="1067" height="127" alt="Screenshot 2025-12-02 at 23 02 21" src="https://github.com/user-attachments/assets/f7244388-0a89-48ae-8b7d-a96d78ebb380" />


**2. Updating Asset:**

<img width="1061" height="236" alt="Screenshot 2025-12-02 at 23 02 48" src="https://github.com/user-attachments/assets/d247d38d-35f2-4a65-b6b0-6738cb3837d8" />


**3. Asset in Jira Assets Manager:**

<img width="1273" height="907" alt="Screenshot 2025-12-02 at 23 03 03" src="https://github.com/user-attachments/assets/713bb35e-1657-4ae9-82cf-3976cb8c2c95" />
