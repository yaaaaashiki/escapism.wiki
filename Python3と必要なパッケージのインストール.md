# 注意
必ずPython3を使用すること

# やること
- Python3のインストール
- pip3のインストール
- 必要なパッケージのインストール
- pdfminer3kの手動インストール

# Python3のインストール
## macの人
以下のページを参考にpython3をインストール  
[pyenvを使ってMacにPythonの環境を構築する](http://qiita.com/1000ch/items/93841f76ea52551b6a97)

## ubuntuの人
https://github.com/pyenv/pyenv#installation を参考にpyenvとpython3をインストール(この手順でpip3も入る)  
pyenv installコマンドの後に以下のコマンドを忘れずに実行
```
pyenv rehash
```
インストール後は以下のコマンドで有効化  
すべての場所で使用したいバージョンを指定するとき
```
pyenv global [バージョン]
```
コマンドを実行したディレクトリ以下で使用したいバージョンを指定するときは
```
pyenv local [バージョン]
```
以下のコマンドを実行して.pyenv以下を参照していればOK
```
which python3
```
### 頑張る人向け：virtualenvも使うと同じPythonのバージョンで違う設定の環境を作成できて便利
```
sudo apt install python-virtualenv
virtualenv -p python3 your/favorite/install/venv/directory
```
以降ターミナルを起動するたびに使いたいpythonの環境を以下のコマンドで指定
```
source PATH/TO/venv/bin/activate
```


# pip3のインストール(macの人のみ)
以下のページの下の方を参考にpip3をインストール  
[Mac環境へのPython3系インストール](http://qiita.com/spyc/items/73d1295f8b3dde3b49ca)

# 必要なパッケージのインストール
以下のコマンドを実行
```
pip3 install numpy scipy scikit-learn pandas nltk mecab-python3 PyPDF2 setuptools
```

# pdfminer3kのインストール
以下のコマンドを実行
(CJK対応のため、必ずpipではなく以下のコマンドで実行してください)
```
cd vendor
git clone https://github.com/jaepil/pdfminer3k.git pdfminer3k-master
cd vendor/pdfminer3k-master
python3 build_cmap.py
python3 setup.py install