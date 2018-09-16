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
  "tags": ["前端工具"],
  "bindCourseId": "bindCourseId"
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data": issue
}
```