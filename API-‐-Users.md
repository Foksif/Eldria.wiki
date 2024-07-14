## API Reference
#### Authorization:

#### Registration

```http
  POST /api/auth/register
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `username` | `string` | **Required**.|
| `password` | `string` | **Required**.|
| `email` | `string` | **Required**.|

## Responses

```javascript
{
  "message" : string,
  "success" : bool,
  "token"    : string
}
```

#### Authorization

```http
  POST /api/auth/login
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `username` | `string` | **Required**.|
| `email` | `string` | **Required**.|

## Responses

```javascript
{
  "message" : string,
  "success" : bool,
  "token"    : string
}
```

#### Get Users

```http
  GET /api/auth/users
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `token` | `string` | **Required**.|

## Responses

```javascript
{
  "users" : json,
}
```

#### Get Me

```http
  GET /api/auth/getme
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `token` | `string` | **Required**.|

## Responses

```javascript
{
  "user" : json,
}
```