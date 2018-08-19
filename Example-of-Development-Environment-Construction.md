# What can do with follows
- Create virtual machine (guest) for Escapism development on your PC (host).
- Share guest's file with host on samba.

(Follow provision.sh is useful. because the file is include how to install for all required softwares in ubuntu16.04)

# Reuirement (Host machine)
- Virtual box
- Vagrant
- git bash (Recommended, not must)

# procedure
In git bash (or other terminal emulator).
```bash
# Once
mkdir YOUR_WORK_DIRECTORY
cd YOUR_WORK_DIRECTORY
# put here follow Vagrantfile, rewrited provision.sh, and thesis_data.tar.gz
vagrant plugin install vagrant-vbguest
vagrant up # Caution: this command spend too many long time in first time.

# When you start develop
cd YOUR_WORK_DIRECTORY
vagrant up
vagrant ssh # this command connect to guest
cd Escapism
rails s -b 0.0.0.0 # this command start rails app
# connect http://localhost:3000 with web browser.
# To edit files, connect \\192.168.33.10 from host's file explorer, and login as vagrant (password is any you want)

# When you stop develop
exit # this command disconnect from guest
vagrant halt
```

# Vagrantfile
```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://vagrantcloud.com/search.
  config.vm.box = "ubuntu/xenial64"

  # Disable automatic box update checking. If you disable this, then
  # boxes will only be checked for updates when the user runs
  # `vagrant box outdated`. This is not recommended.
  config.vm.box_check_update = false

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine. In the example below,
  # accessing "localhost:8080" will access port 80 on the guest machine.
  # NOTE: This will enable public access to the opened port
  config.vm.network "forwarded_port", guest: 3000, host: 3000

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine and only allow access
  # via 127.0.0.1 to disable public access
  # config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"

  # Create a private network, which allows host-only access to the machine
  # using a specific IP.
  config.vm.network "private_network", ip: "192.168.33.10"

  # Create a public network, which generally matched to bridged network.
  # Bridged networks make the machine appear as another physical device on
  # your network.
  # config.vm.network "public_network"

  # Share an additional folder to the guest VM. The first argument is
  # the path on the host to the actual folder. The second argument is
  # the path on the guest to mount the folder. And the optional third
  # argument is a set of non-required options.
  # config.vm.synced_folder "../data", "/vagrant_data"

  # Provider-specific configuration so you can fine-tune various
  # backing providers for Vagrant. These expose provider-specific options.
  # Example for VirtualBox:
  #
  config.vm.provider "virtualbox" do |vb|
  #   # Display the VirtualBox GUI when booting the machine
  #   vb.gui = true
  #
  #   # Customize the amount of memory on the VM:
    vb.memory = "2048"
  end
  #
  # View the documentation for the provider you are using for more
  # information on available options.

  # Enable provisioning with a shell script. Additional provisioners such as
  # Puppet, Chef, Ansible, Salt, and Docker are also available. Please see the
  # documentation for more information about their specific syntax and use.
  # config.vm.provision "shell", inline: <<-SHELL
  #   apt-get update
  #   apt-get install -y apache2
  # SHELL

  config.vm.provision "shell", privileged: false, path: "provision.sh"
end
```

