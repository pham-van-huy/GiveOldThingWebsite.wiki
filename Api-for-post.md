**Show Post**
----
  Returns json data about a single user.

* **URL**

  /api/posts/:id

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

**Create Post**
----
  Create post
* **URL**

  /api/posts/create

* **Method:**

  `POST`
  
*  **URL Params**


* **Data Params**

  * Header:
````
Authorization: Bearer eyJhbGciOiJSUzUxMiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MzkwODExMDksImlhdCI6MTUzODgyMTkwOSwic3ViIjoiMCJ9.NE6DSCK-fa-KcB_wlWtEkOU7RH1lnIYjikqV8uzXiJ1T0op3tJLrRBvI1ffmZJ5fx0Y9J7n82BFNvqYNZKdCAlEU_REY5qcpWaPTOTXc0CF0meR8R-UfNGZTVsLRASqNMtOpHFMdpOPfA-34MYX1BrZYo3N6Yl6nYELdefg_CE_SH5NQLzZAaDjf-aagWxDYFNe-X1lS_mDNuFb2Iz0tMFJ_ZogimAPgh1bF25YWWYV5GD4UfbdGGVVZgp1-jeG8YtlBphfrpjW2zrIZQRUT7zyhstTRSLzubR0Xfvda9O7Biaefz42DbLJfvf1tE1Rs9w8ina0RxXljfocHjx6P5Q 
````
  * Body:
````
[{"key":"Title","value":"title 1","description":"","type":"text","enabled":true},{"key":"Description","value":"description1 ","description":"","type":"text","enabled":true},{"key":"Images[]","value":{"0":{}},"description":"","type":"file","enabled":true},{"key":"Images[]","value":{"0":{}},"description":"","type":"file","enabled":true},{"key":"CategoryId","value":"1","description":"","type":"text","enabled":true},{"key":"Contact","value":"0166199222","description":"","type":"text","enabled":true},{"key":"UserId","value":"1","description":"","type":"text","enabled":true}]
````
* **Success Response:**

````
{
    "success": true,
    "data": {
        "ID": 1,
        "CreatedAt": "2018-10-06T20:53:07.977199616+07:00",
        "UpdatedAt": "2018-10-06T20:53:07.977199616+07:00",
        "DeletedAt": null,
        "Title": "title 1",
        "UserId": 1,
        "User": {
            "ID": 0,
            "CreatedAt": "0001-01-01T00:00:00Z",
            "UpdatedAt": "0001-01-01T00:00:00Z",
            "DeletedAt": null,
            "Name": "",
            "Username": "",
            "Email": "",
            "Password": "",
            "Birthday": "0001-01-01T00:00:00Z",
            "Avatar": "",
            "Address": "",
            "Lat": 0,
            "Lng": 0
        },
        "Category": {
            "ID": 0,
            "CreatedAt": "0001-01-01T00:00:00Z",
            "UpdatedAt": "0001-01-01T00:00:00Z",
            "DeletedAt": null,
            "Name": "",
            "Description": "",
            "Image": {
                "ID": 0,
                "CreatedAt": "0001-01-01T00:00:00Z",
                "UpdatedAt": "0001-01-01T00:00:00Z",
                "DeletedAt": null,
                "OwnerId": 0,
                "OwnerType": "",
                "Name": "",
                "Description": "",
                "Link": ""
            }
        },
        "CategoryId": 1,
        "Description": "description1 ",
        "Contact": "0166199222",
        "Lat": 0,
        "Lng": 0
    }
}
````
 
* **Error Response:**

````
401 Authen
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