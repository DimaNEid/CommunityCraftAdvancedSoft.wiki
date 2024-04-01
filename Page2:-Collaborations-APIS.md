# Collaboration Documentation
***
## Overview
***

The collaborations management routes are designed to handle CRUD operations on collaborations within the database. These routes are protected by both > _verifyToken_ and > _checkLoggedIn _middleware to ensure that only authenticated and authorized users can access them.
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
***