# provision.sh
```bash
#!/bin/bash

# constants
MYSQL_ROOT_PASSWORD=Mysql@14;

MYSQL_USER_NAME=escapism_admin;
MYSQL_USER_PASSWORD=Escapism@2018;

ESCAPISM_MAIL_ADDRESS=username@gmail.com; # Must change valid gmail address.
ESCAPISM_MAIL_PASSWORD=app_password; # App password of gmail.(Ref:https://support.google.com/mail/answer/185833)

NEOLOGD_DIRECTORY=/opt/mecab-ipadic-neologd;

ESCAPISM_REPOSITORY=https://github.com/yaaaaashiki/Escapism.git;

WORKSPACE=$HOME/Escapism; # If you change this value, must change samba congig below.

PYTHON_VERSION=3.5.2;
RUBY_VERSION=2.3.0;
NODE_VERSION=8.11.1;

# update, and install vim and git
sudo apt -y update &&
sudo apt -y upgrade &&
sudo apt -y install vim git &&

# mecab ipadic neologd
sudo apt -y install mecab libmecab-dev mecab-ipadic-utf8 git make curl xz-utils file &&
sudo git clone --depth 1 https://github.com/neologd/mecab-ipadic-neologd.git $NEOLOGD_DIRECTORY &&
echo 'yes' | sudo $NEOLOGD_DIRECTORY/bin/install-mecab-ipadic-neologd -n &&

# MySQL
echo "mysql-server mysql-server/root_password password $MYSQL_ROOT_PASSWORD" | sudo debconf-set-selections &&
echo "mysql-server mysql-server/root_password_again password $MYSQL_ROOT_PASSWORD" | sudo debconf-set-selections &&
sudo apt -y install mysql-server &&
sudo systemctl enable mysql.service &&
sudo systemctl start mysql.service &&
sudo cp /etc/mysql/my.cnf /etc/mysql/my.cnf.org &&
sudo sh -c "echo '[mysqld]
character-set-server=utf8mb4
default_password_lifetime=0

[client]
default-character-set=utf8mb4
' >> /etc/mysql/my.cnf" &&
sudo systemctl restart mysql.service &&
mysql --user=root --password=$MYSQL_ROOT_PASSWORD -e "
set password for root@localhost=password('$MYSQL_ROOT_PASSWORD');
DELETE FROM mysql.user WHERE User='';
DELETE FROM mysql.user WHERE User='root' AND Host NOT IN ('localhost', '127.0.0.1', '::1');
DROP DATABASE IF EXISTS test;
DELETE FROM mysql.db WHERE Db='test' OR Db='test\\_%';
FLUSH PRIVILEGES;
CREATE USER '$MYSQL_USER_NAME'@'localhost' IDENTIFIED BY '$MYSQL_USER_PASSWORD';
GRANT ALL ON escapism_production.* TO '$MYSQL_USER_NAME'@'localhost';
GRANT ALL ON escapism_development.* TO '$MYSQL_USER_NAME'@'localhost';
GRANT ALL ON escapism_test.* TO '$MYSQL_USER_NAME'@'localhost';
" &&

# anyenv
git clone https://github.com/riywo/anyenv ~/.anyenv &&
echo 'export PATH="$HOME/.anyenv/bin:$PATH"' >> ~/.bash_profile &&
echo 'eval "$(anyenv init -)"' >> ~/.bash_profile &&
source ~/.bash_profile &&

# workspace
git clone $ESCAPISM_REPOSITORY $WORKSPACE &&
cd $WORKSPACE &&
git config core.filemode false &&

# .env file
echo "ADRESS='smtp.gmail.com'
DOMAIN='smtp.gmail.com'
USER_NAME='$ESCAPISM_MAIL_ADDRESS'
PASSWORD='$ESCAPISM_MAIL_PASSWORD'

RAILS_DATABASE_USER='$MYSQL_USER_NAME'
RAILS_DATABASE_PASSWORD='$MYSQL_USER_PASSWORD'
" > $WORKSPACE/.env &&

# elasticsearch
sudo apt -y install openjdk-8-jdk &&
tar -xvf $WORKSPACE/vendor/elasticsearch-2.4.3.tar.gz -C $WORKSPACE/vendor &&
sh $WORKSPACE/vendor/elasticsearch-2.4.3/bin/plugin install analysis-kuromoji &&
sudo sh -c "echo '[Unit]
Description = elasticsearch daemon

[Service]
ExecStart = $WORKSPACE/vendor/elasticsearch-2.4.3/bin/elasticsearch
Restart = always
Type = simple
User = vagrant

[Install]
WantedBy = multi-user.target
' > /etc/systemd/system/elasticsearch.service" &&
sudo systemctl enable elasticsearch &&
sudo systemctl start elasticsearch &&

# python
cd $WORKSPACE &&
anyenv install pyenv &&
source ~/.bash_profile &&
sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev &&
pyenv install $PYTHON_VERSION &&
pyenv local $PYTHON_VERSION &&
pip3 install --upgrade pip &&
pip3 install -r requirements.txt &&

# node
anyenv install ndenv &&
source ~/.bash_profile &&
ndenv install $NODE_VERSION &&
ndenv local $NODE_VERSION &&
npm install &&

# ruby
anyenv install rbenv &&
source ~/.bash_profile &&
sudo apt -y install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm3 libgdbm-dev &&
rbenv install $RUBY_VERSION &&
rbenv local $RUBY_VERSION &&
gem install bundler &&

# gems
sudo apt -y install libmysqlclient-dev qt5-default libqt5webkit5-dev gstreamer1.0-plugins-base gstreamer1.0-tools gstreamer1.0-x &&
bundle install --path $WORKSPACE/vendor/bundle &&

# thesis_data
tar -zxvf /vagrant/thesis_data.tar.gz -C $WORKSPACE &&

# create classifier
bundle exec rails runner 'CSVCreator.create' &&
cd $WORKSPACE/lib/select_lab &&
python3 createClassifier.py &&
cd $WORKSPACE &&

# database seed
bundle exec rails db:create &&
bundle exec rails db:migrate:reset &&
bundle exec rails db:seed_fu &&

# samba
sudo apt -y install samba &&
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.org &&
sudo sh -c "echo '[global]
        workgroup = Escapism
        server string = Escapism Development Server
        interfaces = 192.168.33.10/24
        bind interfaces only = yes
        security = user

        passdb backend = tdbsam

        map to guest = Bad User
        guest account = vagrant

[Escapism]
        comment = Escapism Development Workspace
        path = /home/vagrant/Escapism
        writable = yes
        guest ok = yes
        create mask = 0777
        directory mask = 0777
' > /etc/samba/smb.conf" &&
sudo systemctl enable smbd &&
sudo systemctl enable nmbd &&
sudo systemctl start smbd &&
sudo systemctl start nmbd &&

# bach_profile
echo 'PS1='\''\[\e]0;\u@\h: \w\a\]${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w$(__git_ps1 " (%s)")\[\033[00m\]\n\$ '\' >> ~/.bash_profile &&
RAILS_COMMAND_ALIAS='alias rails="bundle exec rails"' &&
echo "$RAILS_COMMAND_ALIAS" >> ~/.bash_profile &&
echo 'alias ls='\''ls -F --color'\' >> ~/.bash_profile &&
echo 'alias ll='\''ls -alF --color'\' >> ~/.bash_profile &&
source ~/.bash_profile
```