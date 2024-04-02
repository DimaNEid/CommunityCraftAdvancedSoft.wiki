# sharingController.js Documentation

## Overview
The `sharingController.js` module is responsible for handling CRUD operations related to project profiles within our application. It interacts with the `Project` model and provides endpoints for creating, retrieving, updating, and deleting project profiles.

## Dependencies
- `bcrypt`: Used for hashing passwords.
- `jsonwebtoken`: Utilized for generating JWT tokens for authentication.
- `Project`: The Mongoose model representing a project profile.

## API Endpoints

### Create a New Project Profile
- **POST** `/api/profiles`
- **Body**: 
  - `title`: String
  - `description`: String
  - `difficulty`: String
  - `materialId`: ObjectId
  - `skills`: Array
  - `groupSize`: Number
  - `ranging`: String
- **Success Response**: `201 Created`
- **Error Response**: `500 Internal Server Error`

<!-- Space for Postman Testing Documentation -->

### Get All Project Profiles
- **GET** `/api/profiles`
- **Success Response**: `200 OK`
- **Error Response**: `500 Internal Server Error`

<!-- Space for Postman Testing Documentation -->

### Get a Single Project Profile by ID
- **GET** `/api/profiles/:id`
- **URL Params**: `id=[ObjectId]`
- **Success Response**: `200 OK`
- **Error Response**: `404 Not Found`, `500 Internal Server Error`

<!-- Space for Postman Testing Documentation -->

### Update a Project Profile
- **PUT** `/api/profiles/:id`
- **URL Params**: `id=[ObjectId]`
- **Body**: Same as Create endpoint
- **Success Response**: `200 OK`
- **Error Response**: `404 Not Found`, `500 Internal Server Error`

<!-- Space for Postman Testing Documentation -->

### Delete a Project Profile
- **DELETE** `/api/profiles/:id`
- **URL Params**: `id=[ObjectId]`
- **Success Response**: `200 OK`
- **Error Response**: `404 Not Found`, `500 Internal Server Error`

<!-- Space for Postman Testing Documentation -->

## Models
### Project
- `title`: String
- `description`: String
- `difficulty`: String
- `materialId`: ObjectId
- `skills`: [String]
- `groupSize`: Number
- `ranging`: String

## Error Handling
All endpoints return a `500 Internal Server Error` in case of server issues. Specific endpoints may also return a `404 Not Found` if the requested profile does not exist.

## Contribution
To contribute to this controller, please follow the project's contribution guidelines.

# new
[link](CommunityCraftAdvancedSoft/controllers /project-controller.js)