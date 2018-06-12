```
GET /api/users/auth
```

headers
```
{
  "token": "token"
}
```

返回
```
{
  "code": "1",
  "msg": "成功",
  "data": {
    "id": "id",
    "username": "username",
    "email": "email",
    "token": "token"
  }
}
```