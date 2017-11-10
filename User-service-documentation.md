Register, authenticate and manage users for your App.

| Action                          | Method | URL                   | App auth required | User auth required |
| ------------------------------- | ------ | --------------------- | ----------------- | ------------------ |
| [Create user](#create-user)     | POST   | `/users`              | Yes               | No                 |
| [Auth user](#authenticate-user) | POST   | `/users/authenticate` | Yes               | No                 |
| [Get user](#get-user)           | GET    | `/users/{:userId}`    | Yes               | No                 |
| [Update user](#update-user)     | PUT    | `/apps/{:userId}`     | Yes               | Yes                |
| [Delete user](#delete-user)     | DELETE | `/apps/{:userId}`     | Yes               | Yes                |

### Create user

- Call: POST `/users`
- Registers a new user 
- App Authentication is required
- User ID and User e-mail cannot be taken

#### Request body

| Property             | Type      | Mandatory |
| -------------------- | --------- | --------- |
| `userId`             | String    | true      |
| `userPasswordHash`   | String    | true      |
| `userEmail`          | String    | true      |
| `userEmailSecondary` | String    | true      |
| `userFirstName`      | String    | false     |
| `userLastName`       | String    | false     |
| `userGender`         | String    | false     |
| `userRole`           | String    | false     |
| `userAddress`        | String    | false     |
| `userCity`           | String    | false     |
| `userZip`            | String    | false     |
| `userCountry`        | String    | false     |
| `userBirthday`       | timestamp | false     |

### Authenticate user

- Call: POST `/users/authenticate`
- App Authentication required
- Returns a User Authentication Token

#### Request body

| Property                | Type   | Mandatory |
| ----------------------- | ------ | --------- |
| `appId`                 | String | true      |
| `appSecret`             | String | true      |

### Get user

- Call: GET `/users/{userId}`
- App Authentication required
- Returns a registered user

### Update user

- Call: PUT `/users/{userId}`
- App Authentication required
- User Authentication required

#### Required headers for User Authentication

```json
{
  "X-Auth-User-Id": "1234",
  "X-Auth-User-Token": "12345689"
}
```

#### Request body

| Property             | Type      | Mandatory |
| -------------------- | --------- | --------- |
| `userId`             | String    | false     |
| `userPasswordHash`   | String    | false     |
| `userEmail`          | String    | false     |
| `userEmailSecondary` | String    | false     |
| `userFirstName`      | String    | false     |
| `userLastName`       | String    | false     |
| `userGender`         | String    | false     |
| `userRole`           | String    | false     |
| `userAddress`        | String    | false     |
| `userCity`           | String    | false     |
| `userZip`            | String    | false     |
| `userCountry`        | String    | false     |
| `userBirthday`       | timestamp | false     |

### Delete application

- Call: DELETE `/users/{userId}`
- App Authentication required
- User Authentication required
- Deletes target authenticated user
