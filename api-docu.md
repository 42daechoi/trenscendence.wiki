
# auth API

HTTP Method | Route | Description | Auth Required
-- | -- | -- | --
GET | /auth/loginfortytwo/callback | Redirects to the appropriate page based on user existence and JWT attachment. | No
POST | /auth/signup | Creates a new user account and returns the user information. | No
POST | /auth/signin | Signs in a user and returns the user information. | No
GET | /auth/authentication | Checks if the user is authenticated and returns the user's data. | Yes (JWT)
POST | /auth/signout | Signs out the authenticated user. | Yes (Partial JWT)
GET | /auth/cookies | Checks if the user is authenticated and returns the user's JWT in cookie. | Yes (JWT)

# users API

| HTTP Method | Route                  | Description                                        | Auth Required |
|-------------|------------------------|----------------------------------------------------|---------------|
| GET         | /users/whoami          | Returns the current authenticated user.            | Yes (JWT)     |
| POST        | /users/test            | Logs a message to the console.                    | No            |
| GET         | /users/:id             | Get user by ID.                                   | No            |
| GET         | /users/intraId/:intraId | Get user by IntraId.                              | No            |
| GET         | /users/nickname/:nickname | Get user by nickname.                           | No            |
| DELETE      | /users/:id             | Remove user by ID.                                | No            |
| PATCH       | /users/:id             | Update user by ID.                                | No            |
| PATCH       | /users/friends/add/:id | Add a friend for the authenticated user.          | Yes (JWT)     |
| PATCH       | /users/friends/remove/:id | Remove a friend for the authenticated user.     | Yes (JWT)     |
| GET         | /users/friends/list    | Get the list of friends for the authenticated user. | Yes (JWT)  |
| PATCH       | /users/blocks/add/:id  | Add a blocked user for the authenticated user.     | Yes (JWT)     |
| PATCH       | /users/blocks/remove/:id | Remove a blocked user for the authenticated user. | Yes (JWT)     |
| GET         | /users/blocks/list     | Get the list of blocked users for the authenticated user. | Yes (JWT) |

Explanation:

1. **GET /users/whoami**: Returns the current authenticated user.
   - Description: Retrieves the current authenticated user's information.
   - Auth Required: Yes (JWT token required for authentication).

2. **POST /users/test**: Logs a message to the console.
   - Description: A test endpoint that logs a message to the console.
   - Auth Required: No authentication required.

3. **GET /users/:id**: Get user by ID.
   - Description: Retrieves user information based on the provided user ID.
   - Parameters:
     - `id`: User's ID.
   - Auth Required: No authentication required.

4. **GET /users/intraId/:intraId**: Get user by IntraId.
   - Description: Retrieves user information based on the provided IntraId.
   - Parameters:
     - `intraId`: User's IntraId.
   - Auth Required: No authentication required.

5. **GET /users/nickname/:nickname**: Get user by nickname.
   - Description: Retrieves user information based on the provided nickname.
   - Parameters:
     - `nickname`: User's nickname.
   - Auth Required: No authentication required.

6. **DELETE /users/:id**: Remove user by ID.
   - Description: Removes a user based on the provided user ID.
   - Parameters:
     - `id`: User's ID.
   - Auth Required: No authentication required.

7. **PATCH /users/:id**: Update user by ID.
   - Description: Updates a user's information based on the provided user ID and request body.
   - Parameters:
     - `id`: User's ID.
   - Auth Required: No authentication required.

8. **PATCH /users/friends/add/:id**: Add a friend for the authenticated user.
   - Description: Adds a friend for the currently authenticated user.
   - Parameters:
     - `id`: ID of the friend to be added.
   - Auth Required: Yes (JWT token required for authentication).

9. **PATCH /users/friends/remove/:id**: Remove a friend for the authenticated user.
   - Description: Removes a friend for the currently authenticated user.
   - Parameters:
     - `id`: ID of the friend to be removed.
   - Auth Required: Yes (JWT token required for authentication).

10. **GET /users/friends/list**: Get the list of friends for the authenticated user.
    - Description: Retrieves the list of friends for the currently authenticated user.
    - Auth Required: Yes (JWT token required for authentication).

11. **PATCH /users/blocks/add/:id**: Add a blocked user for the authenticated user.
    - Description: Adds a blocked user for the currently authenticated user.
    - Parameters:
      - `id`: ID of the user to be blocked.
    - Auth Required: Yes (JWT token required for authentication).

12. **PATCH /users/blocks/remove/:id**: Remove a blocked user for the authenticated user.
    - Description: Removes a blocked user for the currently authenticated user.
    - Parameters:
      - `id`: ID of the user to be unblocked.
    - Auth Required: Yes (JWT token required for authentication).

13. **GET /users/blocks/list**: Get the list of blocked users for the authenticated user.
    - Description: Retrieves the list of blocked users for the currently authenticated user.
    - Auth Required: Yes (JWT token required for authentication).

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