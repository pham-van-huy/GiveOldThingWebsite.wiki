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

  * Header:
````
Authorization: Bearer eyJhbGciOiJSUzUxMiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MzkwODExMDksImlhdCI6MTUzODgyMTkwOSwic3ViIjoiMCJ9.NE6DSCK-fa-KcB_wlWtEkOU7RH1lnIYjikqV8uzXiJ1T0op3tJLrRBvI1ffmZJ5fx0Y9J7n82BFNvqYNZKdCAlEU_REY5qcpWaPTOTXc0CF0meR8R-UfNGZTVsLRASqNMtOpHFMdpOPfA-34MYX1BrZYo3N6Yl6nYELdefg_CE_SH5NQLzZAaDjf-aagWxDYFNe-X1lS_mDNuFb2Iz0tMFJ_ZogimAPgh1bF25YWWYV5GD4UfbdGGVVZgp1-jeG8YtlBphfrpjW2zrIZQRUT7zyhstTRSLzubR0Xfvda9O7Biaefz42DbLJfvf1tE1Rs9w8ina0RxXljfocHjx6P5Q 
````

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