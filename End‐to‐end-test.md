## 4. End-to-End Testing

| Test ID | Scenario Name | Use Cases Involved | Description & Preconditions | Execution Type | Steps to Reproduce | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **E2E-01** | **Full Asset Lifecycle**<br>(Provisioning, Discovery, Updates) | **UC-03** (Trigger Sync)<br>**UC-05** (Add Target)<br>**UC-06** (Attribute Mapping) | **Goal:** Verify that a new server is discovered, added to Jira, and updated correctly without duplicates.<br><br>**Preconditions:**<br>- System running.<br>- Targetis reachable via SSH.<br>- Jira project is clean (or target does not exist). | Manual | 1. **Configuration:** Navigate to Settings and add the target's IP address to the Discovery List (UC-05).<br>2. **Initial Sync:** Trigger a manual "Sync Now" operation via the Dashboard (UC-03).<br>3. **Verification:** Open Jira Asset Management and search for the server by its Hostname.<br>4. **Modify Target:** Simulate a change in target's attributes (e.g., change RAM or CPU count to a new static value).<br>5. **Re-Sync:** Trigger "Sync Now" again.<br>6. **Final Verification:** Refresh the Asset record in Jira. | 1. Configuration is saved successfully.<br>2. Sync job logs show "Success" and "Records Created: 1".<br>3. **Asset is created** in Jira with correct attributes mapped via UC-06 (OS, CPU, RAM).<br>4. Environment state changes.<br>5. Sync job logs show "Success" and "Records Updated: 1" (Records Created: 0).<br>6. **Asset is updated** in Jira (new values visible), timestamp is updated, and no duplicate records exist. | **Passed** |
| **E2E-02** | **Automated Synchronization**<br>(Scheduler Verification) | **UC-01** (Automated Sync)<br>**UC-02** (Config Interval) | **Goal:** Verify that the system automatically triggers synchronization based on the configured time interval.<br><br>**Preconditions:**<br>- System is running.<br>- At least one reachable target is configured. | Automated | 1. **Reconfigure:** Change synchronization interval to a short duration (e.g., 60 seconds) via Settings (UC-02).<br>2. **Wait:** wait for the interval to pass.<br>3. **Verify:** Check the Last Updated timestamp of the asset in Jira. | 1. Interval configuration is applied immediately.<br>2. Scheduler triggers the job automatically. <br>3. Asset timestamp in Jira reflects the automatic run time. | **Passed** |


**1. Creating Asset:**

<img width="1067" height="127" alt="Screenshot 2025-12-02 at 23 02 21" src="https://github.com/user-attachments/assets/f7244388-0a89-48ae-8b7d-a96d78ebb380" />


**2. Updating Asset:**

<img width="1061" height="236" alt="Screenshot 2025-12-02 at 23 02 48" src="https://github.com/user-attachments/assets/d247d38d-35f2-4a65-b6b0-6738cb3837d8" />


**3. Asset in Jira Assets Manager:**

<img width="1273" height="907" alt="Screenshot 2025-12-02 at 23 03 03" src="https://github.com/user-attachments/assets/713bb35e-1657-4ae9-82cf-3976cb8c2c95" />
