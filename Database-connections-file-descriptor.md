# Database connections file descriptor

This document provides information about the `json` file that stores all database connections settings defined by the user. The file described here will stored in the user's home directory `~/.sqlectron.json`.

## Structure (sample)

```json
{
  "connections": [
    {
      "name": "my mysql db",
      "client": "mysql",
      "host": "10.3.4.1",
      "port": 3306,
      "socketPath": "/path/to/mysql.sock",
      "database": "my_db",
      "user": "my_user",
      "password": "my_password",
      "ssh": {
        "host": "my_db.mysqlhost.com",
        "port": 22,
        "user": "root",
        "password": "ASfds123",
        "privateKey": "/Users/name/.ssh/id_rsa"
      }
    }
  ]
}
```


