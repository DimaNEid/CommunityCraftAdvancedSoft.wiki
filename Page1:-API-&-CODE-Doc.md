# **Middleware Documentation**


## **Token Verification Middleware**
`verifyToken.js`

This middleware is responsible for verifying the JSON Web Tokens (JWT) attached to the incoming requests. It ensures that the request is authenticated.


### **Usage:**
* Include verifyToken in your route definition to protect endpoints:
 
`const verifyToken = require('..middleware/verifyToken');`

`app.get('/protected-route', verifyToken, (req, res) => {
});`

### Description:
The verifyToken middleware performs the following checks:

* Extracts the token from the Authorization header.
* If a token is not provided, it responds with HTTP 401, indicating that access is denied.
* If a token is present, it attempts to verify the token with the secret key.
* If verification fails, it responds with HTTP 400, indicating an invalid token.
* Upon successful verification, it attaches the decoded user information to req. user and passes control to the next middleware.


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




