# mecab-ipadic-neologd installation
(この手順で同時にMeCabもインストールされます)
(At the same time, you can install Mecab on your develop environment)

## Note before installing
** Make sure that empty capacity of main memory is 2.0GB or higher before installing    
- If empty capacity of main memory is lower, output ```terminate called after throwing an instance of 'std::bad_alloc'``` and then fail to install
- ~~In case of virtual machine(via vagrant, ubuntu16.04 64bit), main memory assigned virtual machine is 3072GB so we can install.~~
- ~~In case of virtual machine(via vagrant, CentOS 64bit), main memory assigned virtual machine is 2048GB so we can install.~~
- If you cannot do that, visit following link 「in case of empty memory shortage」 and then try the way

## インストール方法
## How to install 
Reference [https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md](https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md) and then install mecab-ipadic-neologd 
(In case of Ubuntu， you can see that we use aptitude when installing needed library, but we also use apt)  