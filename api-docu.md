

HTTP Method | Route | Description | Auth Required
-- | -- | -- | --
GET | /auth/loginfortytwo/callback | Redirects to the appropriate page based on user existence and JWT attachment. | No
POST | /auth/signup | Creates a new user account and returns the user information. | No
POST | /auth/signin | Signs in a user and returns the user information. | No
GET | /auth/authentication | Checks if the user is authenticated and returns the user's data. | Yes (JWT)
POST | /auth/signout | Signs out the authenticated user. | Yes (JWT)

