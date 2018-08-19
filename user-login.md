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
    "updateAt": "2018-8-19 15:35:16",
    "token": "token"
  }
}
```