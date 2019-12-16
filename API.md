**Login user**
----
  Returns json data about a single user and token.

* **URL**

  /api/auth/login

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  { user }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ user, token }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Incorrect email." }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Passwords do not match." }`
----

**Register user**
----
  Returns json data about a single user and token.

* **URL**

  /api/auth/register

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  { user }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ user, token }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "User with such email exists." }`


----

**Update user**
----
  Returns json data about a single user.

* **URL**

  /api/users/:id

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**
 
   `id = [integer]`

* **Data Params**

  { user, token }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ user}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`

----

**Update driver**
----
  Returns json data about a single driver.

* **URL**

  /api/drivers/:id

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**
 
   `id = [integer]`

* **Data Params**

  { driver, token }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ driver }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`

----

**Create order**
----
  Returns json data about a single order.

* **URL**

  /api/orders

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  { order, token }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ order }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`

----

**Get vehicle by driver id**
----
  Returns json data about a single vehicle.

* **URL**

  /api/vehicles/driver/:driverId

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `driverId = [integer]`

* **Data Params**

  { token }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ vehicle }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`

----

**Add vehicle**
----
  Returns json data about a single vehicle.

* **URL**

  /api/vehicles

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  { vehicle, token }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ vehicle }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`

----

**Get all vehicle types**
----
  Returns json data about a all vehicle types.

* **URL**

  /api/vehicle-types

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  { token }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{[ vehicleType ]}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`

----

**Get image by id**
----
  Returns a single image.

* **URL**

  /api/images/:id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id = [integer]`

* **Data Params**

  { token }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ image }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`

----

**Add image**
----
  Returns a single image.

* **URL**

  /api/images

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  { image, token }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ image }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Unauthorized." }`
