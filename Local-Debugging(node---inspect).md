## step1 DynamoDBの起動とMigrationを行う
[こちら](https://github.com/keita-nishimoto/aws-serverless-prototype/wiki/Run-In-Local-Environment) に記載してある方法でdynamoDBを起動させMigrationを行っておく。

## step2 serverless offline を node --inspect で起動させる

npm scriptsに下記のように書いておくと楽。

```
node --inspect node_modules/.bin/serverless offline start
```

## chromeのDebuggerToolを開く
Chromeを開いて、アドレスバーに下記を打ち込めばOK。

chrome://inspect/127.0.0.1:9229#devices

![node-debug1](https://user-images.githubusercontent.com/11032365/29569611-f8c03af8-878e-11e7-8332-cf91f1404484.png)


