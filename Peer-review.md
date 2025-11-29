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

## 🏗️ Design Issues & Antipatterns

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
* **Impact:** **Maintainability/UX.** Critical failures occur silently. Users may assume an action succeeded (e.g., "Email Sent") when it actually failed, and developers have no logs to debug the issue.

### 4. Orphaned Files / Lack of Atomic Transactions
* **Location:** `CatService.create_from_payload`
* **Issue:** An image is uploaded to MinIO *before* the database transaction is successfully committed.
* **Impact:** **Storage Waste.** If the database insert fails (e.g., due to a duplicate name constraint), the file remains in MinIO storage forever with no database record pointing to it.