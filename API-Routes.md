# USER AUTHENTICATION / AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- **Request:** endpoints that require authentication
- **Error Response:** Require authentication

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- **Request:** endpoints that require proper authorization
- **Error Response:** Require proper authorization

  - **Status Code:** 403
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get Current User

Returns the information about the current user that is logged in.

- **Require Authentication:** true
- **Request**

  - **Methods:** `GET`
  - **URL:** `/api/auth/user`
  - **Body:** none

- **Successful Response:** ( If there is a logged in user )
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@gmail.com"
      }
    }
    ```

### Get User by ID

Returns the information about a user by ID.

- **Require Authentication:** false
- **Request**

  - **Method:** `GET`
  - **URL:** `/api/users/<int:id>`
  - **Body:** none

- **Successful Response:** ( If the user with a matching ID exists )

  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@gmail.com",
        "city": "New York",
        "state": "NY",
        "num_images": int: aggregate,
        "num_reviews": int: aggregate,
        "created_at": "2024-10-17 22:45:32",
        "updated_at": "2024-10-17 22:45:32"
      }
    }
    ```


- **Error Response:** Couldn't find a User with specified ID

  - **Status Code:** 404
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "message": "User couldn't be found"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- **Require Authentication:** false
- **Request**

  - **Method:** `POST`
  - **URL:** `/api/auth/login`
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "email": "john.doe@gmail.com",
      "password": "secret password"
    }
    ```

- **Successful Response**

  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@gmail.com"
      }
    }
    ```

- **Error Response:** Invalid credentials

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

- **Error response:** Body validation errors

  - **Status Code:** 400
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "message": "Bad Request", //
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- **Require Authentication:** false
- **Request**

  - **Method:** POST
  - **URL:** /api/auth/signup
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "user_name": "John.Doe97"
      "first_name": "John",
      "last_name": "Doe",
      "email": "john.doe@gmail.com",
      "password": "secret password"
      "role": "customer"
      "phone_number": "973-557-0975"
    }
    ```

- **Successful Response:**

  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "user": {
        "id": 1,
        "user_name": "John.Doe97"
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@gmail.com"
        "role": "customer"
        "phone_number": "973-557-0975"
      }
    }
    ```

- **Error response:** User already exists with the specified email

  - **Status Code:** 500
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```


- **Error response:** Body validation errors

  - **Status Code:** 400
  - **Headers:**
    - **Content-Type:** application/json
  - **Body:**

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "user_name": "Username exist already"
        "email": "Invalid email",
        "first_name": "First Name is required",
        "last_name": "Last Name is required",
        "city": "City is required",
        "state": "State is required"
      }
    }
    ```

## Businesses

### Get all Businesses

Returns all the businesses.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/search
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "businesses": [
        {
          "id": 1,
          "owner_id": 1,
          "address": "123 Disney Lane",
          "city": "San Francisco",
          "state": "California",
          "name": "App Academy",
          "zipcode":"00001",
          "description": "Place where web developers are created",
          "price": "$",
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36",
          "avg_rating": 4.5,
          "hours":{
            "monday_open":"0900",
            "monday_close":"1700",
            "tuesday_open":"0900",
            "tuesday_close":"1630",
            "wednesday_open":"0900",
            "wednesday_close":"1700",
            "thursday_open":"0915",
            "thursday_close":"1700",
            "friday_open":"0900",
            "friday_close":"1745",
            "saturday_open":"1000",
            "saturday_close":"1600",
            "sunday_open":null,
            "sunday_close":null,
          },
          "email":"biz@gmail.com",
          "website":"biz.biz",
          "phone":"1234567890",
          "category":{
            "id":1,
            "name":"Veterinarian",
          },
        }
      ]
    }
    ```
