
# auth API

HTTP Method | Route | Description | Auth Required
-- | -- | -- | --
GET | /auth/loginfortytwo/callback | Redirects to the appropriate page based on user existence and JWT attachment. | No
POST | /auth/signup | Creates a new user account and returns the user information. | No
POST | /auth/signin | Signs in a user and returns the user information. | No
GET | /auth/authentication | Checks if the user is authenticated and returns the user's data. | Yes (JWT)
POST | /auth/signout | Signs out the authenticated user. | Yes (JWT)
GET | /auth/cookies | Checks if the user is authenticated and returns the user's JWT in cookie. | Yes (JWT)

# users API


HTTP Method | Route | Description | Auth Required
-- | -- | -- | --
GET | /users/whoami | Returns the current authenticated user. | Yes (JWT)
POST | /users/test | Logs a message to the console. | No
GET | /users/:id | Get user by ID. | No
GET | /users/intraId/:intraId | Get user by IntraId. | No
GET | /users/nickname/:nickname | Get user by nickname. | No
DELETE | /users/:id | Remove user by ID. | No
PATCH | /users/:id | Update user by ID. | No

# 2FA API
HTTP Method | Route | Description | Auth Required
-- | -- | -- | --
POST | /2fa/register | Generates a 2FA secret and a QR code image. | Yes (JWT)
POST | /2fa/enable | Enables 2FA for the authenticated user. | Yes (JWT)
POST | /2fa/disable | Disables 2FA for the authenticated user. | Yes (JWT)
POST | /2fa/authenticate | Authenticates the user using 2FA. | Yes (PARTIAL JWT)

# Game API

| HTTP Method | Route                 | Description                                      | Auth Required |
|-------------|-----------------------|--------------------------------------------------|---------------|
| GET         | /game/gameStats/my    | Get game statistics for the authenticated user  | Yes (JWT)     |
| GET         | /game/gameStats/id/:userId | Get game statistics for a user by their ID  | Yes (JWT)     |
| GET         | /game/gameStats/leaderBoard | Get the leaderboard of top ranker users  | No            |
|             |                       | based on XP                                      |               |

Explanation:

1. **GET /game/gameStats/my**: Get game statistics for the authenticated user.
   - Description: Retrieves game statistics for the currently authenticated user.
   - Auth Required: Yes (JWT token required for authentication).

2. **GET /game/gameStats/id/:userId**: Get game statistics for a user by their ID.
   - Description: Retrieves game statistics for a specific user based on their user ID.
   - Parameters:
     - `userId`: User's ID to retrieve game statistics for.
   - Auth Required: Yes (JWT token required for authentication).

3. **GET /game/gameStats/leaderBoard**: Get the leaderboard of top ranker users based on XP.
   - Description: Retrieves the leaderboard of top users based on their XP. Returns an array of users with the highest XP values.
   - Auth Required: No authentication required.

Please note that in the `/game/gameStats/my` and `/game/gameStats/id/:userId` endpoints, the user ID and user statistics are returned based on the user's authentication status and provided ID, respectively. In the `/game/gameStats/leaderBoard` endpoint, the leaderboard of users with the highest XP is returned, and no authentication is required for this endpoint.