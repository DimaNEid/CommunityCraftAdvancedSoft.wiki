# **Welcome to the Community Craft Advanced Software Wiki!**


![](https://github.com/DimaNEid/CommunityCraftAdvancedSoft/blob/main/_d3f8b3d3-8fee-4626-a185-b9079189a532.jpeg?raw=true)

***


## **Introduction**
Welcome to the documentation wiki for CommunityCraftAdvancedSoft! This is a comprehensive guide for developers looking to understand and work with this Node.js application.

***


## **Getting Started** > 
## Prerequisites
Before you begin, ensure you have the following installed:
* Node.js (v14.x or later)
* npm (which comes with Node.js)
* A MySQL database

## Installation
1. Clone the repository from GitHub.
2. Navigate to the project directory and run npm install to install dependencies.
3. Set up your environment variables by copying the .envExample to .env and filling in the necessary details.
4. Run npm start to start the application with nodemon.


***

## **Application Structure** > 
## Overview
The application follows a modular structure, with different functionalities encapsulated in specific directories and files:

* **controllers**: Contains logic for handling requests.
* ** database**: Where the database configuration and models are defined.
* **middlewares**: Code that runs between receiving the request and handling it in the controller.
* **routes**: Defines the application's routes and their corresponding handlers.
* **schedulers**: Contains scheduled jobs that run at predefined times.
* **config**: Contains static declarations for parameters.

## Dependencies
* _**bcrypt**_: A library to help you hash passwords. In this project, bcrypt is used for securely storing user passwords. Before saving a user's password to the database, it is hashed, making it secure even if the database is compromised.

* _**body-parser**_:Middleware that parses incoming request bodies before your handlers, available under the req.body property. It is particularly pivotal in this application for parsing JSON payloads and URL-encoded data.

* _**connect-session-sequelize**_: A SQL session store using Sequelize. It is used to store session data in your Sequelize database, ensuring that session information is persistent across server restarts and distributed deployment.

* _**cors**_: Package for providing a Connect/Express middleware that can be used to enable Cross-Origin Resource Sharing (CORS) with various options. It allows you to specify which domains can access your API for cross-origin requests, enhancing security while allowing API consumption from authorized origins.

* _**dotenv**_: A zero-dependency module that loads environment variables from a .env file into process.env. This project uses dotenv for managing and accessing environment-specific variables in the application's configuration, such as database credentials and secret keys.

* _**express**_: A fast, unopinionated, minimalist web framework for Node.js. It is used as the backbone of the application, providing robust routing and the ability to handle HTTP requests and responses with ease.

* _**express-session**_: Simple session middleware for Express. This project uses it to create session cookies for tracking user sessions, a crucial part of the authentication flow.

* _**jsonwebtoken**_: An implementation of JSON Web Tokens. This module is used in the project to create and verify tokens, which are used for securing routes and verifying that the request is made by an authenticated user.

* _**MySQL**_: A Node.js driver for MySQL. It is used to connect to your MySQL database from your Node.js application and execute queries.

* _**node-cron**_:A task scheduler in pure JavaScript for Node.js based on cron syntax. In this application, node-cron is used to schedule routine tasks (such as sending out email notifications) at specified times.

* _**nodemailer**_: A module for Node.js applications to allow easy email sending. The application uses nodemailer to automate sending emails for account verification, password resets, or any other email-based interactions.

* _**nodemon**_: A utility that will monitor for any changes in your source and automatically restart your server. It's used during development to avoid manually restarting the Node.js server after each change.

* _**passport**_: An authentication middleware for Node.js. Extremely flexible and modular, passport can be unobtrusively dropped into any Express-based web application. It is used for handling user authentication in this application.

* _**passport-local**_: A Passport strategy for authenticating with a username and password. This module allows you to set up local authentication within the application.

* _**sequelize**_: A promise-based Node.js ORM for Postgres, MySQL, MariaDB, SQLite, and Microsoft SQL Server. It supports transactions, relations, eager and lazy loading, read replication and more. This project uses Sequelize to handle all database operations in an abstracted way, allowing for easier maintenance and scaling.


## Environment Variables
The .env file contains environment-specific variables needed for the application to run properly. This includes database credentials, secret keys for JWT, mail server configurations, etc.


## Running the Application
### Scripts
* **start**: Uses nodemon to run app.js for development, automatically restarting the server upon file changes.
* **test**: APIs, methods, req, res, and all other functionalities were tested using POSTAMN.

## **Contributing** > 
Thank you for your interest in contributing to CommunityCraftAdvancedSoft! To maintain the quality and consistency of our codebase, please follow these guidelines.

### Setup
Start by forking the repository and cloning your fork.
Check out the main branch for the latest stable version.

### Coding Standards
* **Layered Architecture**: Ensure that your contributions respect the layered architecture of the application, keeping a clear separation between models, views, and controllers.
* **RESTful APIs**: When writing controllers for our REST API, ensure that endpoints are stateless and resources are properly named.
* **Code Formatting**: Use consistent formatting in line with the existing code, including indentation, spacing, and bracket placement.
* **Naming Conventions**: Use clear and descriptive names for functions, variables, classes, and other elements.
* **Comments and Documentation**: Comment your code where necessary, explaining the 'why' behind complex logic. Update the README and other documentation as needed.


### Authentication and Authorization
Given the critical role of security, create a dedicated section for Authentication and Authorization. This should include:

* **Token-based Authentication**: Document how tokens are generated, how they should be used in API requests, and any libraries or frameworks used (e.g., JWT, Passport).
* **Authorization**: Explain how the system determines what authenticated users are allowed to do, any roles or permissions setup, and how these are enforced in your application.

***
[You can check The whole documentation of the Project ](https://bold-water-398647.postman.co/workspace/4030a105-54e3-4e0f-8e55-157609496ca7)
![](https://images.pexels.com/photos/301703/pexels-photo-301703.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=2)
<footer style="background-color: #f8f9fa; padding: 20px; text-align: center;">
    <p>Created by Rayhan Shhadeh, Dima Eid, Sema Hodali, Noor Alhuda Hamayel </p>

    <p>You Could find the whole project API's Documentation on [[https://bold-water-398647.postman.co/workspace/4030a105-54e3-4e0f-8e55-157609496ca7|Here]]

<p></p>


<img src="https://images.pexels.com/photos/301703/pexels-photo-301703.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=2" alt="Footer Image" style="width: 10px; height: 10px;">

</footer>

***
## **License**
**Licensed under ISC**: Permission to use, copy, modify, and distribute in any medium without fee. The project is provided "as is" without warranty. Copyright notice and license must be included in all copies.





 





