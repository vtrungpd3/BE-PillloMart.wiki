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
  

### 3. Update addressby id
    Route: url/address
    Method: PUT
        Body: {
            id         : String, // require
            name       : String, 
            phone      : String, 
            address    : String,
        }
### 5. Delete product
    Route: url/product
    Method: DELETE
    Body: {
        id  : String, // require
    }
