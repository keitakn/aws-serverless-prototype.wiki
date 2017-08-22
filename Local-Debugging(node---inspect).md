## step1 DynamoDBの起動とMigrationを行う
[こちら](https://github.com/keita-nishimoto/aws-serverless-prototype/wiki/Run-In-Local-Environment) に記載してある方法でdynamoDBを起動させMigrationを行っておく。

## step2 serverless offline を `node --inspect` で起動させる

npm scriptsに下記のように書いておくと楽。

```
node --inspect node_modules/.bin/serverless offline start
```

## chromeのDebuggerToolを開く
Chromeを開いて、アドレスバーに下記を打ち込めばOK。

`chrome://inspect/127.0.0.1:9229#devices`

すると下記のような画面が開くので、 `inspect` のリンクをクリックするとおなじみのDebuggerが起動現れる。

![node-debug1](https://user-images.githubusercontent.com/11032365/29569611-f8c03af8-878e-11e7-8332-cf91f1404484.png)

<img width="1019" alt="node-debug2" src="https://user-images.githubusercontent.com/11032365/29569795-8fe947da-878f-11e7-8b1c-67d784592b5a.png">

## 補足
最初は `file://` に `node_modules/` のファイルしか表示されていないが一度でもrequestを送信すれば、他のファイルも出現する。

`node --inspect` は Nodeに標準搭載された機能なので、 [こちら](https://github.com/keita-nishimoto/aws-serverless-prototype/wiki/Local-Debugging) に記載してある方法よりも良いと思われる。