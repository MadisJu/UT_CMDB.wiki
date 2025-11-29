# Code Review Report

##Security Vulnerabilities

### 1. Hardcoded Secrets in Source Code
* **Location:** `backend/app/services/user_service.py`
* **Issue:** The `SECRET_KEY` used for signing JWT tokens is hardcoded as `"randomkey"`.
* **Impact:** **Critical.** Anyone with access to the source code can forge authentication tokens, impersonate any user, and take over accounts.


### 2. Credentials in Database Connection String
* **Location:** `backend/app/db/session.py`
* **Issue:** The connection string contains hardcoded credentials (`user:password`).
* **Impact:** **High.** If the repository is shared or leaked, attackers gain direct access to the database.

### 3. Weak Default Admin Password
* **Location:** `backend/app/services/auth_service.py` (Function: `bootstrap_admin`)
* **Issue:** The default admin is created with the password `"admin12345"`.
* **Impact:** **High.** If the default password is not immediately changed after deployment, the admin account is easily compromised.

---

## Design Issues & Antipatterns

### 1. Blocking Operations in Async Routes
* **Locations:**
    * `backend/app/services/email_service.py` (Uses `smtplib`)
    * `backend/app/services/file_utils.py` (Uses synchronous Minio client and `sha256_file`)
* **Issue:** The application runs on FastAPI (asynchronous), but these services use blocking I/O libraries.
* **Impact:** **Performance.** These operations block the main event loop. For example, if an email takes 2 seconds to send, the server creates a bottleneck where it cannot respond to *any* other requests during that window.

### 2. Redundant Data Model (Normalization)
* **Location:** `backend/app/models/cat.py` vs `FosterHome` entity.
* **Issue:** The `Cat` model duplicates foster home details (`foster_home_name`, `phone`, etc.) directly on the table rather than referencing the `FosterHome` entity.
* **Impact:** **Data Integrity.** If a foster home changes their phone number, the update must be applied to every single Cat record associated with them. Failure to do so leads to data inconsistency.

### 3. Improper Error Handling (Swallowing Exceptions)
* **Locations:**
    * `backend/app/main.py` (Email sending)
    * `backend/app/services/user_service.py` (Creation/Updates)
* **Issue:** Errors are caught using `except Exception: pass`.
* **Impact:** **Maintainability/UX.** Critical failures occur silently. Users may assume an action succeeded (e.g., "Email Sent") when it actually failed, and developers have no logs to debug the issue, although it prints in the terminal EMAIL ERROR.

### 4. Orphaned Files / Lack of Atomic Transactions
* **Location:** `CatService.create_from_payload`
* **Issue:** An image is uploaded to MinIO *before* the database transaction is successfully committed.
* **Impact:** **Storage Waste.** If the database insert fails (e.g., due to a duplicate name constraint), the file remains in MinIO storage forever with no database record pointing to it.


# QA & Acceptance Testing Report

## Installation Test
* **Status:** Passed
* **Notes:** No issues encountered setting up the project locally. The steps in `readme.md` were accurate and easy to follow.

---

## Functional Acceptance Tests (performed in Chrome browser)

### FR-5: Delete/Archive Outdated Profiles
* **Status:** Usability Issue / Functional Gap
* **Issue:**
    * **UI Confusion:** The delete/archive action appears to be a button with a box icon, but it lacks a label. It is unclear if this action deletes or archives the record.
    * **Missing Functionality:** The requirement specifies a choice to **Delete OR Archive**, but only one button exists.
* **Suggestion:**
    * Add tooltips (hover text) labeled "Delete" or "Archive".
    * Implement distinct buttons or a dropdown to separate the Archive action from the Delete action.
<img width="181" height="126" alt="Screenshot 2025-11-29 at 18 27 31" src="https://github.com/user-attachments/assets/ffc2e865-7e62-4b0e-9041-038ad2a72a55" />


### FR-6: Upload External Files (General)
* **Status:** Failed
* **Issue:** File upload is only possible within the "Medical Info" (*Terviseinfo*) section.
* **Gap:** Users cannot upload non-medical documents (general PDFs, Word docs) as required by the user story.

### FR-15: Delete Calendar Events
* **Status:** Not Implemented
* **Issue:** Functionality to delete irrelevant calendar events is missing entirely.

### FR-17: Search Cats by Text Fields
* **Status:** Partial Implementation
* **Issue:**
    * **Missing Fields:** Cannot search specifically by Age or Sex.
    * **Confusing Label:** The label "KK alates" is ambiguous; it is unclear if this refers to Age or another metric.

<img width="1367" height="359" alt="Screenshot 2025-11-29 at 18 28 22" src="https://github.com/user-attachments/assets/d51a5193-465d-4f21-9f95-ad298f7ed3d5" />


### FR-20: View Cat Images
* **Status:** Bug
* **Issue:** Clicking on a cat's thumbnail does not open the image gallery. Instead, it incorrectly opens the "Add Volunteer" (*Lisa vabatahtlik*) modal window.
<img width="1375" height="692" alt="Screenshot 2025-11-29 at 18 28 54" src="https://github.com/user-attachments/assets/910d6613-bf63-444f-9ab5-dc319fc1e5d0" />


### FR-22: Add New Rescuer
* **Status:** Bug / UX Issue
* **Issue:** **Misleading Error Message.**
    * When creating a rescuer with an invalid phone number length, the system returns an "Email is already in use" error.
    * The tester verified the email was unique; the error only resolved when the phone number was changed to 8 digits.
* **Fix:** Validation logic must return specific error messages for specific fields (e.g., "Phone number must be at least X digits").

<img width="1381" height="487" alt="Screenshot 2025-11-29 at 18 29 51" src="https://github.com/user-attachments/assets/f38b19bc-4702-4dd6-a3cd-79166e94ee3a" />


---

## Missing Features (Should/Could Haves)
The following requirements were not found in the current build:

* **FR-25 (Filter by Foster Home):** Filter column missing.
* **FR-27 (Overdue Tasks Dashboard):** Dashboard not implemented.
* **FR-29 (Expense Overview):** Financial overview not implemented.
* **FR-30 (CSV Import):** Import functionality not implemented.

---

## Logic & Workflow Suggestions

### Rescuer Role Downgrade (Edge Case)
* **Scenario:** A rescuer with the role **"Haldur"** (Manager) is assigned as the manager of a cat. Later, their role is changed to **"Vabatahtlik"** (Volunteer).
* **Issue:** The rescuer remains the assigned manager of the active cat, despite "Vabatahtlik" users not having management permissions.
* **Suggestion:**
    * Implement a check when downgrading roles.
    * Highlight active cats where the assigned manager has lost "Haldur" status so admins can reassign them.