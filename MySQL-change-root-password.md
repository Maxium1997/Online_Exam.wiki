1. sudo /usr/local/mysql/support-files/mysql.server stop`關掉MySQL`
1. cd /usr/local/mysql/bin/`進入到mysql目錄內`
1. sudo su`進入superuser do`
1. ./mysqld_safe --skip-grant-tables &`以安全模式啟動mysql`
1. ./mysql`進入mysql命令執行列`
1. use mysql;`開始重置密碼`
1. update user set authentication_string=''  where user='root';`將之前密碼清空`
1. flush privileges;`刷新`
1. ALTER user 'root'@'localhost' IDENTIFIED BY 'newpassword';`設置新密碼`
1. flush privileges;`刷新`
1. quit;`退出`
1. exit;`退出`
1. sudo /usr/local/mysql/support-files/mysql.server start`啟動MySQL`


## Howard version

#### Stop mysql
```bash
mysql.server stop
```

#### Run the server in safe mode
```bash
mysqld_safe --skip-grant-tables &
```

#### Access mysql
```bash
mysql -u root
```

#### Make login root don't need password
```mysql
UPDATE mysql.user SET authentication_string=null WHERE User='root';

FLUSH PRIVILEGES;

exit;
```

#### Reaccess mysql
```bash
mysql -u root
```

#### Set new password
```mysql
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'yourpassword';

exit;
```

#### Restart your mysql
```bash
mysql.server restart
```

### You can use your new password to login now