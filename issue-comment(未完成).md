```
POST /api/issues/comment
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
  "problemid": "problemid",
  "content": "content"
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data":{
    "id": "asdasd",
    "content": "content",
    "agreeNum": 0,
    "againstNum": 0,
    "time": "2018-08-17",
    "replys": [
      {
        "id": "asdasd",
        "from": "asdasd",
        "to": "asdasd",
        "content": "content",
        "time": "2018-08-17"
      }
    ]
    "authorId": "asdasd"
  }
}
```