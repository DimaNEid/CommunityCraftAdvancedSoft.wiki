# **Middleware Documentation**


## **Token Verification Middleware**
`verifyToken.js`

* This middleware is responsible for verifying the JSON Web Tokens (JWT) attached to the incoming requests. It ensures that the request is authenticated.


### **Usage:**
* Include verifyToken in your route definition to protect endpoints:
 
`const verifyToken = require('..middleware/verifyToken');`

`app.get('/protected-route', verifyToken, (req, res) => {
});`

### Description:
* The verifyToken middleware performs the following checks:

1. Extracts the token from the Authorization header.
2. If a token is not provided, it responds with HTTP 401, indicating that access is denied.
3. If a token is present, it attempts to verify the token with the secret key.
4. If verification fails, it responds with HTTP 400, indicating an invalid token.
5. Upon successful verification, it attaches the decoded user information to req. user and passes control to the next middleware.


***

## User Session Check Middleware

`checkLoggedIn.js`

This middleware checks whether the user has been authenticated and a user session exists.


### **Usage:**
`checkLoggedIn.js` 

* Include checkLoggedIn in your route definition to verify user session:

`const checkLoggedIn = require('..middleware/checkLoggedIn');`
`app.post('/user-action', checkLoggedIn, (req, res) => { });`


### **Description:**
* The `checkLoggedIn` middleware performs the following:
1. Checks for the presence of `req.user`, which should be set by previous authentication middleware.
2. If req.user is not set, it responds with HTTP 401, prompting the user to log in.
3. If the check passes, it proceeds to the next middleware.


***

# Scheduled Task for Expired Borrow Records

`cronJobs.js`
* This script contains a scheduled task to update borrow records that have expired.

**### Description**
* The scheduled task performs these steps:

1. Executes an SQL statement to mark borrow records as expired where the end date is in the past and not already marked expired.
2. Upon successful update, it retrieves and returns the IDs of the updated borrow records.
3. Make sure the database connection string is correctly configured.
4. The function updateExpiredBorrows returns a promise, making it easy to integrate with other asynchronous operations.


***


# Email Notification Service


`emailNotificationService.js`
*This service provides functionality to send emails, typically used for notifications such as due date reminders or confirmations. 


