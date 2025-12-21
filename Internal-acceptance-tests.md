## Internal Acceptance Test Case: Full Synchronization Pipeline

**Related Use Cases:**
*   [UC-01 Perform Automated Data Synchronization](https://github.com/MadisJu/UT_CMDB/wiki/Use-Cases#uc-01)
*   [UC-03 Trigger Immediate Data Sync](https://github.com/MadisJu/UT_CMDB/wiki/Use-Cases#uc-03)

**Objective:** Verify that the synchronization pipeline (Discovery → Normalization → Jira Sync) functions correctly whether triggered manually by an administrator or automatically by the system scheduler.

### Preconditions
*   System services (API, Worker, Celery) are running.
*   `inventory.ini` contains valid targets.
*   Jira connectivity is configured.

### Action Performed
1.  **Manual Trigger (UC-03):** Initator invoked `POST /api/v1/discovery/auto`.
2.  **Scheduled Trigger (UC-01):** System scheduler was configured with a test interval (30s) and allowed to run.

### Verification Steps & Results

1.  **Trigger Mechanisms:**
    *   **Manual:** API returned `202 Accepted`. Task execution began immediately. (✅ PASS) 
<img width="519" height="42" alt="image" src="https://github.com/user-attachments/assets/9923b7dd-bc8a-4c2b-b339-460bece4853d" />
    *   **Scheduled:** Scheduler process identified the due task and queued it automatically after the configured interval. (✅ PASS)
<img width="635" height="23" alt="image" src="https://github.com/user-attachments/assets/3d2a0649-3721-4a54-a272-1b28da48af48" />

2.  **Discovery Phase:**
    *   **Expected:** System connects to the target (`chronia`) and retrieves facts.
    *   **Actual:** Logs confirmed successful connection and fact retrieval for both manual and scheduled runs.
    *   **Status:** ✅ PASS 
<img width="1470" height="117" alt="image" src="https://github.com/user-attachments/assets/060e1758-d690-4bb0-9f67-882787173105" />


3.  **Normalization Phase:**
    *   **Expected:** Raw facts are parsed into the internal asset model.
    *   **Actual:** Assets were correctly created in memory with normalized attributes (OS, CPU, Memory).
    *   **Status:** ✅ PASS

4.  **Jira Sync Phase:**
    *   **Expected:** System matches the asset to a Jira object and updates attributes using the manual mapping file.
    *   **Actual:** Logs confirmed "Successfully synced discovered assets to Jira". The system respected the `jira_field_map.json` configuration and did not attempt to auto-create missing attributes.
    *   **Status:** ✅ PASS 
<img width="769" height="241" alt="image" src="https://github.com/user-attachments/assets/0206eee2-831f-435f-8fd3-78846f952c38" />


### Conclusion
The synchronization subsystem is fully functional. It correctly handles both on-demand requests and background scheduled execution. The core logic for discovery and Jira integration is consistent across both trigger methods.

