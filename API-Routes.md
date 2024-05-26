## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

-   **Request:** endpoints that require authentication
-   **Error Response:** Require authentication

    -   **Status Code:** 401
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Authentication required"
        }
        ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

-   **Request:** endpoints that require proper authorization
-   **Error Response:** Require proper authorization

    -   **Status Code:** 403
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Forbidden"
        }
        ```

### Get the Current User

Returns the information about the current user that is logged in.

-   **Require Authentication:** true
-   **Request**

    -   **Method**: `GET`
    -   **URL:** `/api/auth/user`
    -   **Body:** none

-   **Successful Response:** If there is a logged in user

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "user": {
                "id": 1,
                "user_name": "frank_lucas_973",
                "first_name": "Frank",
                "last_name": "Lucas",
                "email": "frank.lucas@gmail.com",
                "role": "customer",
                "phone_number": "973-557-0975"
            }
        }
        ```

### Get User by ID

Returns the information about a user by ID.

-   **Require Authentication:** false
-   **Request**

    -   **Method:** `GET`
    -   **URL:** `/api/users/<int:id>`
    -   **Body:** none

-   **Successful Response:** If a user with matching ID exists

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
          "user": {
            "id": 1,
            "user_name": "frank_lucas_973",
            "first_name": "Frank",
            "last_name": "Lucas",
            "email": "frank.lucas@gmail.com",
            "num_images": int: aggregate,
            "num_reviews": int: aggregate,
            "created_at": "2021-11-19 20:39:36",
            "updated_at": "2021-11-19 20:39:36"
          }
        }
        ```

-   **Error Response:** Couldn't find a User with specified ID

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "User couldn't be found"
        }
        ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

-   **Require Authentication:** false
-   **Request**

    -   **Method:** `POST`
    -   **URL:** `/api/auth/login`
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "email": "frank.lucas@gmail.com",
            "password": "secret password"
        }
        ```

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "user": {
                "id": 1,
                "user_name": "frank_lucas_973",
                "first_name": "Frank",
                "last_name": "Lucas",
                "email": "frank.lucas@gmail.com",
                "role": "customer",
                "phone_number": "973-557-0975"
            }
        }
        ```

-   **Error Response:** Invalid credentials

    -   **Status Code:** 401
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Invalid credentials"
        }
        ```

-   **Error response:** Body validation errors

    -   **Status Code:** 400
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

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

-   **Require Authentication:** false
-   **Request**

    -   **Method:** `POST`
    -   **URL:** `/api/auth/signup`
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "user_name": "frank_lucas_973",
            "password": "secret password",
            "first_name": "Frank",
            "last_name": "Lucas",
            "email": "frank.lucas@gmail.com",
            "role": "customer",
            "phone_number": "973-557-0975"
        }
        ```

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "user": {
                "id": 1,
                "user_name": "frank_lucas_973",
                "first_name": "Frank",
                "last_name": "Lucas",
                "email": "frank.lucas@gmail.com",
                "role": "customer",
                "phone_number": "973-557-0975"
            }
        }
        ```

-   **Error response:** User already exists with the specified email

    -   **Status Code:** 500
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "User already exists",
            "errors": {
                "email": "User with that email already exists"
            }
        }
        ```

-   **Error response:** Body validation errors

    -   **Status Code:** 400
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Bad Request",
            "errors": {
                "username": "Username already exist",
                "email": "Invalid email",
                "first_name": "First Name is required",
                "last_name": "Last Name is required",
                "city": "City is required",
                "state": "State is required"
            }
        }
        ```

## COMPANIES

### Get all Companies

Returns all the companies.

