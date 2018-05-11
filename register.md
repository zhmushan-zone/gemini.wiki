```
POST /api/users/register
```

参数
```
{
  "username": "username",
  "password": "password"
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
    "role": 0,
    "token": "token"
  }
}
```