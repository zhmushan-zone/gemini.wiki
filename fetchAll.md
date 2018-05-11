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
      "role": 0,
      "tokenSecret": "tokenSecret",
      "_id": "id",
      "username": "username",
      "password": "password",
      "salt": "salt",
      "createdAt": "2018-05-11T02:03:42.889Z",
      "updatedAt": "2018-05-11T03:49:19.387Z",
      "__v": 0
    },
    {
      "role": 0,
      "tokenSecret": "tokenSecret",
      "_id": "id",
      "username": "username",
      "password": "password",
      "salt": "salt",
      "createdAt": "2018-05-11T02:03:42.889Z",
      "updatedAt": "2018-05-11T03:49:19.387Z",
      "__v": 0
    }
  ]
}
```
