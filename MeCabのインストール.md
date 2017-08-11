~/.bashrcに以下を追加
```
export MECAB_PATH="/usr/lib/libmecab.so.2"
```

# mecab-ipadic-neologdのインストール
(この手順で同時にMeCabもインストールされます)

**インストール前にメインメモリの空き容量が2.0GB以上あることを確認してください．**  
(2.0GB以上無いと```terminate called after throwing an instance of 'std::bad_alloc'```と出力されてインストールに失敗します．仮想マシン(vagrant経由でubuntu16.04 64bit)を使用している場合は，メインメモリを3072MBにしたらインストールできました．)

[https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md](https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md)を参考にmecab-ipadic-neologdを各自インストールしてください。  
※Ubuntuの場合，必要なライブラリのインストールにaptitudeを使うように書かれていますが，aptでインストールできます．  


# 正常にインストールできたかどうかの確認
ターミナルで以下を打つ
```
mecab
```
その後入力待ちになるので「すもももももももものうち」と打ってみて文字化けもなく形態素解析の結果が出ればOK
