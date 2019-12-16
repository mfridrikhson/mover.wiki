**Login user**
----
  Returns json data about a single user and token.

* **URL**

  /api/autt/login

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
