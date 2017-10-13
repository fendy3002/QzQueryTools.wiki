# [Wiki](../)/AppConfig

General application configuration, located in `./config/config.js`. It is advisable to restrict view this file for other user except `root` and `nodejs` user. 

The configuration parameters are: 

- port

  Node.js target port to run app. Default `3000`.

- key
  
  App key used for password [encryption](./Connection#encryption). Can be automatically generated during [encryption](./Connection#encryption).

- lockConnection

  App can lock database [connection](./Connection) so that it cannot be changed by user on screen. Fill with connection name to lock. Leave empty if you want connection able to be changed.

- defaultTimeout

  Database connection timeout default value. If the timeout from both [query](./Query) and [database connection](./Connection) are both empty, this value will be used. In milisecond, default is `15000` (15 seconds).