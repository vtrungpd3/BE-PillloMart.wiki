### db Cart:
     userId   : String,
     quantity : Number,
     amount   : Number,
     type     : String, // default: "cart",  Enum: ['cart', 'order']
     

### db CartItems:
     productId : String,
     cartId    : String,
     amount    : Number,
     quantity  : Number,


**url: https://pilllomart.herokuapp.com/api**

### 1. Create a cart
    Route: url/cart
    Method: POST
	Body: {
            productId: String, // require
            quantity: Number, // require,  default: 1
        }
### 2. Get list cart
    Route: url/cart/s
    Method: GET
   
### 3. Get cart detail (chưa xong)
    Route: url/cart/:_id
    Method: GET 

### 4. Update cart by id
    Route: url/cart/:_id
    Method: PUT
        Body: {
            quantity: Number,
        }

### 5. Delete cart
    Route: url/cart/:_id
    Method: DELETE
