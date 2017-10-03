
```
# ubuntuのみ
sudo apt install qt-sdk

# CentOS7のみ
sudo yum install -y epel-release
sudo yum install -y qt5-qtwebkit-devel
echo 'PATH=/usr/lib64/qt5/bin:$PATH' >> ~/.bash_profile

bundle install --path vendor/bundle
```