# user APIs
## signup
auth.js
 
-**Login**:

`POST /signup` integrate the user information to the database.

-**Signup**:

`POST /login` authenticate if the username and password is correct for login.

-**Logout**:

`POST /logout` invalidate the token of the user by using blackList middleware.

-**show user profile**:

`GET /profile` show the all user profile information except the password.

-**show all users profile**:

`GET /allProfiles` show the other user profile information.

-**Update user Bio**:

`PUT /updateBio` update user Bio information (update profile).

-**Update user password**:

`PUT /updatePass` update user pass (required valid token for authentication) with encryption.

-**Update username**:

`PUT /updateUsername` update username.

-**add skills to user**:

`POST /addSkill` add skill to user to user_skill table.

## controller functions (auth.js)

### signup
insert all user information to user table in the database

#### request body
-`username`: unique name.
-`password': for security.
-`FullName`:  user full name.
-`Bio: user interests.
-`Location: user location (important for collaborations).
-`Birthdate`: user birthdate.
-`Gender`: user gender.
-`Phone` :user phone number.
-`socialLinks: user social social accounts links.

#### Behavior
checks the `username` provided in request body, if it unique username allow to insert the user information to the database, and encrypt the password before insert it in database for more security.

#### Responses
Success Response:
Code: 200
Content: { "message": "User registered successfully" }
Error Response:
Code: 400
Content: { "error": "Username already exists" }
Code: 500
Content: { "error": "Internal server error" }

### Login
user login with authentication

#### Request body
-`username`: user username.
-`password`: user password.

#### Behavior
checks the username and password provided by request body, if it exist in database and correct allow the user to login and generate new valid JWT token for the new user (by using `verifyToken` middleware) and send it by response to the user with user id
####Responses
Success Response:
Code: 200
Content: { "message": "Login successful", "token": "<JWT_token>" }
Error Responses:
Code: 401
Content: { "message": "User not found" } (if the username does not exist)
Content: { "message": "Invalid username or password" } (if the password is incorrect)
Code: 500
Content: { "message": "Internal server error" } (for internal server errors)

### Logout
log out the user and prevent the user to do actions.

#### Request body
-`valid JWT token`: for authentication.


#### Behavior
logout api invalidate the user JWT token by `blackList` middleware, so the user can not do any user action like update password, add skills and so on.

#### Responses
Success Response:
Code: 200
Content: { "message": "Logout successful" }
Error Response:
Code: 400
Content: { "message": "Token not provided" }

### update user bio
update the user bio information

#### Request body
-`Bio`: the user interest and other information about the user.
-`valid JWT token`: for authentication and attached to user id who want to update his/her bio.

#### Behavior
check the JWT token (by verifyToken middleware), if it is valid update the user bio in database with the value provided in request body as JSON (string).

#### Responses
Success Response:
Code: 200
Content: { "message": "User bio updated successfully" }
Error Response:
Code: 500
Content: { "message": "Token revoked. Please log in again" }

### update user password
update the user bio information

#### Request body
-`new password`: the new user password.
-`valid JWT token`: for authentication and attached to user id who want to update his/her profile password.

#### Behavior
check the JWT token (by verifyToken middleware), if it is valid update the user password in database after encrypt it by (bcrypt) with the value provided in request body as JSON (string).

### Responses
Success Response:
Code: 200
Content: { "message": "Password updated successfully" }
Error Response:
Code: 500
Content: { "message": "Token revoked. Please log in again" }

###update user username
update the user username to new unique one 

#### Request body
-`new username`: the user new username (should be unique).
-`valid JWT token`: for authentication and attached to user id who want to update his/her username.

#### Behavior
check the JWT token (by verifyToken middleware), if it is valid  and the username provided in request body is unique ,update the user username  in database with the value provided in request body as JSON (string).

#### Response 
Success Response:
Code: 200
Content: { "message": "Username updated successfully" }
Error Response:
Code: 500
Content: { "message": "Token revoked. Please log in again" }

### Add skill
add new skill to skills_user table with skill id and attached to user id (as foreign key).

#### Request body
-`skill name`: the name of skill which user want to add.
-`valid JWT token`: for authentication.

#### Behavior
checks the JWT token provided, if it valid add skill to user according to JWT token provided to skills_user table which have the user id as foreign key. 

#### Responses
Success Response:
Code: 200
Content: { "message": "Skill added successfully" }
Error Response:
Code: 500
Content: { "error": "Internal server error" } (for internal server errors)
Content: { "error": "Failed to add skill" } (if the skill addition fails)


### Show user profile
show the user all profile information

#### Request body
-`valid JWT token`: for authentication.

#### Behavior 
show the all user profile information except the password. 

#### Responses
Success Response:
Code: 200
Content: Object containing the user profile information
Error Response:
Code: 404
Content: { "message": "User not found" }
Code: 500
Content: { "message": "Token revoked. Please log in again" }

### Show all users profile
show the all other users profile information

#### Request body
-`valid JWT token`: for authentication.

#### Behavior 
show the all other user profiles information except the password. 

#### Responses
Success Response:
Code: 200
Content: Array of user profiles
Error Response:
Code: 500
Content: { "message": "Token revoked. Please log in again" }

## Test

For detailed request formats, example responses, and further documentation, refer to our [Postman Published Documentation]https://web.postman.co/workspace/My-Workspace~0aff89a8-a3e3-4a76-8ecf-3adb60c9b1b5/collection/33408997-2c750fc1-cf3b-4bad-af34-f40e08c1119d?action=share&source=copy-link&creator=33408997,

see [Postman Documentation -json-](https://schema.getpostman.com/json/collection/v2.1.0/collection.json).







