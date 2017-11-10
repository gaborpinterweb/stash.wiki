## 1. App service

Create and manage apps within Stash Backend. Each app will be represented with its own schema in Postgres.

| Action                                    | Method | URL        | App auth required |
| ----------------------------------------- | ------ | ---------- | ----------------- |
| [Create application](#create-application) | POST   | /apps      | No                |
| Auth application                          | POST   | /apps/auth | No                |  
| Get application                           | GET    | /apps      | Yes               |  
| Delete application                        | DELETE | /apps      | Yes               |                                              |

### Create application

- Call: POST `/apps`
- Creates a Stash Backend app
- This endpoint can be closed within the configuration file

#### Request body

| Property          | Type   | Mandatory |
| ----------------- | ------ | --------- |
| `app_id`          | String | true      |
| `app_secret`      | String | true      |
| `master_email`    | String | true      |
| `app_name`        | String | false     |
| `app_description` | String | false     |
