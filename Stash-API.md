# Stash REST API

## Configuration

Stash Backend requires Java 8 or higher and PostgreSQL server to run. In the following configuration file (`config.yml`) we can specify some of the credentials of the Stash Backend Application.

```yml
db_host: postgres
db_port: 5678
db_user: postgres
db_password: 1234
is_app_reg_open: true
```


## 1. App service

Create and manage apps within Stash Backend. Each app will be represented with its own schema in Postgres.

| Action                       | Method | URL                    | Auth? | Mandatory fields                                     |
| ---------------------- | --------- | ----------------- | ------ | ---------------------------------------- |
| Create application    | POST      | /apps                | No     | `app_id`, `app_secret`, `master_email` |
| Auth application       | POST      | /apps/:id/auth | No    |  `app_id`, `app_secret`                         |
| Get application         | GET        | /apps/:id          | Yes    |  `app_id`                                              |
| Delete application    | DELETE   | /apps/:id          | Yes    |  `app_id`                                              |

## 2. User service

The simplest way to register and authenticate users.

| Action        | Method | URL    | Mandatory fields                               |
| --------------| ------ | ------ | ------------------------------------------ |
| Create a user | POST   | apps/:id/users | `user_name`, `user_email`, `user_password` |
| Update a user | PUT    | apps/:id/users | `user_id`, `app_secret` or `user_token`    |
| Delete a user | DELETE | apps/:id/users | `user_id`, `app_secret` or `user_token`    |

- Create user
- Get (public / private data?)
- Update user
- Delete user
- Login user
- Logout user

## 3. Documents / objects service

The simplest way to store and retreive data.

- POST Json objects
- Get by ID, tags (app auth required if private)
- Delete (app auth required)
- PUT (app auth required)
- Access keys (write access: owners, read: whitelisting/backlisting) - implement a simple way

## 4. Files

- POST / GET files
- Access keys

## X. Catalog service (collections, data, )

| Action            | Method | URL                  | Mandatory fields                            |
| ----------------- | ------ | -------------------- | --------------------------------------- |
| Create collection | POST   | apps/:id/collections | `app_secret`, `collection_id`, `fields` |
| Delete collection | DELETE | apps/:id/collections | `app_secret`, `collection_id`           |

## User service artefacts / Artefact service

- Collection service
- Create user artefact ?
- Update user artefact ?
- Delte user artefact ?

