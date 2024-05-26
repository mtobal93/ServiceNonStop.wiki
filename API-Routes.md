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

- **Successful Response:** ( if the user with a matching ID exists )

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
      "email": "john.smith@gmail.com",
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