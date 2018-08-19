```
PUT /api/users
```

header
```
{
  "token": "token"
}
```

参数
```
{
  "nickname": "nickname",
  "job": "job",
  "city": "city",
  "sex": "sex",
  "signature": "signature"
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
    "email": "email",
    "avatar": "",
    "city": "",
    "sex": 2,
    "signature": "",
    "role": 0,
    "watchTags":[],
    "createAt": "2018-8-19 15:35:16",
    "updateAt": "2018-8-19 15:35:16"
  }
}
```