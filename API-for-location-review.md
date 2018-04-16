details the API for the following struct for location review:

### the struct

    {
    id: obectID,
    street name: string,
    city: string,
    geoLocation:{
           latitude: real,
           longitude: real
                },
    rated characteristics: 
        {
             parking: real,
             publicTransport: real,
             noise: real,
             commercialServices: real,
             upkeep: real,
             general rating: real
         },
    voters: [objectID, objectID], //lets us know there number 
                                  //add will block more then one review per user
    usersRevies: [
          {
                    _createdBy: ObjectID,
                    review: string
          }
        ]
    }

## API
### Add street to review table
    POST /review
### Add review
    PUT /review/city/street/userID
### Get review for street
    GET /reviews/city/street
### Edit rated review
    PATCH /reviews/city/street/userID