-   **Require Authentication:** false
-   **Request**

    -   **Method:** `GET`
    -   **URL:** `/api/search`
    -   **Body:** none

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "companies": [
                {
                    "id": 1,
                    "owner_id": 1,
                    "address": "458 Revere Rd",
                    "city": "Durham",
                    "state": "NC",
                    "name": "Green Light",
                    "zipCode": "27713",
                    "description": "Power Washing Everything",
                    "price": "$$$",
                    "created_at": "2021-11-19 20:39:36",
                    "updated_at": "2021-11-19 20:39:36",
                    "avg_rating": 4.5,
                    "hours": {
                        "monday_open": "0900",
                        "monday_close": "1700",
                        "tuesday_open": "0900",
                        "tuesday_close": "1630",
                        "wednesday_open": "0900",
                        "wednesday_close": "1700",
                        "thursday_open": "0915",
                        "thursday_close": "1700",
                        "friday_open": "0900",
                        "friday_close": "1745",
                        "saturday_open": "1000",
                        "saturday_close": "1600",
                        "sunday_open": null,
                        "sunday_close": null
                    },
                    "email": "green.light@gmail.com",
                    "website": "green_light.con",
                    "phone": "800-458-1450",
                    "category": {
                        "id": 1,
                        "name": "Other"
                    }
                },
                {
                    "id": 2,
                    "owner_id": 4,
                    "address": "102 E Main Rd",
                    "city": "Durham",
                    "state": "NC",
                    "name": "Grey Seal",
                    "zipCode": "27703",
                    "description": "Wielding Metal",
                    "price": "$$$",
                    "created_at": "2021-11-19 20:39:36",
                    "updated_at": "2021-11-19 20:39:36",
                    "avg_rating": 4.5,
                    "hours": {
                        "monday_open": "0900",
                        "monday_close": "1700",
                        "tuesday_open": "0900",
                        "tuesday_close": "1630",
                        "wednesday_open": "0900",
                        "wednesday_close": "1700",
                        "thursday_open": "0915",
                        "thursday_close": "1700",
                        "friday_open": "0900",
                        "friday_close": "1745",
                        "saturday_open": "1000",
                        "saturday_close": "1600",
                        "sunday_open": null,
                        "sunday_close": null
                    },
                    "email": "grey.seal@gmail.com",
                    "website": "grey_seal.com",
                    "phone": "800-458-1450",
                    "category": {
                        "id": 2,
                        "name": "Welding"
                    }
                }
            ]
        }
        ```

### Get all companies owned by the Current User

Returns all the companies owned (created) by the current user.

-   **Require Authentication:** true
-   **Request**

    -   **Method:** `GET`
    -   **URL:** `/api/companies/current`
    -   **Body:** none

-   **Successful Response**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "companies": [
                {
                    "id": 1,
                    "owner_id": 1,
                    "address": "458 Revere Rd",
                    "city": "Durham",
                    "state": "NC",
                    "name": "Green Light",
                    "zipCode": "27713",
                    "description": "Power Washing Everything",
                    "price": "$$$",
                    "created_at": "2021-11-19 20:39:36",
                    "updated_at": "2021-11-19 20:39:36",
                    "avg_rating": 4.5,
                    "hours": {
                        "monday_open": "0900",
                        "monday_close": "1700",
                        "tuesday_open": "0900",
                        "tuesday_close": "1630",
                        "wednesday_open": "0900",
                        "wednesday_close": "1700",
                        "thursday_open": "0915",
                        "thursday_close": "1700",
                        "friday_open": "0900",
                        "friday_close": "1745",
                        "saturday_open": "1000",
                        "saturday_close": "1600",
                        "sunday_open": null,
                        "sunday_close": null
                    },
                    "email": "green.light@gmail.com",
                    "website": "biz.biz",
                    "phone": "800-458-1450",
                    "category": {
                        "id": 1,
                        "name": "Other"
                    }
                }
            ]
        }
        ```

### Get details of a company from an id

Returns the details of a company specified by its id.

