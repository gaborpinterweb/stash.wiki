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

### Authenticate application

- Call: POST `/apps/authenticate`
- Returns an App Authentication Token
- Use this token alongside with your `appId` to authenticate your App calls

#### Required headers for App authenticaton

```json
{
  "X-Auth-App-Id": "12345",
  "X-Auth-App-Token": "123456789"
}
```

#### Request body

| Property                | Type   | Mandatory |
| ----------------------- | ------ | --------- |
| `appId`                 | String | true      |
| `appSecret`             | String | true      |

### Get application

- Call: GET `/apps`
- App Authentication required
- Returns authenticated app object

### Delete application

- Call: DELETE `/apps`
- App Authentication required
- Deletes authenticated app
