# Option 1:  Quickly launch  with Docker compose

[coming soon](#)

# Option 2:  Run public image

- Step 0: Does not forgot the [database inicialization](https://github.com/software-architect-tools/configurator/wiki/Database-initialization) before the startup of application

- Step 1: Using your own database configuration, execute:

```
docker run -d \
--name configurator \
-p 2708:2708 \
-e "CONFIGURATOR_DATABASE_HOST=10.11.12.13" \
-e "CONFIGURATOR_DATABASE_USER=root" \
-e "CONFIGURATOR_DATABASE_PASSWORD=changeme" \
-e "CONFIGURATOR_DATABASE_PORT=3306" \
-e "CONFIGURATOR_DATABASE_NAME=mydatabase" \
-e "API_KEY=changeme" \
-i -t jrichardsz/configurator:1.0.0
```

> note the use of a public docker image: **jrichardsz/configurator:1.0.0** 

---

# Option 3: Build and run your own image

- Just clone the repository and execute:

```sh
docker build --rm -t configurator:1.0.0 .
```
- Run you local image exact as **# Option 2** step but instead `jrichardsz/configurator:1.0.0` use `configurator:1.0.0`

