~/.bashrcに以下を追加
```
export MECAB_PATH="/usr/lib/libmecab.so.2"
```

# mecab-ipadic-neologdのインストール
[https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md](https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md)を参考にmecab-ipadic-neologdを各自インストールしてください。  
※Ubuntuの場合，ライブラリのインストールにaptitudeを使うように書かれていますが，aptでインストールできます．  
(この手順で同時にMeCabがインストールされます)

# 正常にインストールできたかどうかの確認
ターミナルで以下を打つ
```
mecab
```
その後入力待ちになるので「すもももももももものうち」と打ってみて文字化けもなく形態素解析の結果が出ればOK
