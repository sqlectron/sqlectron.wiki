# Database servers file descriptor

This document provides information about the `json` file that stores all database servers settings defined by the user. The file described here will stored in the user's home directory `~/.sqlectron.json`.

## Structure (sample)

```json
{
  "servers": [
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

## json schema
```json
{
  "id": "http://some.site.somewhere/entry-schema#",
  "$schema": "http://json-schema.org/draft-04/schema#",
  "description": "schema for an fstab entry",
  "type": "object",
  "required": [ "servers" ],
  "properties": {
    "servers": {
      "type": "array",
      "uniqueItems": true,
      "items": {
        "type": "object",
        "oneOf": [
          { "$ref": "#/definitions/host" },
          { "$ref": "#/definitions/socketPath" },
        ]
      }
    }
  },
  "definitions": {
    "host": {
      "properties": {
        "name": { "type": "string" },
        "client": { "enum": [ "mysql", "postgresql" ] },
        "host": { "type": "string" },
        "port": { "type": "number" },
        "database": { "type": "string" },
        "user": { "type": "string" },
        "password": { "type": "string" },
        "ssh": { 
          "type": "object",
          "oneOf": [
            { "$ref": "#/definitions/sshPassword" },
            { "$ref": "#/definitions/sshPrivateKey" }
          ]
        }
      },
      "required": [ "name", "client", "host", "port", "database", "user", "password" ],
      "additionalProperties": false
    },
    "socketPath": {
      "properties": {
        "name": { "type": "string" },
        "client": { "enum": [ "mysql", "postgresql" ] },
        "socketPath": { "type": "string" },
        "database": { "type": "string" },
        "user": { "type": "string" },
        "password": { "type": "string" },
        "ssh": { 
          "type": "object",
          "oneOf": [
            { "$ref": "#/definitions/sshPassword" },
            { "$ref": "#/definitions/sshPrivateKey" }
          ]
        }
      },
      "required": [ "name", "client", "socketPath", "database", "user", "password" ],
      "additionalProperties": false
    },
    "sshPassword": {
      "properties": {
        "host": { "type": "string" },
        "port": { "type": "number" },
        "user": { "type": "string" },
        "password": { "type": "string" }
      },
      "required": [ "host", "port", "user", "password" ],
      "additionalProperties": false
    },
    "sshPrivateKey": {
      "properties": {
        "host": { "type": "string" },
        "port": { "type": "number" },
        "user": { "type": "string" },
        "privateKey": { "type": "string" }
      },
      "required": [ "host", "port", "user", "privateKey" ],
      "additionalProperties": false
    }
  }
}
```
