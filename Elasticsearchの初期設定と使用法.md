# 前提
jdkがインストール済み

# 初期設定
以下のコマンドでElasticsearchの配置と必要なプラグインのインストール
(１回のみ実行,kuromojiのためにsudo権限が必要)
```bash
./bin/putOnElasticsearch.sh
```

# 起動と停止方法
以下のコマンドで起動
```bash
./vendor/elasticsearch-2.4.3/bin/elasticsearch
```

以下のコマンドで停止
```bash
^C  (←Ctrl + C)
```