```
GET /api/users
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
  "data":[
    {
      "id": "id",
      "username": "username",
      "nickname"?: "nickname",
      "role": 0
    },
    {
      "id": "id",
      "username": "username",
      "nickname"?: "nickname",
      "role": 1
    }
  ]
}
```
