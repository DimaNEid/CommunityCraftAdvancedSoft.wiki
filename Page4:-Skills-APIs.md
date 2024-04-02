# skill APIs

-**Show user skills**:

`GET /showSkills` show the skills of the user who logged in.

-**show user by skill id**:

`GET /showUserBySkill` show the users by skill id (search by skill id).

### show user skills
 fetches a user's full name and the name of a specific skill associated with them.

#### Usage
This function is accessed via a GET request, typically with the user ID and skill ID provided in the request body.

#### Parameters
-`userID`: The unique identifier of the user.
-`skillID`: The unique identifier of the skill.
Method
Method: `GET`
Endpoint: `/showSkill`


#### Response
Success Response:
Code: 200
Content: Object containing the user's `FullName` and the `skill_Name` of the specified skill.

Error Response:
Code: 404
Content: { "error": "User or skill not found" }

Code: 500
Content: { "error": "Internal server error" }

#### Behavior
 retrieves the user's full name and the name of the specified skill by executing an SQL query that joins the user and `skills_user` tables based on the provided user ID and skill ID.

### get user by skill id (search by skill id)
 fetches users' information including `UserID`, `FullName`, `Email`, `and Bio`, who possess a specific skill identified by its skill ID.

#### Usage 
This function is accessed via a GET request, typically with the skill ID provided in the request body.

#### Parameters
-`skillID`: The unique identifier of the skill.


#### Request Body
-`skill_id`: The unique identifier of the skill.

#### Response
Success Response:
Code: 200
Content: Array of objects containing user information (`UserID`, `FullName`, `Email`, `Bio`) who possess the specified skill.

Error Response:
Code: 404
Content: { "error": "Users with the specified skill not found" }

Code: 500
Content: { "error": "Internal server error" }

#### Behavior
executes an SQL query that joins the user and skills_user tables and filters users by the provided skill ID. It retrieves users' information based on the skill they possess.

#### Test
For detailed request formats, example responses, and further documentation, refer to our [Postman Published Documentation]https://documenter.getpostman.com/view/33408997/2sA35JzL5n,

For test code in addition to APIs, see [Postman Documentation -json-](https://schema.getpostman.com/json/collection/v2.1.0/collection.json).