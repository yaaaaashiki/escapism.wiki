# mecab install (mac)
```
brew install mecab
brew install mecab-ipadic
```

# mecab install (Ubuntu)
```
sudo apt-get install mecab mecab-ipadic-utf8 libmecab-dev
```
~/.bashrcに以下を追加
```
export MECAB_PATH="/usr/lib/libmecab.so.2"
```

# 正常にインストールできたかどうかの確認
ターミナルで以下を打つ
```
mecab
```
その後入力待ちになるので「すもももももももものうち」と打ってみて文字化けもなく形態素解析の結果が出ればOK

# mecab-ipadic-neologdのインストール
[https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md](https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md)を参考に以下のディレクトリにmecab-ipadic-neologdを各自インストールしてください。

インストール先:/usr/local/lib/mecab/dic/mecab-ipadic-neologd

