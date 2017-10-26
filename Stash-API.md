## Table of contents

1. [App service](#1-app-service)
2. [User service](#2-user-service)
3. [Documents service](#3-documents-service)
4. [Files service](#4-files-service)

## 1. App service

Create and manage apps within Stash Backend. Each app will be represented with its own schema in Postgres.

| Action                       | Method | URL                    | Auth? | Mandatory fields                                     |
| ---------------------- | --------- | ----------------- | ------ | ---------------------------------------- |
| [Create application](#create-application)    | POST      | /apps                | No     | `app_id`, `app_secret`, `master_email` |
| Auth application       | POST      | /apps/:id/auth | No    |  `app_id`, `app_secret`                         |
| Get application         | GET        | /apps/:id          | Yes    |  `app_id`                                              |
| Delete application    | DELETE   | /apps/:id          | Yes    |  `app_id`                                              |

### Create application

#### Request body

| Property          | Type   | Mandatory |
| ----------------- | ------ | --------- |
| `app_id`          | String | true      |
| `app_secret`      | String | true      |
| `master_email`    | String | true      |
| `app_name`        | String | false     |
| `app_description` | String | false     |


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

## 3. Documents service

The simplest way to store and retreive data.

- POST Json objects
- Get by ID, tags (app auth required if private)
- Delete (app auth required)
- PUT (app auth required)
- Access keys (write access: owners, read: whitelisting/backlisting) - implement a simple way

## 4. Files service

- POST / GET files
- Access keys

