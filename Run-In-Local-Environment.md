## step1 DynamoDBローカルをインストール

```
sls dynamodb install
```

※これは初回のみでOKです。ただし、node_modulesを削除してしまった場合は再度実行が必要になります。

## step2 サーバの起動

```
yarn run server
```

webpackによるbuildが実行されるので、しばらく時間が必要です。（"Webpack rebuilt" というメッセージが表示されたら準備完了です。）

同時にDynamoDBも起動するので、下記のURLでコンソールにアクセス可能です。

http://192.168.33.60:8000/shell

## step3 Migrationの実行

通常、step2のサーバの起動と同時にMigrationの実行も行われますが稀に実行されない場合があります。

その場合は下記のコマンドでMigrationを実行して下さい。

```
yarn run migrate
```