## step1 DynamoDBの起動とMigrationを行う
dynamoDBを起動させMigrationを行っておく。

`yarn run migrate` でMigrationが実行出来ます。

※ `yarn run debug` で起動すれば基本的にdynamoDBも一緒に起動するハズですが、何故か起動しない事があるので、その場合は [こちら](https://github.com/keita-nishimoto/aws-serverless-prototype/wiki/Run-In-Local-Environment) に記載してある方法でdynamoDBを起動させて下さい。

## step2 serverless offline を `node --inspect` で起動させる

npm scriptsに下記のように書いておくと楽。

```
node --inspect node_modules/.bin/serverless offline start
```

本プロジェクトでは下記のコマンドでdebugモードで起動するようにしてあります。

```yarn run debug```

## chromeのDebuggerToolを開く
Chromeを開いて、アドレスバーに下記を打ち込めばOK。

`chrome://inspect`

すると下記のような画面が開くので、 `inspect` のリンクをクリックするとおなじみのDebuggerが起動現れる。

![node-debug1](https://user-images.githubusercontent.com/11032365/29569611-f8c03af8-878e-11e7-8332-cf91f1404484.png)

<img width="1019" alt="node-debug2" src="https://user-images.githubusercontent.com/11032365/29569795-8fe947da-878f-11e7-8b1c-67d784592b5a.png">

## 補足
最初は `file://` に `node_modules/` のファイルしか表示されていないが一度でもrequestを送信すれば、他のファイルも出現する。

`node --inspect` は Nodeに標準搭載された機能なので、 [こちら](https://github.com/keita-nishimoto/aws-serverless-prototype/wiki/Local-Debugging(deprecated)) に記載してある方法よりも良いと思われる。