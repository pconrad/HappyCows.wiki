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