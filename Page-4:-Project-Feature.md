# Project Feature

## Introduction

This wiki page serves as a comprehensive guide to the project feature of our application. It provides an overview of the feature, its functionalities, implementation details, and usage instructions.

## Overview

The project feature enables users to create, view, update, and delete projects within our application. Each project consists of various attributes such as title, description, difficulty level, material requirements, skills needed, group size, and ranging.

## Functionalities

1. **Create Project**: Users can create a new project by providing necessary details including title, description, difficulty, material requirements, skills, group size, and ranging.
   
2. **View All Projects**: Users can view a list of all projects available in the application.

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
