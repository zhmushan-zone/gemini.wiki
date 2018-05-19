```
GET /api/users/auth
```

header
```
{
  "id": "id",
  "token": "token"
}
```

返回
```
{
  "code": 1,
  "msg": "成功",
  "data": { ...user, "token": "token" }
}
```