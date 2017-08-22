[こちら](https://github.com/keita-nishimoto/aws-serverless-prototype/wiki/Local-Debugging) の方法がより簡単で `node-inspector` への依存もなくNodeの標準機能だけで実現出来ているのでオススメです。

## step1 DynamoDBの起動とMigrationを行う

[こちら](https://github.com/keita-nishimoto/aws-serverless-prototype/wiki/Run-In-Local-Environment) に書いてある方法でdynamoDBを起動させて下さい。

## step2 debuggerを起動させる

以下のコマンドで実行を行って下さい。

```
yarn run debug
```

下記のようにシークレットウインドウでChromeが立ち上がります。

<img width="1047" alt="debugger" src="https://cloud.githubusercontent.com/assets/11032365/24484474/5ecc2f1e-1539-11e7-8706-46e507eef41d.png">

これでデバッグをスタート出来ます。

## 現時点で改善が必要だと思う事

- SourceMapが利用出来ない問題（デバッグ出来ない事はないけどやっぱり、TypeScriptにブレークポイントを貼りたい）