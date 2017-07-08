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
[https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md](https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md)から一部を引用


> ### 動作に必要なもの
> 
> インストール時に mecab-ipadic をベースにビルド処理をするために必要な環境やライブラリがあります。
> 
> apt、yum や homebrew でインストールするか、自前でコンパイルしてインストールして下さい。
> 
> - C++ コンパイラ
>     - GCC-4.4.7 と Apple LLVM version 6.0 で動作を確認しています
> - iconv (libiconv)
>     - 辞書のコード変換に使います
> - mecab
>     - MeCab 本体です
>     - bin/mecab と bin/mecab-config を使います
> - mecab-ipadic
>     - MeCab 用の辞書のひとつです
>         - インストール時のテストに使います
>         - ソースコードからインストールするときは以下の手順で文字コードを UTF-8 インストールして下さい
> 
>     ./configure --with-charset=utf8; make; sudo make install
> 
> - xz
>     - mecab-ipadic-NEologd のシードの解凍に unxz を使います
> 
> 他にも足りないものがあったら適時インストールして下さい。
> 
> #### 例: 動作に必要なライブラリのインストール
> - CentOS の場合
> 
>     $ sudo rpm -ivh http://packages.groonga.org/centos/groonga-release-1.1.0-1.noarch.rpm
> 
>     $ sudo yum install mecab mecab-devel mecab-ipadic git make curl xz
> 
> - Fedora の場合
> 
>     $ sudo yum install mecab mecab-devel mecab-ipadic git make curl xz
> 
> - Ubuntu の場合
> 
>     $ sudo aptitude install mecab libmecab-dev mecab-ipadic-utf8 git make curl xz-utils file
> 
> - macOS の場合
> 
>     $ brew install mecab mecab-ipadic git curl xz
> 
> - Windows 10 バージョン 1607 以降の場合
> 
>     BoW(Bash on Ubuntu on Windows)をインストールすれば、BoW 環境内に MeCab と mecab-ipadic-NEologd をインストールできます。
> 
>     - Bash on Ubuntu on Windows (beta) をインストールする
>         - 公式ドキュメント:[Bash on Ubuntu on Windows : Microsoft - Developer Network](https://msdn.microsoft.com/ja-jp/commandline/wsl/install_guide)
> 
>     BoW 環境で以下を実行します。
> 
>     $ sudo aptitude update
> 
>     $ sudo aptitude upgrade
> 
>     $ sudo aptitude install make automake autoconf autotools-dev m4 mecab libmecab-dev mecab-ipadic-utf8 git make curl xz-utils file
> 
>     $ sudo sed -i -e 's%/lib/mecab/dic%/share/mecab/dic%' /usr/bin/mecab-config
> 
>     この後は Linux や macOS と同じです。
> 
> ### mecab-ipadic-NEologd をインストールする準備
> 
> 辞書の元になるデータの配布と更新は GitHub 経由で行います。

初回は以下のコマンドでgit cloneしてください。

    $ git clone --depth 1 https://github.com/neologd/mecab-ipadic-neologd.git

または

    $ git clone --depth 1 git@github.com:neologd/mecab-ipadic-neologd.git

もしも、リポジトリの全変更履歴を入手したい方は「--depth 1」を消してcloneして下さい。

全変更履歴のデータサイズは変動しますが、ピーク時は約 1GB となり、かなり大容量ですのでご注意下さい。

### mecab-ipadic-NEologd のインストールと更新
#### Step.1
上記の準備でcloneしたリポジトリに移動します。

    $ cd mecab-ipadic-neologd

#### Step.2
以下のコマンドを実行して結果を確認する画面で「yes」と入力すると、sudo 権限で最新版がインストール(初回実行時以降は更新)されます。

    $ ./bin/install-mecab-ipadic-neologd -n

インストール先はオプション未指定の場合 mecab-config に従って決まります。

以下のコマンドを実行すると確認できます。

    $ echo `mecab-config --dicdir`"/mecab-ipadic-neologd"

複数の MeCab をインストールしている場合は、任意の mecab-config にパスを通して下さい。

cron(説明は省略します)などで自動的に更新したい場合に便利なオプションは既にあります。

例えば下記の様な 2 行を crontab などに書いた場合は、火・金曜日の午前 3 時に解析結果を確認せずに(-y)ユーザ権限(-u)で指定したディレクリトリに(-p [/path/to/user/directory])ある辞書ファイルが更新されます。

    00 03 * * 2 ./bin/install-mecab-ipadic-neologd -n -y -u -p /path/to/user/directory > /path/to/log/file
    00 03 * * 5 ./bin/install-mecab-ipadic-neologd -n -y -u -p /path/to/user/directory > /path/to/log/file

その他のインストール時に指定できるオプションは以下で確認できます。

    $ ./bin/install-mecab-ipadic-neologd -h

```
cd vendor/mecab-ipadic-neologd
./bin/install-mecab-ipadic-neologd --newest --prefix /usr/local/lib/mecab/dic/mecab-ipadic-neologd
```
