```
POST /api/users/register
```

headers
```
{
  "captcha": "captcha"
}
```

参数
```
{
  "username": "username",
  "email": "email",
  "password": "password"
}
```

返回
```
{
  "code": "1",
  "msg": "SUCCESS",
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
    "token": "token"
  }
}
```