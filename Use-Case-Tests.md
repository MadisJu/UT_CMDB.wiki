## This table covers the Main Success and Alternate Scenarios for all defined Use Cases.

| Test Case ID | Use Case | Description | Steps to Reproduce | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01-Main** | **UC-01:** Perform Automated Data Synchronization | Verify that the scheduled synchronization runs automatically without user intervention. | 1. Ensure Scheduler service is running. <br> 2. Wait for the configured interval (e.g., 24h) or force a test interval. <br> 3. Monitor logs and Asset System. | The job starts automatically at the correct time. Logs show success. New/updated assets appear in the Asset Management System. | **Passed** |
| **TC-01-AltE1** | **UC-01:** Perform Automated Data Synchronization | Scheduler fails to trigger automated sync | 1. Stop or misconfigure scheduler service.<br>2. Wait beyond scheduled trigger time.<br>3. Inspect logs or job activity. | No sync runs. System logs scheduler failure. Job status recorded as "On Failure". | Passed |
| **TC-01-AltE4** | **UC-01:** Perform Automated Data Synchronization | Cannot reach Asset Management API | 1. Disable or block API endpoint (network/firewall/service down).<br>2. Allow automated synchronization to trigger.<br>3. Review logs. | System logs API connection failure and aborts sync. No updates occur. Job result marked "On Failure". | Passed |
| **TC-02-Main** | **UC-02:** Configure Synchronization Interval | Verify that an Administrator can successfully change the sync frequency. | 1. As Admin, open configuration. <br> 2. Change interval to a new valid value (e.g., "12 hours"). <br> 3. Save and check Scheduler logs. | System accepts the value. **SR-01:** The Scheduler *immediately* recalculates the next run time based on the new interval. | **Passed** |
| **TC-02-AltE1** | **UC-02:** Configure Synchronization Interval | Administrator enters invalid format | 1. As Admin, enter invalid interval (e.g. “often”).<br>2. Click Save.<br>3. Observe system response. | System rejects the value, displays validation error, and keeps previous interval in effect. | Passed |
| **TC-02-AltE4** | **UC-02:** Configure Synchronization Interval | Scheduler fails to reload updated config | 1. Enter valid interval and save.<br>2. Simulate scheduler unavailability or reload failure.<br>3. Check logs and active runtime interval. | System logs reload failure. Previous scheduler interval remains active. Job continues on old schedule. | Passed |
| **TC-03-Main** | **UC-03:** Trigger Immediate Data Sync | Verify that the "Sync Now" function executes the full pipeline immediately. | 1. Ensure system is idle. <br> 2. Trigger "Sync Now" (via API/UI). <br> 3. Monitor logs. | Discovery and Synchronization start immediately. Logs confirm a full run (discovery, normalization, update) was completed. | **Passed** |
| **TC-03-AltE1** | **UC-03:** Trigger Immediate Data Sync | Manual sync requested while another sync is running | 1. Start a sync job (API/UI).<br>2. Before it completes, trigger another “Sync Now”.<br>3. Observe system response. | System rejects request and reports that job is already running. No secondary actions taken. | Passed |
| **TC-03-AltE4** | **UC-03:** Trigger Immediate Data Sync | Asset Management API unreachable during manual sync | 1. Trigger “Sync Now”.<br>2. Simulate API outage (service down, network block).<br>3. Check job logs and summary. | System aborts the job, logs API failure, and does not perform any updates. | Passed |
| **TC-04-Main** | **UC-04:** Monitor Synchronization Health | Verify that the Administrator can view the history and details of past jobs. | 1. Execute a few sync jobs. <br> 2. Navigate to the Sync History view/API. <br> 3. Select the most recent job to view details. | A list of jobs is displayed (sorted by date). Detailed view shows: Start/End time, Outcome, and Record Counts. | **Passed** |
| **TC-04-AltE1** | **UC-04:** Monitor Synchronization Health | No previous sync history exists | 1. Clear job history or deploy fresh system instance.<br>2. Navigate to Sync History.<br>3. View displayed results. | System shows empty history | Passed |
| **TC-04-AltE3** | **UC-04:** Monitor Synchronization Health | Log storage unavailable / cannot access logs | 1. Simulate log storage failure or permission denial.<br>2. Navigate to Sync History.<br>3. Attempt to retrieve job data. | System reports error, showing no history. No data is modified. | Passed |
| **TC-05-Main** | **UC-05:** Add Discovery Target | Verify that a new server target can be added and is included in the next run. | 1. Add a new valid IP/Hostname to configuration. <br> 2. Trigger a Manual Sync (UC-03). <br> 3. Check logs. | The system saves the target. The subsequent sync run attempts to discover the new target. | **Passed** |
| **TC-05-AltE1** | **UC-05:** Add Discovery Target | Adding a duplicate server target | 1. Add a target hostname/IP that already exists.<br>2. Save configuration.<br>3. Observe system response. | System rejects the request. Existing list remains unchanged. | Passed |
| **TC-05-AltE2** | **UC-05:** Add Discovery Target | Invalid hostname/IP format | 1. Enter malformed hostname or invalid IP (e.g. “300.300.1.999”).<br>2. Save configuration.<br>3. Observe result. | System rejects input and prompts Administrator to correct the value. Previous configuration remains unchanged. | Passed |
| **TC-06-Main** | **UC-06:** Configure Attribute Mapping | Verify that CMDB fields can be mapped to Asset Manager IDs. | 1. Map an internal field (e.g., `cpu_count`) to a valid External ID (e.g., `101`). <br> 2. Save. <br> 3. Run a sync. | The system saves the mapping. The sync job uses the new ID to populate data in the Asset Manager. | **Passed** |
| **TC-06-AltE1** | **UC-06:** Configure Attribute Mapping | Invalid attribute ID entered | 1. Attempt to map a CMDB field to an attribute ID that is non-numeric or does not exist.<br>2. Save configuration.<br>3. Observe system response. | System rejects invalid ID, displays validation error, and retains previous mapping. | Passed |
| **TC-06-AltE2** | **UC-06:** Configure Attribute Mapping | Duplicate mapping to same attribute ID | 1. Map two different CMDB fields to the same Asset Manager attribute ID.<br>2. Save configuration.<br>3. Observe system response. | System blocks configuration and prompts user to correct duplicate mapping. | Passed |


Justifications for the Alternate flow tests:

TC-01-AltE1 
<img width="1068" height="85" alt="image" src="https://github.com/user-attachments/assets/4aab85d3-2f8a-4b5f-9229-bba3e853cd9a" />

TC-01-AltE4
<img width="1077" height="80" alt="image" src="https://github.com/user-attachments/assets/1c44a928-dc70-41e6-99e3-0dfbb03a6865" />

TC-02-AltE1
<img width="665" height="91" alt="image" src="https://github.com/user-attachments/assets/b2d80c91-42eb-4fae-8879-dac7f56a70ca" />

TC-03-AltE4
<img width="1060" height="69" alt="image" src="https://github.com/user-attachments/assets/9d8ce34e-d929-4379-8909-f0c07cc5340e" />

TC-04-AltE3
<img width="774" height="78" alt="image" src="https://github.com/user-attachments/assets/3ff1ab56-2b2b-480e-8312-a49508d9eabe" />

TC-05-AltE2
<img width="1081" height="159" alt="image" src="https://github.com/user-attachments/assets/3b2c23cd-52cc-40bd-a65d-24772fb93d91" />



