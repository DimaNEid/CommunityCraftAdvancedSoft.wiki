# OpenWeatherMap Temperature API Documentation
### Overview
The Temp function fetches the current temperature of a given city using the OpenWeatherMap API.

-**city weather**:

`GET /tempereture` integrate the user information to the database.



#### Temp Function
Description
The Temp function retrieves the current temperature of a specified city in Celsius units.

#### Usage
This function is accessed by providing the name of the city as a parameter.

#### Parameters
-`city`: The name of the city for which the temperature is to be fetched.

#### Request body
-`city`: the name of the city the user want to fetch its temperature.

#### Responses
Success Response:
Content: The current temperature of the specified `city` in request body in Celsius.

Error Response:
Content: An error message indicating failure to fetch temperature data.



#### Behavior
The Temp function utilizes the `Axios` library to make an HTTP GET request to the OpenWeatherMap API. It retrieves the temperature data and returns it to the calling function.

#### Test

For detailed request formats, example responses, and further documentation, refer to our [Postman Published Documentation]https://documenter.getpostman.com/view/33408997/2sA35JzL5n,

For test code in addition to APIs,see [Postman Documentation -json-](https://schema.getpostman.com/json/collection/v2.1.0/collection.json).