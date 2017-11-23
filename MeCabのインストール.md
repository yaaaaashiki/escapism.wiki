# mecab-ipadic-neologdのインストール
(この手順で同時にMeCabもインストールされます)

## インストール前の注意！！
**インストール前にメインメモリの空き容量が2.0GB以上あることを確認してください．**  
- 2.0GB以上無いと```terminate called after throwing an instance of 'std::bad_alloc'```と出力されてインストールに失敗します．  
- ~~仮想マシン(vagrant経由でubuntu16.04 64bit)では，仮想マシンに割り当てるメインメモリを3072MBにしたらインストールできました．~~ 
- 仮想マシン(vagrant経由でCentOS7 64bit)では，仮想マシンに割り当てるメインメモリは2048MBでインストールできました．
- PCのメモリがどうしても足らないときは以下のリンク先の「空きメモリ領域が足りない場合」に書いてある方法を試してみてください．

## インストール方法
[https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md](https://github.com/neologd/mecab-ipadic-neologd/blob/master/README.ja.md)を参考にmecab-ipadic-neologdを各自インストールしてください．  
(Ubuntuの場合，必要なライブラリのインストールにaptitudeを使うように書かれていますが，aptでインストールできます．)