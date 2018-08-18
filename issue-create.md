```
POST /api/issues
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
  "title": "title",
  "content": "content",
  "tags": ["前端工具"]
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data":{
    "id": "5b77eb02aa51db0dbc855591",
    "title": "title",
    "content": "content",
    "tags":[
      "前端工具"
    ],
    "authorId": "5b70393f943ded20c1ca2438",
    "replysId":[],
    "viewnum": 0,
    "watchersId":[],
    "status": 0,
    "updateAt": "2018-8-18 17:46:42",
    "createAt": "2018-8-18 17:46:42"
  }
}
```