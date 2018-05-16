```
POST /api/users/login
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
    "nickname"?: "nickname",
    "job"?: "job",
    "role": 0,
    "token": "token"
  }
}
```