-   **Require Authentication:** false
-   **Request**

    -   **Method:** `GET`
    -   **URL:** `/api/companies/<int:id>`
    -   **Body:** none

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "companies": [
                {
                    "id": 1,
                    "owner_id": 1,
                    "address": "458 Revere Rd",
                    "city": "Durham",
                    "state": "NC",
                    "name": "Green Light",
                    "zipCode": "27713",
                    "description": "Power Washing Everything",
                    "price": "$$$",
                    "created_at": "2021-11-19 20:39:36",
                    "updated_at": "2021-11-19 20:39:36",
                    "avg_rating": 4.5,
                    "hours": {
                        "monday_open": "0900",
                        "monday_close": "1700",
                        "tuesday_open": "0900",
                        "tuesday_close": "1630",
                        "wednesday_open": "0900",
                        "wednesday_close": "1700",
                        "thursday_open": "0915",
                        "thursday_close": "1700",
                        "friday_open": "0900",
                        "friday_close": "1745",
                        "saturday_open": "1000",
                        "saturday_close": "1600",
                        "sunday_open": null,
                        "sunday_close": null
                    },
                    "email": "green.light@gmail.com",
                    "website": "biz.biz",
                    "phone": "800-458-1450",
                    "category": {
                        "id": 1,
                        "name": "Other"
                    }
                }
            ]
        }
        ```

-   **Error response:** Couldn't find a company with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Company couldn't be found"
        }
        ```

### Create a Company

Creates and returns a new company.

-   **Require Authentication:** true
-   **Request**

    -   **Method:** `POST`
    -   **URL:** `/api/companies`
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "owner_id": 1,
            "address": "458 Revere Rd",
            "city": "Durham",
            "state": "NC",
            "name": "Green Light",
            "zipCode": "27713",
            "description": "Power Washing Everything",
            "price": "$$$",
            "created_at": "2021-11-19 20:39:36",
            "updated_at": "2021-11-19 20:39:36",
            "avg_rating": 4.5,
            "set_hours": true,
            "hours": {
                "monday_open": "0900",
                "monday_close": "1700",
                "tuesday_open": "0900",
                "tuesday_close": "1630",
                "wednesday_open": "0900",
                "wednesday_close": "1700",
                "thursday_open": "0915",
                "thursday_close": "1700",
                "friday_open": "0900",
                "friday_close": "1745",
                "saturday_open": "1000",
                "saturday_close": "1600",
                "sunday_open": null,
                "sunday_close": null
            },
            "email": "green.light@gmail.com",
            "website": "green_light.com",
            "phone": "800-458-1450",
            "category": 1
        }
        ```

-   **Successful Response:**

    -   **Status Code:** 201
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "id": 1,
            "owner_id": 1,
            "address": "458 Revere Rd",
            "city": "Durham",
            "state": "NC",
            "name": "Green Light",
            "zipCode": "27713",
            "description": "Power Washing Everything",
            "price": "$$$",
            "created_at": "2021-11-19 20:39:36",
            "updated_at": "2021-11-19 20:39:36",
            "avg_rating": 4.5,
            "hours": {
                "monday_open": "0900",
                "monday_close": "1700",
                "tuesday_open": "0900",
                "tuesday_close": "1630",
                "wednesday_open": "0900",
                "wednesday_close": "1700",
                "thursday_open": "0915",
                "thursday_close": "1700",
                "friday_open": "0900",
                "friday_close": "1745",
                "saturday_open": "1000",
                "saturday_close": "1600",
                "sunday_open": null,
                "sunday_close": null
            },
            "email": "green.light@gmail.com",
            "website": "green_light.com",
            "phone": "800-458-1450",
            "category": {
                "id": 1,
                "name": "Other"
            }
        }
        ```

-   **Error Response:** Body validation error

    -   **Status Code:** 400
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Bad Request",
            "errors": {
                "address": "Street address is required",
                "city": "City is required",
                "state": "State is required",
                "zip_code": "Zip Code is required",
                "name": "Name must be less than 50 characters",
                "description": "Description is required and must be between 30-255 chars",
                "hours": "hours are required",
                "email": "Email is required",
                "website": "Website is required",
                "phone": "Phone Number is required",
                "category": "Category is required",
                "company_image": "Company image is required"
            }
        }
        ```

### Add an Image to a company based on the company's id

Create and return a new image for a company specified by id.

-   **Require Authentication:** true
-   **Require proper authorization:** company must belong to the current user
-   **Request**

    -   **Method:** `POST`
    -   **URL:** `/api/companies/<int:id>/images`
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "url": "image url"
        }
        ```

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "id": 1,
            "url": "image url"
        }
        ```

-   **Error response:** Couldn't find a company with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Company couldn't be found"
        }
        ```

