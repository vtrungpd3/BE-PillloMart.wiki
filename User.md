### db:
     name       : String,
     email      : String,
     password   : String,

     
**url: https://polllimart-keb33.ondigitalocean.app/**

### 1. Create a user
    Route: url/user
    Method: POST
	Body: {
            name       : String, // require
            email      : String, // require
            password   : String, // require
        }
### 2. Get list user
    Route: url/user/s
    Method: POST
    Body: {
        name       : String,
        email      : String,
    }
### 3. Get Detail User
    Route: url/user
    Method: GET
    Header: {
       Authorization: _token
    }
### 4. Update user by id
    Route: url/user
    Method: PUT
        Body: {
            name       : String,
        }
### 5. Delete user
    Route: url/user/:_id
    Method: DELETE
