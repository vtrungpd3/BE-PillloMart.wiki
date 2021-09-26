### db:
     name       : String,
     email      : String,
     password   : String,
     avatar     : String

     
**url: https://polllimart-keb33.ondigitalocean.app/**

### 1. Get Detail User
    Route: url/user/:id
    Method: GET
    Header: {
       Authorization: _token
    }

### 2. Update user by id
    Route: url/user/:id
    Method: PUT
        Body: {
            name       : String,
            avatar     : String
        }