### Edit a Company

Updates and returns an existing company.

-   **Require Authentication:** true
-   **Require proper authorization:** company must belong to the current user
-   **Request**

    -   **Method:** `POST`
    -   **URL:** `/api/companies/<int:id>`
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "id": 1,
            "owner_id": 1,
            "address": "458 Revere Rd",
            "city": "Durham",
            "state": "NC",
            "name": "Green Light",
            "zipCode": "27713",
            "description": "Power Washing Everything",
            "price": "$$$",
            "created_at": "2021-11-19 20:39:36",
            "updated_at": "2021-11-19 20:39:36",
            "avg_rating": 4.5,
            "hours": {
                "monday_open": "0900",
                "monday_close": "1700",
                "tuesday_open": "0900",
                "tuesday_close": "1630",
                "wednesday_open": "0900",
                "wednesday_close": "1700",
                "thursday_open": "0915",
                "thursday_close": "1700",
                "friday_open": "0900",
                "friday_close": "1745",
                "saturday_open": "1000",
                "saturday_close": "1600",
                "sunday_open": "10000",
                "sunday_close": "1600"
            },
            "email": "green.light@gmail.com",
            "website": "green_light.com",
            "phone": "800-458-1450",
            "category": {
                "id": 1,
                "name": "Other"
            }
        }
        ```

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "id": 1,
            "owner_id": 1,
            "address": "458 Revere Rd",
            "city": "Durham",
            "state": "NC",
            "name": "Green Light",
            "zipCode": "27713",
            "description": "Power Washing Everything",
            "price": "$$$",
            "created_at": "2021-11-19 20:39:36",
            "updated_at": "2021-11-19 20:39:36",
            "avg_rating": 4.5,
            "hours": {
                "monday_open": "0900",
                "monday_close": "1700",
                "tuesday_open": "0900",
                "tuesday_close": "1630",
                "wednesday_open": "0900",
                "wednesday_close": "1700",
                "thursday_open": "0915",
                "thursday_close": "1700",
                "friday_open": "0900",
                "friday_close": "1745",
                "saturday_open": "1000",
                "saturday_close": "1600",
                "sunday_open": "10000",
                "sunday_close": "1600"
            },
            "email": "green.light@gmail.com",
            "website": "green_light.com",
            "phone": "800-458-1450",
            "category": {
                "id": 1,
                "name": "Other"
            }
        }
        ```

-   **Error Response:** Body validation error

    -   **Status Code:** 400
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
            "errors": {
                "address": "Street address is required",
                "city": "City is required",
                "state": "State is required",
                "zip_code": "Zip Code is required",
                "name": "Name must be less than 50 characters",
                "description": "Description is required and must be between 30-255 chars",
                "hours": "hours are required",
                "email": "Email is required",
                "website": "Website is required",
                "phone": "Phone Number is required",
                "category": "Category is required",
                "company_image": "Company image is required"
            }
        }
        ```

-   **Error response:** Couldn't find a company with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Company couldn't be found"
        }
        ```

### Delete a Company

Deletes an existing company.

-   **Require Authentication:** true
-   **Require proper authorization:** company must belong to the current user
-   **Request**

    -   **Method:** `POST`
    -   **URL:** `/api/companies/<int:id>`
    -   **Body:** none

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Successfully deleted"
        }
        ```

-   **Error response:** Couldn't find a company with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Company couldn't be found"
        }
        ```

## REVIEWS

### Get all Reviews of the Current User

Returns all the reviews written by the current user.

