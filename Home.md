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