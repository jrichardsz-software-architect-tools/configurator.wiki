
## Database initialization

If you don't have mysql, you could use docker :D

```sh
docker run -d -p 3306:3306 --name mysql  \
-e MYSQL_ROOT_PASSWORD=woofwoofwoof  \
mysql:5.7 --character-set-server=utf8 --collation-server=utf8_general_ci
```

After thath execute this sql [script](https://github.com/software-architect-tools/configurator/blob/master/database/ddl.sql) using some mysql IDE like [dbeaver](https://dbeaver.io).