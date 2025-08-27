# TestRigor, which is a platform for test automation.
This README provides an overview of the automated test case for the **Login to the Application** functionality, created and executed using the **TestRigor** platform.

---

### 📋 Overview
This test case automates the process of logging into an application and verifies that the correct page loads after a successful login. The test steps are written in plain, human-readable English, making them easy to understand and maintain.

---

### 🛠️ Test Case Steps
The automated test performs the following actions in sequence:
1.  [cite_start]**Enter Username:** Enters "Admin" into the username field[cite: 1, 3, 4, 5, 6, 8, 9, 10, 11, 12].
2.  [cite_start]**Enter Password:** Enters "admin123" into the password field[cite: 1, 3, 4, 5, 6, 8, 9, 10, 11, 12].
3.  [cite_start]**Click Login:** Clicks the "Login" button to submit the credentials[cite: 1, 3, 4, 5, 6, 8, 9, 10, 11, 12].

---

### ✅ Test Results
After the login steps, the test case validates the presence of specific keywords on the resulting page to confirm a successful login. The following keywords were checked:

#### **Passed Tests**
[cite_start]The test successfully passed when checking for the following elements, indicating that they were present on the page after a successful login[cite: 2, 3, 4, 5, 6]:
* `Leave`
* `Time`
* `PIM`
* `My Info`
* `Claim`

#### **Failed Tests**
[cite_start]The test failed when checking for the following elements, which were not found on the page after logging in[cite: 7, 8, 9, 10, 11, 12]:
* `country`
* `History`
* `Count`
* `Contact`
* `Health`
