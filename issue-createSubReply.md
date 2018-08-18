```
POST /api/issues/reply/:id/subreply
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
  "content": "content",
  "to": "userId"
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data":{
    {
      "id": "id",
      "from": "userId",
      "to": "userId",
      "content": "content",
      "updateAt": "2018-08-17",
      "createAt": "2018-08-17"
    }
  }
}
```