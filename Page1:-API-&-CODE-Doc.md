# **Middleware Documentation**


## **Token Verification Middleware**
`verifyToken.js`

This middleware is responsible for verifying the JSON Web Tokens (JWT) attached to the incoming requests. It ensures that the request is authenticated.


### Usage:
Include verifyToken in your route definition to protect endpoints:
 
`const verifyToken = require('path_to_middleware/verifyToken');
app.get('/protected-route', verifyToken, (req, res) => {
});`
