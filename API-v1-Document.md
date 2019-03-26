**Base URI**
```
/api/v1
```

## GET /me
Get my profile.
### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|name|string|
|email|string|
|permission|string|enum: "administrator", "general-account"

#### example
```json
{
  "id": "5c949bbbe5d5377f98c81ab0",
  "name": "Your Name",
  "email": "email@example.com",
  "permission": "general-account"
}
```

## PUT /me
Update my profile.
### payload
| Field  | Type   | Required | Note |
| ------ | ------ | -------- | ---- |
|name|string|required|
|email|string|
#### example
```json
{
  "name": "Your Name",
  "email": "email@example.com"
}
```

### response
| Field  | Type   | Note |
| ------ | ------ | ---- |
|id|string|
|name|string|
|email|string|
|permission|string|enum: "administrator", "general-account"

#### example
```json
{
  "id": "5c949bbbe5d5377f98c81ab0",
  "name": "Your Name",
  "email": "email@example.com",
  "permission": "general-account"
}
```
