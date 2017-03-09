## 試した事
[こちら](https://www.authlete.com/documents/article/custom_authorizer) に載っている、Amazon API GatewayのCustom Authorizerを使い、OAuthのアクセストークンでAPIへのアクセスを認可する方法です。

## 処理の流れ
[こちら](https://www.authlete.com/documents/article/custom_authorizer) に記載してあります。

サンプルコードに関しては[こちら](https://www.authlete.com/documents/article/custom_authorizer/example) を参考にしました。

TypeScript用に書き方はかなり変わっていますが、基本的なロジックはAuthleteのコードを踏襲しています。

[src/functions/auth.ts](https://github.com/keita-nishimoto/aws-serverless-prototype/blob/master/src/functions/auth.ts) のauthorizationがCustom Authorizerで呼ばれるlambda関数です。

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