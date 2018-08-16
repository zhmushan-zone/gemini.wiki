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
    "id": "5b753f40b9124b09f14bfb5f",
    "title": "title",
    "content": "content",
    "tags":[
      "前端工具"
    ],
    "authorId": "5b70393f943ded20c1ca2438"
  }
}
```