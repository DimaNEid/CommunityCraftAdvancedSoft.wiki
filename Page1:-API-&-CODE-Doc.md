# Middleware Documentation 


## **Token Verification Middleware>**

`verifyToken.js` middleware is responsible for verifying the JSON Web Tokens (JWT) attached to the incoming requests. It ensures that the request is authenticated.

### **Usage:**
* Include verifyToken in your route definition to protect endpoints:
 
`const verifyToken = require('..middleware/verifyToken');`

`app.get('/protected-route', verifyToken, (req, res) => {
});`

### Description:
* The verifyToken middleware performs the following checks:
1. Extracts the token from the Authorization header.
2. If a token is not provided, it responds with HTTP 401, indicating that access is denied.
3. If a token is present, it attempts to verify the token with the secret key.
4. If verification fails, it responds with HTTP 400, indicating an invalid token.
5. Upon successful verification, it attaches the decoded user information to req. user and passes control to the next middleware.


***

## **User Session Check Middleware>**

`checkLoggedIn.js`middleware checks whether the user has been authenticated and a user session exists.

### **Usage:**
`checkLoggedIn.js` 

* Include checkLoggedIn in your route definition to verify user session:

`const checkLoggedIn = require('..middleware/checkLoggedIn');`
`app.post('/user-action', checkLoggedIn, (req, res) => { });`


### **Description:**
* The `checkLoggedIn` middleware performs the following:
1. Checks for the presence of `req.user`, which should be set by previous authentication middleware.
2. If req.user is not set, it responds with HTTP 401, prompting the user to log in.
3. If the check passes, it proceeds to the next middleware.


***

# Scheduler Tasks 

## Expired Borrow Records scheduler> 

`cronJobs.js` script contains a scheduled task to update borrow records that have expired.

### **Description:**
* The scheduled task performs these steps:

1. Executes an SQL statement to mark borrow records as expired where the end date is in the past and not already marked expired.
2. Upon successful update, it retrieves and returns the IDs of the updated borrow records.
3. Make sure the database connection string is correctly configured.
4. The function updateExpiredBorrows returns a promise, making it easy to integrate with other asynchronous operations.


***


## Email Notification Service


`emailNotificationService.js` service provides functionality to send emails, typically used for notifications such as due date reminders or confirmations. 

### **Usage:**
* The email notification service performs these actions:

1. Configures a transport mechanism with nodemailer using credentials from the environment/config file.
2. Defines the sendEmail function that takes recipient details and email content to send emails.
3. Uses a promise to handle the asynchronous operation of sending an email.

* Call sendEmail with the recipient's email, subject, and text content:
`const sendEmail = require('schedulers/emailNotificationService');`
`sendEmail('user@example.com', 'Subject', 'Hello, this is a test email.').then(() => {
  console.log('Email sent successfully');
}).catch(error => {
  console.error('Error sending email:', error);
});`

**Notes**:
1. Ensure that the email service, user, and password are correctly set in the configuration file.
2. Handle the promise returned by sendEmail to catch any errors during the email sending process.


***

# Resource Routes and Controllers

## Routes Overview

The resource management routes are designed to handle CRUD operations on material resources within the database. These routes are protected by both `verifyToken` and `checkLoggedIn` middleware to ensure that only authenticated and authorized users can access them.

### User Operations

- **Show All Resources**:  
  `GET /show` - Retrieves all resources available to the user.

- **Search for Resource by Name**:  
  `GET /search` - Searches for a resource based on the material name.

### Admin Operations

- **Create a New Resource**:  
  `POST /EnterResource` - Allows an admin to enter a new resource into the system. The admin is only allowed to do that.

- **Get Resource by ID**:  
  `GET /:ResourceID` - Retrieves a specific resource by its ID, and it's recorded details.

- **Update Resource**:  
  `PUT /` - Updates an existing resource's details.
If the resource exists, it performs an update operation with the new data provided in the request. It is designed to handle partial updates as well, where only certain fields may be provided for update.

- **Delete Resource**:  
  `DELETE /:id` - Removes a resource from the system by its ID.
