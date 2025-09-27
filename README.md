# Cookie Session Auth - Testing with Postman

## How to Test with Postman

### a. Start the Server

Run the following command in your terminal:

```
node app.js
```

The server will start at `http://localhost:3000`.
![alt text](img/image.png)
### b. Register

1. In Postman, create a new `POST` request to:
	- `http://localhost:3000/auth/register`
2. In the request body (raw, JSON), provide:
	```json
	{
	  "username": "admin",
	  "password": "12345"
	}
	```
3. Send the request.
4. **Check in the database**: A new user should be created in MongoDB.
![alt text](img/image1.png)
![alt text](img/image2.png)
![alt text](img/image3.png)
### c. Login

1. In Postman, create a new `POST` request to:
	- `http://localhost:3000/auth/login`
2. In the request body (raw, JSON), provide:
	```json
	{
	  "username": "admin",
	  "password": "12345"
	}
	```
3. Send the request.
4. **Check in the database**: A session should be created in the `sessions` collection.
![alt text](img/image4.png)
![alt text](img/image5.png)
### d. Go to Profile

1. In Postman, create a new `GET` request to:
	- `http://localhost:3000/auth/profile`
2. Make sure to include the session cookie from the login response.
3. Send the request to view the profile data.
![alt text](img/image6.png)

### e. Logout and Check Cookie Deletion

1. In Postman, create a new `GET` request to:
	- `http://localhost:3000/auth/logout`
2. Include the session cookie.
3. Send the request.
4. **Check in the database**: The session should be deleted from the `sessions` collection.
![alt text](img/image7.png)
![alt text](img/image8.png)
---

WRITTEN BY MR. HUYNH NAM
