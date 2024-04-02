# Project Feature

## Introduction

This wiki page serves as a comprehensive guide to the project feature of our application. It provides an overview of the feature, its functionalities, implementation details, and usage instructions.

## Overview

The project feature enables users to create, view, update, and delete projects within our application. Each project consists of various attributes such as title, description, difficulty level, material requirements, skills needed, group size, and ranging.

## Functionalities

1. **Create Project**: Users can create a new project by providing necessary details including title, description, difficulty, material requirements, skills, group size, and ranging.
# Project Controller Documentation

This document provides a detailed description of the `project-controller.js` file, which is part of our project. This file contains several functions that interact with the database to perform operations on the `project` table.

## Functions

### 1. createProject(req, res)

This function creates a new project in the database. It takes a request object `req` that contains the project details in `req.body`, and a response object `res`.


[Postman Documentation to Create  a new Project](https://go.postman.co/workspace/Communication-Craft-Workspace%25F0%259F%2591%258B~4030a105-54e3-4e0f-8e55-157609496ca7/documentation/33734127-255e14c2-317f-48d6-98ad-8971b2e433b5?entity=request-ed0b34ed-ec4d-471b-a10d-be0c28377fba)

***

2. **View All Projects**: Users can view a list of all projects available in the application.
### getAllProjects(req, res)  This function retrieves all projects from the database. It takes a request object `req` and a response object `res`.

[GET all Projects](https://bold-water-398647.postman.co/workspace/Communication-Craft-Workspace%25F0%259F%2591%258B~4030a105-54e3-4e0f-8e55-157609496ca7/request/33734127-d97d4744-36bf-4ef9-ac27-330c6d86423a?ctx=documentation)


3. **View Project Details**: Users can view detailed information about a specific project by selecting it from the list.

4. **Update Project**: Users with appropriate permissions can update existing projects by modifying their attributes.

5. **Delete Project**: Users with appropriate permissions can delete projects from the application.

6. **Filter Projects**: Users can filter projects based on difficulty level and other categories such as skills, materials, and group size.

## Implementation Details

The project feature is implemented using Node.js for the backend server and MySQL database for data storage. The backend server handles HTTP requests and responses using Express.js framework, while the database interactions are managed using the `mysql` package.

The project-related endpoints are defined in the backend server with corresponding CRUD operations:

- `POST /api/project/create-project`: Create a new project.
- `GET /api/project/getallprojects`: Retrieve all projects.
- `GET /api/project/get-project-by-id`: Retrieve a specific project by its ID.
- `PUT /api/project/update-project`: Update an existing project.
- `DELETE /api/project/delete-project`: Delete a project.
## Usage Instructions

1. **Creating a Project**: To create a new project, send a POST request to `/projects` endpoint with the necessary project details in the request body.

2. **Viewing Projects**: To view all projects, send a GET request to `/projects` endpoint. To view a specific project, send a GET request to `/projects/:id` endpoint with the project ID.

3. **Updating a Project**: To update an existing project, send a PUT request to `/projects/:id` endpoint with the updated project details in the request body.

4. **Deleting a Project**: To delete a project, send a DELETE request to `/projects/:id` endpoint with the project ID.

5. **Filtering Projects**: To filter projects based on difficulty level or other categories, send a GET request to the corresponding endpoint (e.g., `/projects/difficulty/:difficulty`, `/projects/skills/:skills`).

## Conclusion

The project feature enhances our application by providing users with the ability to manage and organize their projects efficiently. It streamlines project creation, management, and exploration, contributing to a better user experience.




### getProjectByIdNew(req, res)

This function retrieves a project by its ID from the database. It takes a request object `req` that contains the project ID in `req.params.id`, and a response object `res`.

### updateProject(req, res)

This function updates a project in the database. It takes a request object `req` that contains the project ID in `req.params.id` and the new project details in `req.body`, and a response object `res`.

### deleteProjectnew(req, res)

This function deletes a project from the database. It takes a request object `req` that contains the project ID in `req.params.id`, and a response object `res`.

### getProjectsByDifficulty(req, res)

This function retrieves projects by their difficulty from the database. It takes a request object `req` that contains the difficulty in `req.params.difficulty`, and a response object `res`.

### getProjectsByCategory(req, res)

This function retrieves projects by a specified category from the database. It takes a request object `req` that contains the category and value in `req.params`, and a response object `res`.

### display(req, res)

This function retrieves a project by its ID from the database and displays it. It takes a request object `req` that contains the project ID in `req.params.id`, and a response object `res`.

### share(req, res)

This function shares a project on social media. It takes a request object `req` and a response object `res`.

### comment(req, res)

This function adds a comment to a project. It takes a request object `req` that contains the project ID in `req.params.id` and the comment details in `req.body`, and a response object `res`.

### like(req, res)

This function adds a like to a project. It takes a request object `req` that contains the project ID in `req.params.id` and the user ID in `req.body`, and a response object `res`.

### search(req, res)

This function searches for projects in the database. It takes a request object `req` that contains the search query in `req.query.q`, and a response object `res`.

## Postman Testing

(Leave this section for Postman testing)