When an admin needs to remove a resource from the system, the `deleteRes` function carries out this task. It confirms the presence of the resource by the provided `MaterialID`. Upon successful validation, it deletes the resource from the database. It manages dependencies carefully—if the resource is part of any active borrows or bookings, it either prevents deletion or handles the necessary clean-up.

- **Get All Resources**:  
  `GET /` - Admin endpoint to retrieve all resources.

## Controller Functions

### `createRes(req, res)`
Creates a new resource entry in the database.
The `createRes` controller function first ensures that the MaterialID does not already exist in the database to avoid duplicate entries. After validation, it inserts the new material details into the `material` table. It includes comprehensive error checking and returns meaningful status messages for success and failure cases, ensuring that the admin receives clear feedback about the operation's outcome.

#### Parameters
- `MaterialID`: Unique identifier for the material.
- `MaterialName`: Name of the material.
- `Price`: Cost of the material.
- `Quantity`: Available stock quantity.
- `Available`: Availability status of the material.

#### Behavior
Checks if the `MaterialID` already exists in the database to prevent duplicates. If it is unique, the new resource is inserted.

### `getRes(req, res)`
Fetches a resource's details from the database based on the given `ResourceID`.

#### URL Parameters
- `ResourceID`: The ID of the resource to retrieve.

#### Behavior
Returns the resource details if found, otherwise returns a 404 error.

### `updateRes(req, res)`
Updates the details of an existing resource.

#### Body Parameters
- `resourceId`: ID of the resource to update.
- `MaterialName`: New name of the material.
- `Price`: Updated price.
- `Quantity`: Updated quantity.
- `Available`: Updated availability status.

#### Behavior
Checks if the resource exists before attempting an update. If it exists, the resource details are updated.

### `deleteRes(req, res)`
Deletes a resource entry based on the given ID.

#### URL Parameters
- `id`: The ID of the resource to delete.

#### Behavior
Performs a check to ensure the resource exists before deletion. If it exists, the resource is deleted from the database.

### `getAllRes(req, res)`
Retrieves all resources from the database.

#### Behavior
Returns all resources if available, otherwise returns a 404 error if no resources are found.

### `showRes(req, res)`
Similar to `getAllRes`, but intended for user access. It lists all available resources.

### `searchMaterialByName(req, res)`
Searches for materials by name using a given query parameter.

#### Query Parameters
- `name`: The name of the material to search for.

#### Behavior
Performs a case-insensitive search in the database for materials matching the provided name.

## Notes

Ensure all routes are correctly mounted in the main application file, and the database connection is properly configured. Error handling is implemented in all controller functions to return appropriate HTTP status codes and messages upon failures.


