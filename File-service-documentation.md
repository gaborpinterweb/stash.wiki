Upload and download files to and from Stash Backend.

| Action                          | Method | URL                                   | App auth req | User auth req |
| ------------------------------- | ------ | ------------------------------------- | ------------ | ------------- |
| [Upload file](#upload-file)     | POST   | `/files`                              | Yes          | No            |
| [Download file](#download-file) | GET    | `/files/{fileName}?ownerId={ownerId}` | Yes          | No            |
| [Delete file](#delete-file)     | DELETE | `/files/{fileName}?ownerId={ownerId}` | Yes          | Yes           |

### Upload file

- Call: POST `/files` 
- App Authentication is required
- Authenticated User ID and ownerId have to match if ownerId is provided

#### Request body (multipart-form)

| Property  | Type | Mandatory |
| --------- | ---- | --------- |
| `file`    | file | true      |
| `ownerId` | text | false     |

### Download file

- Call: GET `/files/{fileName}?ownerId={ownerId}`
- App Authentication required
- Authenticated User ID and owner ID have to match if owner ID is provided

### Delete file

- Call: GET `/files/{fileName}?ownerId={ownerId}`
- App Authentication required
- Authenticated User ID and owner ID have to match if owner ID is provided

