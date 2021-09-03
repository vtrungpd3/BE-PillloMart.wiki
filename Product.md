### db:
     name       : String,
     avatar     : String,
     price      : Number,
     category   : String, // default: 'canada',   Enum: ['canada', 'usa', 'japan']
     type       : String, // default: 'cotton',   Enum: ['cotton', 'rubber']
     
**url: https://pilllomart.herokuapp.com/api**

### 1. Create a product
    Route: url/product
    Method: POST
	Body: {
            name       : String, // require
            avatar     : String, // require
            price      : Number, // require
            category   : String, 
            type       : String, 
        }
### 2. Get list products
    Route: url/product/s
    Method: POST
    Body: {
        name       : String,
        category   : String,
        type       : String,
        pageInfo   : {
           pageIndex: 1
        }
    }
### 3. Get product detail
    Route: url/product/:_id
    Method: GET 
### 4. Update product by id
    Route: url/product/:_id
    Method: PUT
        Body: {
            name       : String,
            avatar     : String,
            price      : Number,
            category   : String,
            type       : String,
        }
### 5. Delete product
    Route: url/product/:_id
    Method: DELETE
