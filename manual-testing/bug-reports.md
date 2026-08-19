# Bug Reports

## BUG-001 — Valid Credentials Return User to Login Page

### Summary

Users are unable to log into their account using valid credentials. After selecting Login, the system briefly displays "Logging In..." before returning the user to the login page.

### Environment

**Application:** Fictional web-based login application  
**Test Type:** Functional Testing

### Preconditions

User has a registered account with valid login credentials.

### Test Data

**Email:** joe@example.com  
**Password:** Password123

### Steps to Reproduce

1. Navigate to the login page.
2. Enter the registered email address.
3. Enter the correct password.
4. Click Login.

### Expected Result

The user should be successfully authenticated and redirected to their account.

### Actual Result

The system displays "Logging In..." before returning the user to the login page. The user is not logged in and no error message is displayed.

### Severity

**High**

### Priority

**High**

### Status

**Open**