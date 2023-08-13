
# auth API

| <div style="width: 50px">HTTP Method</div> | <div style="width: 100px">Route</div> | <div style="width: 300px">Description</div> | <div style="width: 100px">Auth Required</div> |
| ----------- | -------------- | ------------------------------- | ------------- |
GET | /auth/loginfortytwo/callback | Redirects to the appropriate page based on user existence and JWT attachment. | No |
POST | /auth/signup | Creates a new user account and returns the user information. | No |
POST | /auth/signin | Signs in a user and returns the user information. | No |
GET | /auth/authentication | Checks if the user is authenticated and returns the user's data. | Yes (JWT) |
POST | /auth/signout | Signs out the authenticated user. | Yes (JWT) |
GET | /auth/cookies | Checks if the user is authenticated and returns the user's JWT in cookie. | Yes (JWT) |

# users API


| <div style="width: 50px">HTTP Method</div> | <div style="width: 100px">Route</div> | <div style="width: 300px">Description</div> | <div style="width: 100px">Auth Required</div> |
| ----------- | -------------- | ------------------------------- | ------------- |
GET | /users/whoami | Returns the current authenticated user. | Yes (JWT) |
POST | /users/test | Logs a message to the console. | No |
GET | /users/:id | Get user by ID. | No
GET | /users/intraId/:intraId | Get user by IntraId. | No
GET | /users/nickname/:nickname | Get user by nickname. | No
DELETE | /users/:id | Remove user by ID. | No
PATCH | /users/:id | Update user by ID. | No

# 2FA API

| <div style="width: 50px">HTTP Method</div> | <div style="width: 100px">Route</div> | <div style="width: 300px">Description</div> | <div style="width: 100px">Auth Required</div> |
| ----------- | -------------- | ------------------------------- | ------------- |
POST | /2fa/register | Generates a 2FA secret and a QR code image. | Yes
POST | /2fa/enable | Enables 2FA for the authenticated user. | Yes
POST | /2fa/disable | Disables 2FA for the authenticated user. | Yes
POST | /2fa/authenticate | Authenticates the user using 2FA. | Yes