-   **Require Authentication:** true
-   **Request**

    -   **Method:** `GET`
    -   **URL:** `/api/reviews/current`
    -   **Body:** none

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "Reviews": [
                {
                    "id": 1,
                    "user_id": 1,
                    "company_id": 1,
                    "review": "This was an awesome company!",
                    "stars": 5,
                    "created_at": "2021-11-19 20:39:36",
                    "updated_at": "2021-11-19 20:39:36",
                    "User": {
                        "id": 1,
                        "first_name": "Frank",
                        "last_name": "Lucas"
                    },
                    "company": {
                        "id": 11,
                        "owner_id": 1,
                        "city": "Paterson",
                        "state": "NJ",
                        "name": "Quality HVAC Services",
                        "category": {
                            "id": 1,
                            "name": "HVAC"
                        }
                    },
                    "ReviewImages": [
                        {
                            "id": 1,
                            "url": "image url"
                        }
                    ]
                }
            ]
        }
        ```

### Get all Reviews by a company's id

Returns all the reviews that belong to a company specified by id.

-   **Require Authentication:** false
-   **Request**

    -   **Method:** `GET`
    -   **URL:** `/api/companies/<int:id>/reviews`
    -   **Body:** none

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "Reviews": [
                {
                    "id": 1,
                    "userId": 1,
                    "company_id": 1,
                    "review": "This was an awesome company!",
                    "stars": 5,
                    "created_at": "2021-11-19 20:39:36",
                    "updated_at": "2021-11-19 20:39:36",
                    "User": {
                        "id": 1,
                        "first_name": "Frank",
                        "last_name": "Lucas",
                        "num_images": 12,
                        "num_reviews": 5
                    },
                    "Review_images": [
                        {
                            "id": 1,
                            "url": "image url"
                        }
                    ]
                }
            ]
        }
        ```

-   **Error response:** Couldn't find a company with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Company couldn't be found"
        }
        ```

### Create a Review for a company based on the company's id

Create and return a new review for a company specified by id.

-   **Require Authentication:** true
-   Request

    -   **Method:** `POST`
    -   **URL:** `/api/companies/<int:id>/reviews`
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "review": "This was an awesome company!",
            "url": "url",
            "stars": 5
        }
        ```

-   **Successful Response:**

    -   **Status Code:** 201
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "id": 1,
            "userId": 1,
            "company_id": 1,
            "review": "This was an awesome company!",
            "stars": 5,
            "url": "url",
            "created_at": "2021-11-19 20:39:36",
            "updated_at": "2021-11-19 20:39:36"
        }
        ```

-   **Error Response:** Body validation errors

    -   **Status Code:** 400
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
            "errors": {
                "review": "Review text is required and must be between 85-2000 chars",
                "stars": "Stars must be an integer from 1 to 5"
            }
        }
        ```

-   **Error response:** Couldn't find a company with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Company couldn't be found"
        }
        ```

-   **Error response:** Review from the current user already exists for the company

    -   **Status Code:** 500
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "User already has a review for this company"
        }
        ```

### Add an Image to a Review based on the Review's id

Create and return a new image for a review specified by id.

-   **Require Authentication:** true
-   **Require proper authorization:** Review must belong to the current user
-   **Request**

    -   **Method:** `POST`
    -   **URL:** `/api/reviews/<int:id>/images`
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "url": "image url"
        }
        ```

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "id": 1,
            "url": "image url"
        }
        ```

-   **Error response:** Couldn't find a Review with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Review couldn't be found"
        }
        ```

-   **Error response:** Cannot add any more images because there is a maximum of 10
    images per resource

    -   **Status Code:** 403
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Maximum number of images for this resource was reached"
        }
        ```

### Edit a Review

Update and return an existing review.

-   **Require Authentication:** true
-   **Require proper authorization:** Review must belong to the current user
-   **Request**

    -   **Method:** `PUT`
    -   **URL:** `/api/reviews/<int:id>`
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "review": "This was an awesome company!",
            "stars": 5,
            "url": "url"
        }
        ```

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "id": 1,
            "userId": 1,
            "company_id": 1,
            "review": "This was an awesome company!",
            "stars": 5,
            "created_at": "2021-11-19 20:39:36",
            "updated_at": "2021-11-20 10:06:40"
        }
        ```

