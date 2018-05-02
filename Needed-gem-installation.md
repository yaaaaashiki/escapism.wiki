
```
# only ubuntu
sudo apt-get update
sudo apt-get install qt5-default libqt5webkit5-dev gstreamer1.0-plugins-base gstreamer1.0-tools gstreamer1.0-x

# only CentOS7
sudo yum install -y epel-release
sudo yum install -y qt5-qtwebkit-devel
echo 'PATH=/usr/lib64/qt5/bin:$PATH' >> ~/.bash_profile
source ~/.bash_profile

bundle install --path vendor/bundle
```