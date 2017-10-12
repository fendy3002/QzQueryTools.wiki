# Connection

A file contains collections of configuration in JSON format. The file is located at `./config/connections.js`.

The connections are formatted in array of JSON format. Each JSON object consist of those parameters:

- name: the name to display in screen
- driver: database driver, currently only support mysql
- port: database port, for mysql usually in 3306
- host: database host address
- db: database name
- username: connection username
- password: connection password, can be encrypted later
- timeout: default connection timeout. If empty, `defaultTimeout` value from `./config/config.js` will be used.