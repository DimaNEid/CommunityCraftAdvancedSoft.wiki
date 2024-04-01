# Collaboration Documentation
***
## Overview


The collaborations management routes are designed to handle CRUD operations on collaborations within the database. These routes are protected by both `verifyToken` and `checkLoggedIn` middleware to ensure that only authenticated and authorized users can access them.
***


## User Operations
1.  **Create collaborations:**

* URL: POST /api/collaborations 

* Headers:
> Key: authorization
> Value: bearer {token}


* Body:
 `{`
     `"status": "START|END|in progress",`
     `"time": "8:00am",`
    `"users_ids": [`
         `1`
     `]`
 `}`

* Response:
`{`
    `"message": "Collaboration craeted successfully"`
`}`

2.  **Get All Collaborations for the logged in user:**

* URL: GET /api/collaborations

* Headers:
> Key: authorization
> Value: bearer {token}


* Body: No Body

* Response:
`{`
    `"collaborations": [`
        `{`
            `"collaboration_id": 2,`
            `"status": "START",`
            `"time": "8:00am"`
        `}`
    `]`
`}`

3.  **Get Collaborations By ID:**
* URL: GET /api/collaborations/"id"

* Headers:
> Key: authorization
> Value: bearer {token}


* Body: No Body

* Response:

if You are in this collaboration:-
`{`
    `"collaboration": [`
        `{`
            `"collaboration_id": 2,`
            `"status": "START",`
            `"time": "8:00am"`
        `}`
    `]`
`}`

if You are not in this collaboration:-
`{`
    `"error": "You are not in this collaboration, id=1"`
`}`

4.  **Update Collaborations By ID:**

* URL: PATCH /api/collaborations/"id"

* Headers:
> Key: authorization
> Value: bearer {token}

* Body: Make an update for the sent attributes  
`{`
    `"time": "10:00am",`
    `"status": "In progress"`
`}`

* Response: 
`{`
    `"message": "Collaboration updated successfully"`
`}`

5.  **Withdraw From Collaborations:**

Removes the logged in user from Collaboration by its ID and if its the last user delete Collaboration .
* URL: DELETE /api/collaborations/"id"/withdraw 

* Headers:
> Key: authorization
> Value: bearer {token}


* Body: No Body

* Response: 
`{`
    `"message": "Withdraw successfully"`
`}`

***


## Controller Functions

### ` createCollaboration(req, res)`
Creates a new Collaboration entry in the database.

#### Parameters
* `collaboration_id`: Unique identifier for the collaboration.
* `user_id`: Unique identifier for the collaborations_users.
* `status`: Status is START OR END OR in progress.
* `time`: Time of start OR end collaboration.
* `users_ids`: The ids for users in this collaboration.

#### Behavior
It create a new collaboration of the time and status in collaborations table then retrieve the new collaboration_id to create collaborations_users entries for the users_ids to link the collaboration to multiple users.

### ` getLoggedInUserCollaborations(req, res)`
Get All Collaborations for the logged in user

#### Parameters
* `collaboration_id`: Unique identifier for the collaboration.

#### Behavior
It gets the logged in user id to fetch all collaborations_users entries for that user id, then retrieve all the collaborations that this user is part of.


### ` getLoggedInUserCollaborationById(req, res)`
Returns the attributes for this collaboration by collaboration_id

#### URL Parameters
* `collaboration_id`: Unique identifier for the collaboration.

#### Behavior
It gets the logged in user id to fetch the collaboration_user entry for that user id and collaboration id, then it checks if the user is part of that collaboration to retrieve the collaboration data


### ` updateLoggedInUserCollaborationById`
 Update the sent attributes  

#### URL Parameters
* `collaboration_id`: Unique identifier for the collaboration.

#### Body Parameters
* `time`: Time of start OR end collaboration.
* `status`: Status is START OR END OR in progress.

#### Behavior
It gets the logged in user id to fetch the collaboration_user entry for that user id and collaboration id, then it checks if the user is part of that collaboration to partially update the collaboration data respect to the body params

### ` withdrawFromCollaboration(req, res) `
Removes the logged in user from Collaboration by its ID and if its the last user delete Collaboration .

#### URL Parameters
* `collaboration_id`: Unique identifier for the collaboration.

#### Behavior
It gets the logged in user id to checks if the user is part of that collaboration then delete the collaboration_user entry for that user id and collaboration id, then it checks if its the last user collaboration to delete the collaboration entry itself
## Notes

Ensure all Collaborations are correctly mounted in the main application file, and the database connection is properly configured. Error handling is implemented in all controller functions to return appropriate HTTP status codes and messages upon failures.

***
## Test:

[Postman Published API Documentation Link for Collaborations:](https://bold-water-398647.postman.co/workspace/Communication-Craft-Workspace%25F0%259F%2591%258B~4030a105-54e3-4e0f-8e55-157609496ca7/documentation/33788326-00245129-7d3e-4ae8-882c-0f64cde1d716)



