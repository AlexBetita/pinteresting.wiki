## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## PROFILE
### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/profile
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email" : "demolition@yahoo.com",
	  "first_name" : "Demolition",
	  "last_name" : "demo",
	  "username" : "demolition",
	  "pronouns" : "he/him", // default empty
	  "about" : "demo user",
	  "website" : "https://demolition.io",
	  "age" : 24,
	  "profile_visits" : 40,
	  "gender" : "male",
	  "language" : "english",
	  "country" : "United States",
	  "deactivated" : false,
	  "profile_pic" : "http://demolition.png//"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information. If user is deactivated, sets the deactivated to false.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "demolition@yahoo.com",
      "password": "demo"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email" : "demolition@yahoo.com",
	  "first_name" : "Demolition",
	  "last_name" : "demo",
	  "username" : "demolition",
	  "pronouns" : "he/him", // default empty
	  "about" : "demo user",
	  "website" : "https://demolition.io",
	  "age" : 24,
	  "profile_visits" : 40,
	  "gender" : "male",
	  "language" : "english",
	  "country" : "United States",
	  "deactivated" : false,
	  "profile_pic" : "http://demolition.png//",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information and moves them to the next setup phase.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "demolition@yahoo.com",
      "password": "demo",
	  "age":24 // max 120 age
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "first_name": "Demolition",
	  "username" : "demolition",
      "email": "john.smith@gmail.com",
	  "age":24,
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
		"age": "Invalid age number"
      }
    }
    ```

### Sign Up User Details

Finishes up the current users signup process, once finshed redirects the user to the home page and returns
all of the users information.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/users/signup-details
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "gender" : "male",
	  "language" : "english",
	  "country" : "United States",
	  "topics" : ["Art", "NBA", "Vehciles", "Anime", "Men's Fashion"] // at least 5
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email" : "demolition@yahoo.com",
	  "first_name" : "Demolition",
	  "last_name" : "", // default empty
	  "username" : "demolition",
	  "pronouns" : "", // default empty
	  "about" : "demo user",
	  "website" : "https://demolition.io",
	  "age" : 24,
	  "profile_visits" : 0,
	  "gender" : "male",
	  "language" : "english",
	  "country" : "United States",
	  "deactivated" : false,
	  "profile_pic" : "",
      "token": ""
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "gender": "Invalid gender",
		"language": "Invalid language",
		"country": "Invalid country",
		"topics": "Invalid topics",
      }
    }
    ```

### Edit current Users public profile

Edit the current users public profile once edited returns the
current users information.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/users/edit-profile
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "first_name" : "Demo",
	  "last_name" : "lition", // default empty
	  "username" : "demo!!",
	  "pronouns" : "he/him", // default empty
	  "about" : "demo user",
	  "profile_pic" : "https://demo.png",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email" : "demolition@yahoo.com",
	  "first_name" : "Demo",
	  "last_name" : "lition",
	  "username" : "demo!!",
	  "pronouns" : "he/him",
	  "about" : "demo user",
	  "website" : "https://demolition.io",
	  "age" : 24,
	  "profile_visits" : 0,
	  "gender" : "male",
	  "language" : "english",
	  "country" : "United States",
	  "deactivated" : false,
	  "profile_pic" : "https://demo.png",
      "token": ""
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "first_name": "Invalid first name",
		"last_name": "Invalid last name",
		"about": "Invalid about me",
		"pronouns": "Invalid pronouns",
		"website": "Invalid website",
		"username": "Invalid username",
      }
    }
    ```

### Edit current Users personal information

Edit the current users personal information once finished
return the current users information.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/users/personal-information
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "gender" : "male",
	  "country" : "United Kingdom",
	  "language" : "korean",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email" : "demolition@yahoo.com",
	  "first_name" : "Demolition",
	  "last_name" : "", // default empty
	  "username" : "demolition",
	  "pronouns" : "", // default empty
	  "about" : "demo user",
	  "website" : "https://demolition.io",
	  "age" : 24,
	  "profile_visits" : 0,
	  "gender" : "male",
	  "language" : "korean",
	  "country" : "United Kingdom",
	  "deactivated" : false,
	  "profile_pic" : "",
      "token": ""
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "gender": "Invalid gender",
		"country": "Invalid country",
		"language": "Invalid language",
      }
    }
    ```

### Edit current Users account settings

Edit the current users account settings once finished
return the current users information.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/users/account-settings
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "email" : "newdemo@yahoo.com"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email" : "newdemo@yahoo.com",
	  "first_name" : "Demolition",
	  "last_name" : "", // default empty
	  "username" : "demolition",
	  "pronouns" : "", // default empty
	  "about" : "demo user",
	  "website" : "https://demolition.io",
	  "age" : 24,
	  "profile_visits" : 0,
	  "gender" : "male",
	  "language" : "korean",
	  "country" : "United Kingdom",
	  "deactivated" : false,
	  "profile_pic" : "",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email"
      }
    }
    ```

### Deactivate current user

Logs out a current user,
deactivate their account
and returns successful message.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/users/deactivate
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body

    ```json
    {
      "message": "Successfully deactivated"
    }

* Error Response
  * Users's account has already been deactivated
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Account has already been deactivated"
    }
    ```

### Log Out a User

Logs out a current user and returns successful message.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/users/logout
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body

    ```json
    {
      "message": "Successfully logged out"
    }

* Error Response
  * No current user logged in
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "No user currently logged in"
    }
    ```

### Delete current users Account

Completely remove all of the current users account and
logs them out.

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/users/delete
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body

    ```json
    {
      "message": "Successfully deleted"
    }

* Error Response
  * User does not exist
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User does not exist"
    }
    ```
