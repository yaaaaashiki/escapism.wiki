Execute the following command (only ubuntu16.04)
```
sudo apt install libmysqlclient-dev
```

Execute the following shell script
```
bin/create_database_yml/development/create.sh
```

If you set password of root user of MySql, describe password in config/database.yml created the above script executation.
```
...

password: (password of root user)
...
```
That's all!