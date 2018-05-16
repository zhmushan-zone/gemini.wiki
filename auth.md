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
  "data":{
    "id": "id",
    "username": "username",
    "nickname"?: "nickname",
    "job"?: "job",
    "role": 0,
    "token": "token"
  }
}
```