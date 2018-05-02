# Note
You have to Use python3 

# TODO
- Python3 installation
- pip3 installation
- needed package installation
- pdfminer3k manual installation

# Python3 installation
## Mac OS
Reference following page and install python3
[pyenvを使ってMacにPythonの環境を構築する](http://qiita.com/1000ch/items/93841f76ea52551b6a97)

## ubuntu， CentOS
Reference https://github.com/pyenv/pyenv#installation and then install pyenv and python3 (installed pip3 at the same time)
Execute follwing below command after pyenv install command
```
pyenv rehash
```
After installing, execute the follwing command so you can activate the version
If you set version you want to use in all directory
```
pyenv global [version]
```
コマンドを実行したディレクトリ以下で使用したいバージョンを指定するときは
If you set version you want to use in a directory of executation command 
```
pyenv local [version]
```
Execute the following command, and then if reference is pyenv directory, that would be fine
```
which python3
```
### Hard worker: If you use virtualenv, create environment of different setting in same Python version 
```
sudo apt install python-virtualenv
virtualenv -p python3 your/favorite/install/venv/directory
```
After that, Every time starting up terminal, specify python environment you want to use by executing following command  
```
source PATH/TO/venv/bin/activate
```


# pip3のインストール(macの人のみ)
# pip3 installation(only Mac OS)
Install pip3 by referencing the bottome of following page   
[Mac環境へのPython3系インストール](http://qiita.com/spyc/items/73d1295f8b3dde3b49ca)

# Needed packeage installation
Execute the following command
```
pip3 install numpy scipy scikit-learn pandas nltk mecab-python3 PyPDF2 setuptools
```

# pdfminer3k installation
Execute the following command
(To support CJK, you have to use the following command not pip)
```
cd vendor
git clone https://github.com/jaepil/pdfminer3k.git
cd pdfminer3k
python3 build_cmap.py
python3 setup.py install