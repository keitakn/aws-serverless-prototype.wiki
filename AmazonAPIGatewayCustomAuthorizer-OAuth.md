## 実際にテストで登録したリソース

- GET clients/{id}

```
curl -kv \
-X POST \
-H "Content-type: application/json" \
-d \
'
{
  "http_method": "GET",
  "resource_path": "clients",
  "name": "Find Client.",
  "scopes": ["prototype_clients"]
}
' \
https://XXXX.execute-api.ap-northeast-1.amazonaws.com/dev/resources
```

- GET users/{id}

```
curl -kv \
-X POST \
-H "Content-type: application/json" \
-d \
'
{
  "http_method": "GET",
  "resource_path": "users",
  "name": "Find user.",
  "scopes": ["prototype_users"]
}
' \
https://XXXX.execute-api.ap-northeast-1.amazonaws.com/dev/resources
```

-POST users

```
curl -kv \
-X POST \
-H "Content-type: application/json" \
-d \
'
{
  "http_method": "POST",
  "resource_path": "users",
  "name": "Create user.",
  "scopes": ["prototype_users"]
}
' \
https://XXXX.execute-api.ap-northeast-1.amazonaws.com/dev/resources
```