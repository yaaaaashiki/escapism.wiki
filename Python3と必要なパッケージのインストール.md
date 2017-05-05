# 注意
必ずPython3を使用すること

# やること
- Python3のインストール
- pip3のインストール
- 必要なパッケージのインストール
    - NumPy
    - SciPy
    - scikit-learn
    - Pandas
    - nltk
    - MeCab-python3
- ストップワードのダウンロード(分類器を作成する場合)

# Python3のインストール
以下のページを参考にpython3をインストール  
[pyenvを使ってMacにPythonの環境を構築する](http://qiita.com/1000ch/items/93841f76ea52551b6a97)

# pip3のインストール
以下のページの下の方を参考にpip3をインストール  
[Mac環境へのPython3系インストール](http://qiita.com/spyc/items/73d1295f8b3dde3b49ca)

# 必要なパッケージのインストール
以下のコマンドを実行
```
pip3 install numpy scipy scikit-learn pandas nltk mecab-python3
```

# ストップワードのダウンロード(分類器を作成する場合)
以下のコマンドでpython3の対話シェルを起動
```
python3
```

以下のコマンドでストップワードをダウンロード
```
import nltk
nltk.download('stopwords')
```

以下のコマンドで対話シェルから出る
```
quit()
```
