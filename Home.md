Welcome to the HappyCows wiki!

# Attempts at getting this running

So far unsuccessful, but here at least is documentation of what I've tried

1) Clone repo
2) Delete `package-lock.json` because `npm install` fails out of the box
3) `npm install` 
4) Fails seems to want `dotenv`, so `npm install --save-dev dotenv`
5) Fails because needs credentials for mysql database.  Create a database called `happycows` and put username/password into config/config.json in the section:

```
 "development": {  
    "username": "root", 
    "password": "password-goes-here",        
    "database": "happycows",    
    "host": "127.0.0.1",        
    "dialect": "mysql"
  },
```
6) Run `./bin/www` twice.   The first time, certain tables don't exist, and therefore the commands fail.  The second time, they do.
7) Try to open on `http://localhost:8001`.   Client id and client secret aren't defined so OAuth fails.  So we try again.
8) Create a Google OAuth Client id and Client Secret at: https://console.cloud.google.com/apis/credentials?pli=1

Put in urls like this:

* Authorized JavaScript origins: http://localhost:8001
* Authorized redirect URIs: http://localhost:8001/users/auth_callback

Get client id and client secret.   
9) Create .env file with this in it (substituting in correct client id and client secret)

10) First time you login, you'll be only a plain old user.  And since admin hasn't created any commons' yet, you wont be able to actually do anything.  Here's what you need to do to get started, i.e to hack your username into one that is an admin.  Note that I replaced the real token value in the table below with a fake one.

```
mysql> select * from users;
+----+-----------+----------+-----------------+------+--------------------------------------+---------------------+---------------------+
| id | firstName | lastName | email           | type | token                                | createdAt           | updatedAt           |
+----+-----------+----------+-----------------+------+--------------------------------------+---------------------+---------------------+
|  1 | Phill     | Conrad   | phtcon@ucsb.edu | user | this-is-a-fake-token-value-abcd1234  | 2021-03-19 00:19:03 | 2021-03-19 00:19:03 |
+----+-----------+----------+-----------------+------+--------------------------------------+---------------------+---------------------+
1 row in set (0.00 sec)

mysql> update users set type = "admin" where id=1;
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> select * from users;
+----+-----------+----------+-----------------+-------+--------------------------------------+---------------------+---------------------+
| id | firstName | lastName | email           | type  | token                                | createdAt           | updatedAt           |
+----+-----------+----------+-----------------+-------+--------------------------------------+---------------------+---------------------+
|  1 | Phill     | Conrad   | phtcon@ucsb.edu | admin | this-is-a-fake-token-value-abcd1234  | 2021-03-19 00:19:03 | 2021-03-19 00:19:03 |
+----+-----------+----------+-----------------+-------+--------------------------------------+---------------------+---------------------+
1 row in set (0.00 sec)

mysql> 
```