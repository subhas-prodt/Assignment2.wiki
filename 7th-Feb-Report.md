### Mysql Installation
```
$ sudo apt-get update
$ sudo apt-get install mysql-server
$ mysql_secure_installation 
```
### Moving the MySQL Data Directory
```
$ mysql -u root -p
mysql> select @@datadir; //This will give you the default mysql data directory location
```
Copy the existing database directory to the new location with rsync. Using the -a flag preserves the permissions and other directory properties, while-v provides verbose output so you can follow the progress.
`$ rsync -av /var/lib/mysql /app1 `
```
$ vim /etc/mysql/mysql.conf.d/mysqld.cnf
Add : datadir=/app1/mysql
$ vim /etc/apparmor.d/usr.sbin.mysqld 
Edit: #Allow data dir access
      /app1/mysql/ r,
      /app1/mysql/** rwk,
$ /etc/init.d/apparmor reload
$ systemctl start mysql
```
### Mysql command to create user
```
mysql > select Host,User from mysql.user;
mysql > create user 'subhas'@'localhost' identified by 'password';
mysql > drop user 'abc'@'localhost';
mysql > grant all on database.table to 'subhas'@'localhost' with grant option; 
```
### Mysql general query
The general query log is a general record of what MySQL Server is doing. It writes information to this log when clients connect or disconnect, including failed login attempts which often indicate brute-force attempts. 
General Query Log is disabled by default and you need to enable it in order to detect and block brute-force attacks on your MySQL server. 

`SET global general_log = 1;` //To enable general query, data location: inside data directory
### Mysql slow query
Slow queries can affect database performance and overall server performance. The slow query log feature in MySQL enables you to log queries that exceed a predefined time limit. This greatly simplifies the task of finding inefficient or time-consuming queries.

`SET GLOBAL slow_query_log = 'ON';` // data directory location, hostname-slow.log
### Mysql backup script
The script runs daily with the help of cron and also deletes the backup older than 30 days. Crontab: `01 01 * * * sh /app1/backup.sh`
```
#!/bin/bash

TODAY=`date +"%d%b%Y"`


DB_BACKUP_PATH='/app1'
MYSQL_HOST='localhost'
MYSQL_PORT='3306'
MYSQL_USER='root'
MYSQL_PASSWORD='prodt'
DATABASE_NAME='mysql'
BACKUP_RETAIN_DAYS=30   ## Number of days to keep local backup copy

mkdir -p ${DB_BACKUP_PATH}/${TODAY}

mysqldump -h ${MYSQL_HOST} \
   -P ${MYSQL_PORT} \
   -u ${MYSQL_USER} \
   -p${MYSQL_PASSWORD} \
   ${DATABASE_NAME} | gzip > ${DB_BACKUP_PATH}/${TODAY}/${DATABASE_NAME}-${TODAY}.sql.gz

##### Remove backups older than {BACKUP_RETAIN_DAYS} days  #####

DBDELDATE=`date +"%d%b%Y" --date="${BACKUP_RETAIN_DAYS} days ago"`

if [ ! -z ${DB_BACKUP_PATH} ]; then
      cd ${DB_BACKUP_PATH}
      if [ ! -z ${DBDELDATE} ] && [ -d ${DBDELDATE} ]; then
            rm -rf ${DBDELDATE}
      fi
fi
```
### Ansible Playbook for user creation with and without sudo access
```
---
- name: Playbook for user creation
  hosts: usergroup
  become: yes
  become_user: root

  tasks:
   - name: creating a normal user
     user:
      name: myuser1
      state: present

   - name: add line in visudo
     lineinfile:
        path: /etc/sudoers
        state: present
        regexp: '^%sudo'
        line: '%sudo ALL=(ALL) NOPASSWD: ALL'

   - name: create a sudo user
     user: name=mysudo group=sudo state=present
```
### Postgresql-10 installation
**Add PostgresSQL Repository to Ubuntu**
Run the commands below to add the repository key and the repository
```
$ wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
$ sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -sc)-pgdg main" > /etc/apt/sources.list.d/PostgreSQL.list'
```
**Update and Install PostgreSQL**
```
$ sudo apt update
$ sudo apt-get install postgresql-10
```
**Accessing PostgreSQL**
`sudo su -l postgres`
Then use psql command

### Postgresql backup script
Add the entry to crontab: `01 01 * * * sh backup.sh`
```
#!/bin/bash

name=`date +"%s - %A %d %B %Y @ %H:%M"`

pg_dump postgres > "/var/lib/postgresql/backup/$name-postgres.bak"

find /var/lib/postgresql/backup/ -type f -name '*.sql' -mtime +7 -exec rm {} \;
```