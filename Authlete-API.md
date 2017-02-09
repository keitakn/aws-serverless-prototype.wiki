## このページについて
本システムで利用している[Authlete](https://www.authlete.com) の各種APIの使い方についてまとめたページです。

公式のドキュメントは [こちら](https://www.authlete.com/documents/apis) です。

## APIの基本認証
AuthorizationHeaderに 自身のAPIキーとAPIシークレットを指定します。

（例）下記のようにAPIキーとAPIシークレットを:で結合してbase64した値を指定します。

- APIキー（9999999999999）
- APIシークレット（XXXXX-YYYYYYYYYYYYYYYYYYYYYYYYYY-ZZZZZZZZZZ）

```bash
echo 9999999999999:XXXXX-YYYYYYYYYYYYYYYYYYYYYYYYYY-ZZZZZZZZZZ | base64

# 出力結果
OTk5OTk5OTk5OTk5OTpYWFhYWC1ZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWS1aWlpaWlpaWlpa
Cg==
```

下記のようにAuthorizationHeaderに指定してリクエストします。

```bash
curl https://api.authlete.com/api/auth/token/create \
-kv \
-X POST \
-H "Authorization: Basic OTk5OTk5OTk5OTk5OTpYWFhYWC1ZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWS1aWlpaWlpaWlpa
Cg==" \
-d 'grantType=AUTHORIZATION_CODE' \
-d 'clientId=YOUR CLIENTID' \
-d 'subject=ANY ID'
```

ちなみに上記で呼び出しているAPIは任意のgrantTypeのアクセストークンを手っ取り早く発行出来るAPIです。
検証時にアクセストークンをさくっと発行したい時に便利です。[こちら](https://www.authlete.com/documents/apis/reference#auth_token_create) に詳しく記載されています。