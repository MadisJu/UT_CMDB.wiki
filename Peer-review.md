# Code review

## Security Vulnerabilities

### 1. Credentials in Database Connection String
* **Location:** `backend/app/db/session.py`
* **Issue:** The connection string contains hardcoded credentials (`user:password`).
* **Impact:** If the repository is shared or leaked, attackers gain direct access to the database.

### 2. Weak Default Admin Password
* **Location:** `backend/app/services/auth_service.py` (Function: `bootstrap_admin`)
* **Issue:** The default admin is created with the password `"admin12345"`.
* **Impact:** If the default password is not immediately changed after deployment, the admin account is easily compromised.

---

## Design Issues & Antipatterns

### 1. Redundant Data Model
* **Location:** `backend/app/models/cat.py` vs `FosterHome` entity.
* **Issue:** The `Cat` model duplicates foster home details (`foster_home_name`, `phone`, etc.) directly on the table rather than referencing the `FosterHome` entity.
* **Impact:** **Data Integrity.** If a foster home changes their phone number, the update must be applied to every single Cat record associated with them. Failure to do so leads to data inconsistency.

### 2. Improper Error Handling
* **Locations:**
    * `backend/app/main.py` (Email sending)
* **Issue:** Errors are caught using printing in terminal.
* **Impact:** **Maintainability/UX.** Critical failures occur silently. Developers have no logs to debug the issue, although it prints in the terminal EMAIL ERROR.

--- 

# Installation test

We didn’t encounter any problems in setting up the project and getting it running in our local environment. We followed the steps that were provided in their readme.md file, which were explained well enough.

---

# Acceptance test

These tests are conducted in the Chrome browser.

### FR-5. [Any manager] As a manager, I want to delete or archive outdated cat profiles, so that the database stays clean. 
I didn’t exactly find the delete/archive button, so I am guessing it is the button with the box icon. It worked but for a new user this button is confusing, since there is no label, what button it is. I would suggest adding a little label “delete” or “archive” while hovering over the button. And the FR-5 says that I have a chance to either archive or delete, but I found only that button, where is the other button for either archiving or deleting, depending which the button below is.

Picture from cat list view:
<img width="181" height="126" alt="Screenshot 2025-11-29 at 18 27 31" src="https://github.com/user-attachments/assets/ffc2e865-7e62-4b0e-9041-038ad2a72a55" />


### FR-6: [Any manager] As a manager, I want to upload external files (photos, PDFs, Word docs), so that each cat's record includes all relevant documents.

I found only one way to upload a PDF file and it was through cat’s medical info (terviseinfo), but what if the file is not specifically related to medical info, as the FR-6 says? Otherwise uploading a PDF file through medical info worked but I don’t see a solution to FR-6.


### FR-15. [Any manager]As a manager, I want to delete added calendar events if they are no longer relevant, so that my schedule stays current.

This solution is not implemented.

### FR-17. [Any manager] As a manager, I want to search cats by text fields (name, age, sex, origin), so that I can find a cat quickly. 
Otherwise working but can’t find age and sex text fields to search from. Or by “age” do you mean “KK alates”, since this is not exactly the age?

<img width="1367" height="359" alt="Screenshot 2025-11-29 at 18 28 22" src="https://github.com/user-attachments/assets/d51a5193-465d-4f21-9f95-ad298f7ed3d5" />


### FR-20. [Malle] As a social media manager, I want to see cat profiles and images, so that I can use them in campaigns.
I can add images to cats, but can’t view them, this “Lisa vabatahlik” window opens when I click on cat’s image:
<img width="1375" height="692" alt="Screenshot 2025-11-29 at 18 28 54" src="https://github.com/user-attachments/assets/910d6613-bf63-444f-9ab5-dc319fc1e5d0" />


### FR-22. [Any manager] As a senior manager, I want to add new rescuers with their contact information and assign them roles, so that new volunteers can be onboarded into the system easily. 
Showing wrong error message.
At first I wasn’t able to create a new rescuer, kept getting the “email is already in use” error, tested all kinds of weird emails that likely are not in use and still got that error (picture below). 
Then I kept the email and changed my phone number to eight digits and then I was able to create a new rescuer.


<img width="1381" height="487" alt="Screenshot 2025-11-29 at 18 29 51" src="https://github.com/user-attachments/assets/f38b19bc-4702-4dd6-a3cd-79166e94ee3a" />


---

## Missing Features (Should/Could Haves)
The following requirements were not found in the current build:

* **FR-25.:** Not implemented yet, can’t find the foster home column to filter from.
* **FR-27:** Not implemented yet, couldn’t find it.
* **FR-29:** Not implemented yet, couldn’t find it.
* **FR-30:** Not implemented yet, couldn’t find it.

---

## Other suggestions

I created a rescuer and put him as “haldur” so I could assign him a cat. Later I changed that rescuer to “vabatahltik” but that rescuer still remained as this cat’s manager (active cat). Changing the rescuer from cat’s view or cat list view became tricky, hard to explain, try this yourself to understand it better. Possible solution: all active cats should be highlighted when some rescuer changes status from “haldur” to “vabatahtlik”, so the managers would notice it, since only “haldur” status rescuers can manage cats.