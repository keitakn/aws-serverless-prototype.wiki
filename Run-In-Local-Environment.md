## step1 DynamoDBローカルをインストール

```
sls dynamodb install
```

※これは初回のみでOKです。ただし、node_modulesを削除したり、更新した場合は再度実行が必要になります。

## step2 サーバの起動

```
yarn run server
```

webpackによるbuildが実行されるので、しばらく時間が必要です。（"Webpack rebuilt" というメッセージが表示されたら準備完了です。）

## step3 Dynamodbの起動

```
yarn run dynamodb
```

下記のURLでコンソールにアクセス可能です。

http://192.168.33.60:8000/shell

## step4 Migrationの実行

下記のコマンドでMigrationを実行して下さい。

```
yarn run migrate
```

DynamoDBローカルは、メモリ上にデータを格納する設定にしてあるので、サーバを起動する度にテーブルを含めた全てのデータが削除されます。

よってMigrationはDBの起動毎に必要となります。