## Test:
[Postman Published API Documentation Link for Resources: ](https://documenter.getpostman.com/view/32899036/2sA35BbjDh)

[Resources.postman_collection](https://schema.getpostman.com/json/collection/v2.1.0/collection.json)


***

# Booking Management API

## Overview
The Booking Management API facilitates users to book resources like materials, manage existing bookings, and view all bookings. Authentication via JSON Web Token (JWT) is required for all endpoints.

---

## API Endpoints

### Book a Resource

- **Endpoint**: `POST /`
  
  **Authorization**: JWT required.

  **Description**: This endpoint allows a user to book a resource by specifying the material ID.
 allows a user to initiate a booking for a material. The `bookRes` function validates the provided material ID, checks against the inventory for availability, and, if available, creates a booking record while decrementing the available inventory. It handles edge cases, such as booking non-existent or unavailable materials, by providing meaningful feedback to the user.

  **Body Parameters**:

  - `MaterialID`: Integer (required) - The ID of the material to book.

  **Responses**:

  ```plaintext
  - Success: 200 OK - Returns a booking confirmation with the booking ID.
  - Error: 400 Bad Request - MaterialID is missing or invalid.
  - Error: 500 Internal Server Error - Server-side error during the booking process.

## Delete a Booking

**Endpoint:** `DELETE /:bookID`

**Authorization:** JWT required.

**Description:** This endpoint allows a user to delete their booking by providing the booking ID.
`deleteBooking` function validates the ownership of the booking ID passed through the URL. It ensures that the user requesting the cancellation is the one who made the booking. If the criteria are met, the booking is canceled, and the material is made available again.

**URL Parameters:**
- `bookID`: Integer (required) - The unique identifier for the booking.

### Responses
- **Success**: `200 OK` - Returns a confirmation of deletion.
- **Error**: `404 Not Found` - Booking ID not found or user does not have permission to delete.
- **Error**: `500 Internal Server Error` - Server-side error during the deletion process.

## List All Bookings

**Endpoint:** `GET /`

**Authorization:** JWT required.

**Description:** Retrieve all bookings made by the user.
The `showAllBookings` function retrieves all bookings from the database. It is typically protected to ensure only authorized users such as admins can view all bookings. It formats the results into a user-friendly structure, potentially paginating the results for better manageability.

### Responses
- **Success**: `200 OK` - Returns an array of all booking records.
- **Error**: `404 Not Found` - No bookings found.
- **Error**: `500 Internal Server Error` - Server-side error during the retrieval of bookings.

---

## Test:
For detailed request formats, example responses, and further documentation, refer to our [Postman Published Documentation](https://documenter.getpostman.com/view/32899036/2sA35BbPS3). For test code in addition to APIs, see [Postman Documentation -json-](https://schema.getpostman.com/json/collection/v2.1.0/collection.json).


***


## Create a Borrow

**Endpoint:** `POST /borrow`

**Authorization:** JWT required.

**Description:** This endpoint allows a user to create a borrow record for a material.
 The `createBorrow` function within the controller first validates the user’s request to ensure that a `MaterialID` is present and correct. It then initiates a database transaction to maintain data consistency throughout the borrowing process. It checks the material's availability and price. If the material is available, it calculates the borrowing cost, updates the material's quantity, and creates a borrow record. The function carefully manages the transaction, ensuring that either all database operations succeed, or the transaction is rolled back without side effects.

**Body Parameters:**
- `MaterialID`: Integer (required) - The ID of the material to borrow.

### Responses
- **Success**: `201 Created` - Borrow created successfully.
- **Error**: `404 Not Found` - Material not found or not available.
- **Error**: `500 Internal Server Error` - Server-side error during the borrow creation process or transaction.

---

## Test:
For detailed request formats, example responses, and further documentation, refer to our [Postman Published Documentation](https://documenter.getpostman.com/view/32899036/2sA35Bbjbm). For test code in addition to APIs, see [Postman Documentation -json-](https://schema.getpostman.com/json/collection/v2.1.0/collection.json).


***

## Retrieve Resource

**Endpoint:** `POST /return`

**Authorization:** JWT required.

**Description:** This endpoint allows admins to process the return of a borrowed item.
The `retBorrow` function validates the borrow_id and checks whether the borrowed item is due for return. The function executes a series of database operations that not only update the `Borrow` record but also adjust the inventory accordingly. It ensures that all operations are atomic and either all succeed or none, maintaining data integrity.

### Request Body

- `borrow_id`: Integer (required) - The ID of the borrow to process return.

### Responses
- **Success**: `200 OK` - Item successfully returned and inventory updated.
- **Error**: `400 Bad Request` - Process can't be done, borrow is not expired or item already returned.
- **Error**: `404 Not Found` - Borrow ID does not exist.
- **Error**: `500 Internal Server Error` - Error during transaction or updating records.

## Delete Borrow Record

**Endpoint:** `DELETE /borrow`

**Authorization:** JWT required.

**Description:** Allows admins to delete a borrow record that is expired and returned.

### Request Body

- `borrow_id`: Integer (required) - The ID of the borrow record to delete.

### Responses
- **Success**: `200 OK` - Borrow record successfully deleted.
- **Error**: `400 Bad Request` - Cannot delete borrow record. It must be expired and returned.
- **Error**: `404 Not Found` - Borrow ID does not exist.
- **Error**: `500 Internal Server Error` - Error during transaction or deleting record.

---

## Test:
For detailed request formats, example responses, and further documentation, refer to our [Postman Published Documentation](https://documenter.getpostman.com/view/32899036/2sA35Bc4Yi). For test code in addition to APIs, see [Postman Documentation -json-](https://schema.getpostman.com/json/collection/v2.1.0/collection.json).
