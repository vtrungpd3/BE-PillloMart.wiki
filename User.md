### db:
     name       : String,
     email      : String,
     password   : String,

     
**url: https://pilllomart.herokuapp.com/api**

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
### 3. Get user detail
    Route: url/user/:_id
    Method: GET 
### 4. Update user by id
    Route: url/user/:_id
    Method: PUT
        Body: {
            name       : String,
        }
### 5. Delete user
    Route: url/user/:_id
    Method: DELETE
