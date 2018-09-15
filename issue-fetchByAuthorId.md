```
Get /api/issues/author/:id
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data": [{
    ...issue,
    "authorUsername": "username",
    "authorAvatar": "avatar"
  }]
}
```