```
POST /api/issues/reply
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
  "commentid": "commentid",
  "content": "content"
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data":{
    {
      "id": "asdasd",
      "from": "asdasd",
      "to": "asdasd",
      "content": "content",
      "time": "2018-08-17"
    }
  }
}
```