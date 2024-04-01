# Collaboration Documentation
***
## Overview
***

The collaborations management routes are designed to handle CRUD operations on collaborations within the database. These routes are protected by both _verifyToken_ and _checkLoggedIn _middleware to ensure that only authenticated and authorized users can access them.

## User Operations
* **Create collaborations:**

-URL: POST /api/collaborations 

-Headers: 
 authorization   bearer "Token"

-Body:
> {
>     "status": "START|END|in progress",
>     "time": "8:00am",
>     "users_ids": [
>         1
>     ]
> }

-Response:
{
    "message": "Collaboration craeted successfully"
}

* **Get All Collaborations:**

-URL: GET /api/collaborations

-Headers: 
 authorization    bearer "Token"

-Body: No Body

-Response:
{
    "collaborations": [
        {
            "collaboration_id": 2,
            "status": "START",
            "time": "8:00am"
        }
    ]
}

* **Get Collaborations By ID:**

-URL: GET /api/collaborations/"id"

-Headers: 
 authorization    bearer "Token"

-Body: No Body

-Response:

if You are in this collaboration:-
{
    "collaboration": [
        {
            "collaboration_id": 2,
            "status": "START",
            "time": "8:00am"
        }
    ]
}

if You are not in this collaboration:-
{
    "error": "You are not in this collaboration, id=1"
}

* **Update Collaborations By ID:**

-URL: PATCH /api/collaborations/"id"

-Headers: 
 authorization    bearer "Token"

-Body: Make an update on time or status or bothe   
{
    "time": "10:00am",
    "status": "In progress"
}

-Response: 
{
    "message": "Collaboration updated successfully"
}

* **Withdraw From Collaborations:**

Removes the logged in user from Collaboration by its ID and if its the last user delete Collaboration .
-URL: DELETE /api/collaborations/"id"/withdraw 

-Headers: 
 authorization    bearer "Token"

-Body: No Body

-Response: 
{
    "message": "Withdraw successfully"
}

## Controller Functions
***

