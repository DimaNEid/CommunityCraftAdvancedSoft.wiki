# OpenWeatherMap Temperature API Documentation
### Overview
The Temp function fetches the current temperature of a given city using the OpenWeatherMap API.

#### Temp Function
Description
The Temp function retrieves the current temperature of a specified city in Celsius units.

#### Usage
This function is accessed by providing the name of the city as a parameter.

#### Parameters
-`city`: The name of the city for which the temperature is to be fetched.
Method
Method: Asynchronous function
Endpoint: None (internal function)
#### Responses
Success Response:
Content: The current temperature of the specified city in Celsius.
Error Response:
Content: An error message indicating failure to fetch temperature data.
Implementation Details
#### Behavior
The Temp function utilizes the Axios library to make an HTTP GET request to the OpenWeatherMap API. It retrieves the temperature data and returns it to the calling function.