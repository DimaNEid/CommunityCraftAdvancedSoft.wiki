# **Middleware Documentation**


## **Token Verification Middleware**
> `verifyToken.js`

This middleware is responsible for verifying the JSON Web Tokens (JWT) attached to the incoming requests. It ensures that the request is authenticated.


**### Usage:**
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

> `checkLoggedIn.js`

This middleware checks whether the user has been authenticated and a user session exists.


### **Usage:**
>`checkLoggedIn.js` 

* This middleware checks whether the user has been authenticated and a user session exists.







