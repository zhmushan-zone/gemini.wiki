```
GET /api/users/activities
```

header
```
{
  "token": "token"
}
```

返回
```
{
  "code": 1,
  "msg": "成功",
  "data": [{
    "srcId": "srcId",
    "type": 0,
    "body": article | issue | course
  }]
}
```
