made by @idanyadgar 
#
In this tutorial I will explain a little about RESTful APIs and how they work.
Our server in the project will expose a RESTful API to the client-side application and using this API the client will be able to interact with the server.

# Introduction
REST is an idea, not a protocol. It goes well with HTTP although it doesn't have to, and in this tutorial I will present an HTTP implementation of a RESTful API.
It requires a basic understanding of HTTP in order to understand this tutorial.

# Resources
RESTful API is an API that is based on resources. We have different independent resources in our system on which we can perform actions. The actions we can invoke are create, read, update and delete (CRUD).

Each resource is represented using a URI.
For example, `/apartments/3` represents the apartment with the ID of 3.

# Actions
We will send an HTTP request with the URI of a specific resource on which the action is invoked, and we will use one of the following HTTP methods: GET, POST, PUT, DELETE.

GET - fetches the resource from the server.
POST - creates a new resource.
PUT - updates a resource.
DELETE - deletes a resource.

Examples:
```
GET /apartment/5                  -> fetches the apartment with the ID of 5 from the server.
POST /apartments                  -> creates an apartment.
PUT /apartments/7                 -> updates the apartment with the ID of 5.
DELETE /apartments/ 2             -> deletes the apartment with the ID of 5.
```

# Server's Response
REST does not limit us with the format we use to present the data. We can use JSON, XML or any other format. I will use JSON in the examples in this tutorial.

The server should respond according to the request method:
- **GET:** The response is a representation of the wanted resource.
- **POST:** The response should contain the ID of the created resource.
- **PUT:** The response should contain an indication of whether the update was successful.
- **DELETE:** - Same as PUT.

## Response Codes
REST APIs that use HTTP make a big use of HTTP response codes.

For example, if we have apartments with IDs 1,2 and 3:
```
GET /apartments/6       -> 404 Not Found
POST /apartments/       -> 201 Created
PUT / apartments/4      -> 200 OK
DELETE /apartments/5      -> 404 Not Found
DELETE /apartments/1      -> 403 Forbidden (suppose the user can't delete this apartment)
```

Examples of requests and responses:
```
POST /apartments/

{
    "location": "Technion",
    "rooms": 3
}
-----------------------------------------------
201 Created

{
    "apartment-id": 1
}
```
```
GET /apartments/1
-----------------------------------------------
200 OK

{
    "apartment-id": 1,
    "location": "Technion",
    "rooms": 3
}
```
```
PUT /apartments/1

{
    "location": "Tel Aviv"
}
-----------------------------------------------
200 OK
```
```
GET /apartments/1
-----------------------------------------------
200 OK

{
    "apartment-id": 1,
    "location": "Tel Aviv",
    "rooms": 3
}
```
```
DELETE /apartments/1
-----------------------------------------------
200 OK
```
```
GET /apartments/1
-----------------------------------------------
404 Not Found
```

# POST vs. PUT
Sometimes we will use PUT in order to create a new resource and not POST. We will do so when we know the ID of the resource we want to create.

For example, suppose we have users in our system, and `users/idan` is the user with the username "idan".
If we would like to create a new user with the username "adi", we would send a PUT request to "users/adi".
If we sent a POST request to "users/" we wouldn't have control over the username of the created user.

# Filters
We can use the query string in order to pass filters, parameters to the servers.

For example, if we want to fetch all the apartments that have 3 rooms in the Technion:
```
GET /apartments/?rooms=3&location=Technion
-----------------------------------------------------------
200 OK

[
    {
        "apartment-id": 1,
        "rooms": 3,
        "location": "Technion"
    },
    {
        "apartment-id": 5,
        "rooms": 3,
        "location": "Technion"
    }
]
```

# Summary
REST is very flexible and doesn't limit us when we need to choose a format or when we need to implement it. Also, it is very supported and there are many libraries we can use that support it.