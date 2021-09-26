### 1. Login
    Route: url/login
    Method: POST
	Body: {
            email      : String, // require
            password   : String, // require
        }

### 2. Register
    Route: url/register
    Method: POST
	Body: {
            name       : String, // require (minLength: 6)
            email      : String, // require
            password   : String, // require
        }