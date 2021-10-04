### db:
     name       : String,
     phone      : String,
     address    : String,

### 1. Create a address
    Route: url/address
    Method: POST
	Body: {
            name       : String, // require
            phone      : String, // require
            address    : String, // require
        }
### 2. Get list address
    Route: url/address/s
    Method: POST
  

### 3. Update address by id
    Route: url/address
    Method: PUT
        Body: {
            id         : String, // require
            name       : String, 
            phone      : String, 
            address    : String,
        }

### 4. Update default address
    Route: url/address/default
    Method: POST
        Body: {
            id         : String, // require
        }


### 5. Delete address
    Route: url/address
    Method: DELETE
    Body: {
        id  : String, // require
    }
