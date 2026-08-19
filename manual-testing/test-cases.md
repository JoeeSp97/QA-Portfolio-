# Login Test Cases

## Test Environment

Fictional web-based login application.

## Test Case 001 — Successful Login

**Objective:**  
Verify that a registered user can successfully log in.

**Precondition:**  
User has a registered account.

**Steps:**
1. Enter a valid registered email address.
2. Enter the correct password.
3. Select Login.

**Expected Result:**  
The user is successfully logged in and taken to their account.

**Test Type:** Positive / Functional

---

## Test Case 002 — Correct Email, Incorrect Password

**Objective:**  
Verify that a user cannot log in with an incorrect password.

**Steps:**
1. Enter a valid registered email address.
2. Enter an incorrect password.
3. Select Login.

**Expected Result:**  
The user is not logged in and an appropriate error message is displayed.

**Test Type:** Negative / Functional

---

## Test Case 003 — Incorrect Email, Correct Password

**Objective:**  
Verify that a user cannot log in using an unregistered email address.

**Steps:**
1. Enter an unregistered email address.
2. Enter a valid password.
3. Select Login.

**Expected Result:**  
The user is not logged in and an appropriate error message is displayed.

**Test Type:** Negative / Functional

---

## Test Case 004 — Incorrect Email and Password

**Objective:**  
Verify that login is rejected when both credentials are incorrect.

**Steps:**
1. Enter an unregistered email address.
2. Enter an incorrect password.
3. Select Login.

**Expected Result:**  
The user is not logged in and an appropriate error message is displayed.

**Test Type:** Negative / Functional

---

## Test Case 005 — Email Without Password

**Objective:**  
Verify that login cannot be attempted without a password.

**Steps:**
1. Enter a valid registered email address.
2. Leave the password field empty.
3. Select Login.

**Expected Result:**  
The user is prompted to enter a password.

**Test Type:** Validation

---

## Test Case 006 — Password Without Email

**Objective:**  
Verify that login cannot be attempted without an email address.

**Steps:**
1. Leave the email field empty.
2. Enter a valid password.
3. Select Login.

**Expected Result:**  
The user is prompted to enter an email address.

**Test Type:** Validation

---

## Test Case 007 — Both Fields Empty

**Objective:**  
Verify that login cannot be attempted when both required fields are empty.

**Steps:**
1. Leave the email field empty.
2. Leave the password field empty.
3. Select Login.

**Expected Result:**  
The user is prompted to enter the required login details.

**Test Type:** Validation

---

# Password Boundary Tests

The password requirement is between 8 and 20 characters.

## Test Case 008 — 7 Character Password

**Input:** 7 characters

**Expected Result:**  
Password is rejected because it is below the minimum length.

**Test Type:** Boundary / Negative

---

## Test Case 009 — 8 Character Password

**Input:** 8 characters

**Expected Result:**  
Password is accepted because it meets the minimum length requirement.

**Test Type:** Boundary / Positive

---

## Test Case 010 — 9 Character Password

**Input:** 9 characters

**Expected Result:**  
Password is accepted.

**Test Type:** Boundary / Positive

---

## Test Case 011 — 19 Character Password

**Input:** 19 characters

**Expected Result:**  
Password is accepted.

**Test Type:** Boundary / Positive

---

## Test Case 012 — 20 Character Password

**Input:** 20 characters

**Expected Result:**  
Password is accepted because it meets the maximum length requirement.

**Test Type:** Boundary / Positive

---

## Test Case 013 — 21 Character Password

**Input:** 21 characters

**Expected Result:**  
Password is rejected because it exceeds the maximum length.

**Test Type:** Boundary / Negative