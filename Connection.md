# [[Wiki|Home]]/Connection

A file contains collections of database connection in JSON format. The file is located at `./config/connections.js`. It is advisable to restrict view this file for other user except `root` and `nodejs` user.

## Connection format

The connections are formatted in array of JSON format. Each JSON object consist of those parameters:

- name: the name to display in screen, must be unique
- driver: database driver, currently only support mysql
- port: database port, for mysql usually in 3306
- host: database host address
- db: database name
- username: connection username
- password: connection password, can be encrypted later
- timeout: default connection timeout. If empty, `defaultTimeout` value from `./config/config.js` will be used.

Example:

    [
        {
            "name" : "default",
            "driver" : "mysql",
            "port" : "3306",
            "host" : "localhost",
            "db" : "test",
            "username" : "root",
            "password" : "password",
            "timeout": 15000 // 15 seconds
        },
        {
            "name" : "local dev 2",
            "driver" : "mysql",
            "port" : "3307",
            "host" : "localhost",
            "db" : "test",
            "username" : "root",
            "password" : "password",
            "timeout": 15000 // 15 seconds
        }
    ]

<a name="encryption"></a>

## Encrypt / decrypt

Connection password can be protected by encrypting it. QzQueryTools provided a commands to encrypt / decrypt the password. The commands are:

- `node exec.js encrypt`
  
  To encrypt the password.

- `node exec.js decrypt`

  To decrypt the password.

- `node exec.js reencrypt`

  Encryption is based on `key` field in `./config/config.js`. Reencrypt will change the key value and re-encrypt connections password to new value.