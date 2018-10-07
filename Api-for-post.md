**Show Post**
----
  Returns json data about a single user.

* **URL**

  /posts/:id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

````

````
 
* **Error Response:**

````

````

* **Sample Call:**

  ```go
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```