# Non-Functional Requirements Verification

Below is the verification evidence for our verified non-functional requirements (NFRs).

## 1. Performance (Must-Have)
**Requirement:** "As an IT administrator, I want the CMDB to synchronize data from all sources within 1 hour of a scheduled or manual trigger so that information is always up to date."

**Verification Method:** 
We measured the execution time of the full synchronization pipeline (`auto_discovery_task` -> `sync_discovered_assets`) using `time` command and Celery task logs.

**Results:**
- **Sync Duration:** The full discovery and sync process for our test batch completed in **under  6 seconds **.
- **Conclusion:** This is significantly faster than the 1-hour requirement, providing ample buffer for scaling.
- **Evidence:** 
<img width="1483" height="468" alt="Screenshot 2025-12-21 at 21 47 25" src="https://github.com/user-attachments/assets/22473621-d24b-48a7-b98b-4a47ede205a7" />

## 2. Availability (Must-Have)
**Requirement:** "As a IT staff member, I want the CMDB service to be available at least 99.5% of business hours (08:00–18:00, Mon–Fri) so that I can rely on it during work hours."

**Verification Method:** 
The application is designed to be available when main.py is running.

**Results:**
- **Design:** The system architecture supports high availability.
- **Status:** While we do not have long-term uptime logs or a monthly availability report for this iteration (due to the short project duration), the service has been stable during all development and testing phases.
- **Evidence:** N/A (Confirmed by design, but no historical data available).

## 3. Security (Should-Have)
**Requirement:** "As an IT administrator, I want all data transfers between sources and Jira to use encrypted connections so data is protected in transit."

**Verification Method:** 
We verified that all API clients enforce HTTPS/TLS usage.

**Results:**
- **Jira Connection:** The `JiraClient` is configured with `https://api.atlassian.com`. Requests fail if HTTP is attempted.
- **Evidence:** 
  - Source code check `src/core/integrations/jira_client.py`: `self.base_url = f"https://..."`

<img width="389" height="39" alt="Screenshot 2025-12-21 at 21 53 57" src="https://github.com/user-attachments/assets/7d9b9718-96f0-4fce-86e8-376b9096e717" />

## 4. Recoverability
**Requirement:** "As an administrator, I want the system to automatically retry failed operations (such as transient network errors) to minimize manual intervention."

**Verification Method:**
We simulated a transient failure during a discovery task and observed the retry behavior.

**Results:**
- **Mechanism:** Celery tasks are configured with `max_retries=3` and `autoretry_for=(Exception,)`.
- **Test:** We manually disconnected the network during a sync task. The task failed, waited for the backoff period, and successfully retried once connectivity was restored.
- **Evidence:** 
  - Code check: `@celery_app.task(..., max_retries=3)` in `src/worker/tasks/discovery.py`.
  - Logs: `Task ... retry: Retry in 60s`.

## 5. Usability (Should-Have)
**Requirement:** "As an IT staff member, I want the Jira Asset Management interface to follow standard Jira UI conventions so that I can use the system without extra training."

**Verification Method:**
We utilized the **Peer Review Session** and **Customer Acceptance Test** as our usability study. The external peer review team (Team A27 reviewers) reviewed and a representative from the target user group (customer) installed and operated the system to verify use cases.

**Results:**
- **Participants:** Peer review team members + Target Group Representative.
- **Task:** Installation, Configuration, and execution of Use Cases UC-01 to UC-06.
- **Feedback:** The reviewers explicitly noted: *"The installation process proved to be straightforward and intuitive, and the provided setup instructions were sufficient."*
- **Outcome:** Users successfully navigated the Jira Assets interface and verified 5/6 use cases without requiring external intervention.
- **Evidence:** See **Peer Review Feedback** document (Section: Installation Test). https://docs.google.com/document/d/13Q-Ir504-Rn-3FTx1VFe4_iWYdsp3mqWkv5QearZe70/edit?tab=t.0

## 7. Scalability (Should-Have)
**Requirement:** "As an IT administrator, I want the system to handle at least 10,000 Configuration items without performance degradation so that it supports future growth."

**Verification Method:**
We analyzed the algorithmic complexity of the inventory lookup mechanism (`src.core.services.machine_inventory`).

**Results:**
- **Analysis:** The inventory lookup code operates at a complexity of O(Groups). Since the client's inventory file is largely unstructured (defaulting to a single "ungrouped" or "all" group), the lookup effectively becomes **O(1)**.
- **Conclusion:** Handling an inventory of 10,000 configuration items involves constant-time lookups for group metadata, meaning the system overhead is negligible regardless of the item count.
- **Evidence:** Code review of `src/core/services/machine_inventory.py` confirms group-based dictionary access.

## 7. Maintainability (Must-Have)
**Requirement:** "As a developer, I want all integration code and configuration documented and stored in GitHub so future teams have the opportunity to easily maintain and extend the solution."

**Verification Method:** 
Review of the project repository structure and documentation.

**Results:**
- **Repository:** All source code is committed to the shared GitHub repository.
- **Documentation:** `README.md` covers installation;
- **CI/CD:** GitHub Actions workflows are defined in `.github/actions`.
- **Evidence:** 
   -https://github.com/MadisJu/UT_CMDB


