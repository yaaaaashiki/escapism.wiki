以下のコマンドを実行(ubuntu16.04のみ)
```
sudo apt install libmysqlclient-dev
```

シェルスクリプトを叩く
```
bin/create_database_yml/development/create.sh
```

(もし，MySqlのrootユーザのパスワードを設定していたら，上記スクリプトを実行後に生成されたconfig/database.ymlの中のpasswordを記述してください．
```
...

password: (rootユーザのパスワード)
...
```
以上！！