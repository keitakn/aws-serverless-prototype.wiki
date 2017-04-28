## 試した事
[こちら](https://www.authlete.com/documents/article/custom_authorizer) に載っている、Amazon API GatewayのCustom Authorizerを使い、OAuthのアクセストークンでAPIへのアクセスを認可する方法です。

## 処理概要
[こちら](https://www.authlete.com/documents/article/custom_authorizer) に記載してあります。

サンプルコードに関しては[こちら](https://www.authlete.com/documents/article/custom_authorizer/example) を参考にしました。
なお、こちらのサンプルコードの解説は [日本語記事](http://qiita.com/TakahikoKawasaki/items/b372ab49da0a9aedb76a) が投稿されています。

TypeScript用に書き方はかなり変わっていますが、基本的なロジックはAuthleteのコードを踏襲しています。

[src/functions/auth.ts](https://github.com/keita-nishimoto/aws-serverless-prototype/blob/master/src/functions/auth.ts) のauthorizationがCustom Authorizerで呼ばれるlambda関数です。

### アクセス対象のリソースに応じて必要なスコープを管理する

特定のクライアントにしか利用させたくないAPI等は必ず出てくる事が予想されたので、この部分をどう解決するか考える必要がありました。

[こちら](https://www.authlete.com/documents/article/custom_authorizer/example) では"get_required_scopes"という関数を必要に応じて実装して下さいとあります。

今回試したのは、以下の方法です。

- DynamoDBにリソースパス、HTTPメソッド、アクセスに必要なスコープ等を保存しておく。
- リクエスト時のリソースパスからDynamoDBを検索する。
  - ※データが見つかった場合はスコープのチェックを行い、リクエストに含まれているアクセストークンが必要なスコープを保持しているか確認を行う。（スコープを持っていないければエラー）
  - データが見つからなければそのままアクセス許可を出して良いと判断し、アクセス許可を行う。
※当然、アクセストークンの有効期限切れ等があればその時点でエラーにします。

最初この方法だと要求可能スコープをクライアント毎に制御しなければいけないので、どのような方法を取ろうか迷っていましたが、今回利用した[Authlete](https://www.authlete.com/) には既に必要な機能がありました。
※[クライアントアプリを管理するページ](https://cd.authlete.com) の「拡張」 → 「要求可能スコープ群有効化」がそれに該当する機能です。

下記に実際にテストを行う為に登録したリソースの組み合わせサンプルを記載しておきます。
なお、独自定義スコープに関しては、[サービス管理コンソール](https://so.authlete.com) の「トークン」項目から作成出来ます。

### 実際にテストで登録したリソース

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
  "scopes": ["prototype_clients", "prototype_clients_find"]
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

例えば、 ```GET clients/{id}``` にアクセスを行う為には"prototype_clients" もしくは "prototype_clients_find" というスコープを保持したアクセストークンが必要です。

## 問題になりそうな点

クライアント毎によるアクセスの制御は出来るようになりましたが、下記のような懸念が予想されます。

- スコープは1つのサービスにつき255個までなので、あまり細かい単位でスコープを定義すると枯渇する恐れがある。
- [AuthleteのAPI](https://www.authlete.com)に接続してからさらにDynamoDBに参照までするので、性能面で問題が出る。

スコープ設計に関しては、非公開情報を扱うAPIのみに絞る等の工夫が必要そうです。

性能面に関しては、API GatewayはIAMポリシーをcacheする仕組み（確か最大で3600秒）があるので、それを利用してアクセス数を減らすアプローチが考えられます。

また [新機能 – TTL（Time to Live）機能を利用したDynamoDBアイテムの管理について](https://aws.amazon.com/jp/blogs/news/new-manage-dynamodb-items-using-time-to-live-ttl/) がリリースされたので、アクセストークンをDynamoDBにcacheしておく事でAuthleteへのアクセスを減らすアプローチも考えられます。
