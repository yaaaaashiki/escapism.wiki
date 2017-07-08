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
[https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md](https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md)からmacOSとubuntuに関する部分を引用


> ### 動作に必要なもの
> 
> インストール時に mecab-ipadic をベースにビルド処理をするために必要な環境やライブラリがあります。
> 
> apt、yum や homebrew でインストールするか、自前でコンパイルしてインストールして下さい。
> 
> - C++ コンパイラ
> - iconv (libiconv)
> - mecab
> - mecab-ipadic
> - xz
>
> 他にも足りないものがあったら適時インストールして下さい。
> 
> #### 例: 動作に必要なライブラリのインストール
> - Ubuntu の場合
> 
>     $ sudo aptitude install mecab libmecab-dev mecab-ipadic-utf8 git make curl xz-utils file
> 
> - macOS の場合
> 
>     $ brew install mecab mecab-ipadic git curl xz

### mecab-ipadic-NEologd のインストールと更新
以下のコマンドで移動
```
    cd vendor/mecab-ipadic-neologd
```

以下のコマンドを実行して結果を確認する画面で「yes」と入力すると、sudo 権限で最新版がインストール(初回実行時以降は更新)されます。
```
    ./bin/install-mecab-ipadic-neologd --newest --prefix /usr/local/lib/mecab/dic/mecab-ipadic-neologd
```
