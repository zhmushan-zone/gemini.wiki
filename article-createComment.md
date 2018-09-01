```
POST /api/articles/:id/comment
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
  "to": "commentId"
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data":{
    ...comment,
    "authorUsername": "zhang",
    "authorAvatar": "26da85aa613fb648521f0bf35ed31ca5"
  }
}
```