-   **Error Response:** Body validation errors

    -   **Status Code:** 400
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
            "errors": {
                "review": "Review text is required",
                "stars": "Stars must be an integer from 1 to 5"
            }
        }
        ```

-   **Error response:** Couldn't find a Review with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Review couldn't be found"
        }
        ```

### Delete a Review

Delete an existing review.

-   **Require Authentication:** true
-   **Require proper authorization:** Review must belong to the current user
-   **Request**

    -   **Method:** `DELETE`
    -   **URL:** `/api/reviews/<int:id>`
    -   **Body:** none

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Successfully deleted"
        }
        ```

-   **Error response:** Couldn't find a Review with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Review couldn't be found"
        }
        ```

## IMAGES

### Delete a company Image

Delete an existing image for a company.

-   **Require Authentication:** true
-   **Require proper authorization:** company must belong to the current user
-   **Request**

    -   **Method:** `DELETE`
    -   **URL:** `/api/images/<int:id>`
    -   **Body:** none

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Successfully deleted"
        }
        ```

-   **Error response:** Couldn't find a company Image with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Company Image couldn't be found"
        }
        ```

### Delete a Review Image

Delete an existing image for a Review.

-   **Require Authentication:** true
-   **Require proper authorization:** Review must belong to the current user
-   **Request**

    -   **Method:** `DELETE`
    -   **URL:** `/api/images/<int:id>`
    -   **Body:** none

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Successfully deleted"
        }
        ```

-   **Error response:** Couldn't find a Review Image with the specified id

    -   **Status Code:** 404
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Review Image couldn't be found"
        }
        ```

## Add Query Filters to Get All companies

Return companies filtered by query parameters.

-   **Require Authentication:** false
-   **Request**

    -   **Method:** `GET`
    -   **URL:** `/api/companies`
    -   **Query Parameters**
        -   page: integer, minimum: 1, maximum: 10, default: 1
        -   size: integer, minimum: 1, maximum: 10, default: 10
        -   avg_rating: integer, optional
        -   price: integer, optional
        -   open: boolean, optional
        -   subcategory: string, optional
        -   features: string, optional
    -   **Body:** none

-   **Successful Response:**

    -   **Status Code:** 200
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "companies": [
                {
                    "id": 1,
                    "owner_id": 1,
                    "address": "458 Revere Rd",
                    "city": "Durham",
                    "state": "NC",
                    "name": "Green Light",
                    "zipCode": "27713",
                    "description": "Power Washing Everything",
                    "price": "$$$",
                    "created_at": "2021-11-19 20:39:36",
                    "updated_at": "2021-11-19 20:39:36",
                    "avg_rating": 4.5,
                    "hours": {
                        "monday_open": "0900",
                        "monday_close": "1700",
                        "tuesday_open": "0900",
                        "tuesday_close": "1630",
                        "wednesday_open": "0900",
                        "wednesday_close": "1700",
                        "thursday_open": "0915",
                        "thursday_close": "1700",
                        "friday_open": "0900",
                        "friday_close": "1745",
                        "saturday_open": "1000",
                        "saturday_close": "1600",
                        "sunday_open": null,
                        "sunday_close": null
                    },
                    "email": "green.light@gmail.com",
                    "website": "green_light.com",
                    "phone": "800-458-1450",
                    "category": {
                        "id": 1,
                        "name": "Other"
                    }
                }
            ],
            "page": 1,
            "size": 5
        }
        ```

-   **Error Response:** Query parameter validation errors

    -   **Status Code:** 400
    -   **Headers:**
        -   Content-Type: application/json
    -   **Body:**

        ```json
        {
            "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
            "errors": {
                "page": "Page must be greater than or equal to 1",
                "size": "Size must be greater than or equal to 1"
            }
        }
        ```
