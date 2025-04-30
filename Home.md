# Setup Docker
You're on your own. Good luck.

# Docker Compose files
The DTO viewer project comes with three docker-compose.yml files. 

The first is docker-compose.yml. This is the production webserver docker compose file, don't mess with it. It can be used to start a local webserver that connects to the production database, which is used to run Django scripts on the production database to load data.

The second is docker-compose-local.yml. This is for a local webserver with a local postgres database. This is used for a completely self-contained version of the application for testing and development.

Opening the compose file will provide a list of environment variables you'll need to gather in order to care a python virtual environment in PyCharm.

E.g
```
      - "SECRET_KEY=${SECRET_KEY}"
      - "DJANGO_LOG_FILE=${DJANGO_LOG_FILE}"
      - "DJANGO_SETTINGS_MODULE=${DJANGO_SETTINGS_MODULE}"
      - "DJANGO_LOG_LEVEL=${DJANGO_LOG_LEVEL}"
      - "PGUSER=${PGUSER}"
      - "PGPASSWORD=${PGPASSWORD}"
      - "PGDATABASE=${PGDATABASE}"
      - "POSTGRES_USER=${POSTGRES_USER}"
      - "POSTGRES_PASSWORD=${POSTGRES_PASSWORD}"
      - "POSTGRES_DB=${POSTGRES_DB}"
      - "POSTGIS_ADDR=${POSTGIS_ADDR}"
      - "POSTGIS_PORT=${POSTGIS_PORT}"
```

# Create the Virtual Environment
1. Make sure Docker Desktop is running in the background.
2. Select File > Settings > Project: digital_twin_ocean > Python Interpreter
![image](https://github.com/user-attachments/assets/0586d70d-40d6-4b6f-ac2a-74db0dd9783c)

3. Select "Add Interpreter" > "On Docker Compose"
![image](https://github.com/user-attachments/assets/0fc07d39-a6d9-47ef-adb6-78c6a5632da8)

4. Setup the Docker Compose Target:
  * Set the approprate docker compose file depending on if you're just creating a local webserver or if you're creating a webserver and local postgres database.
  * It helps to set the Project Name to either 'dto-remote' or 'dto-local' to determine later which compose file a docker container is for.
  * Then you have to set the environment variables. I've found this is easiest done by creating a semicolon separated list in a text editor and pasting it into the Environment Variables field, but you can create them one at a time. Do not surround the values in quotations.
  * **Note:** It is very important to set the environment variables here because in the next step PyCharm will download the image (if it hasn't already been downloaded) and then setup the docker volume and containers which will fail without the proper environment variables.
  * this is a sample string for environment variables for a local environment, the PostGres values are taken from the documentation for the [Dockerhub PostGres distribution](https://hub.docker.com/_/postgres): `DJANGO_LOG_FILE=error.log;DJANGO_LOG_LEVEL=DEBUG;DJANGO_SETTINGS_MODULE=config.django.local;PGDATABASE=postgres;PGPASSWORD=postgres;PGUSER=postgres;POSTGIS_ADDR=dto-postgis;POSTGIS_PORT=5432;POSTGRES_DB=postgres;POSTGRES_PASSWORD=postgres;POSTGRES_USER=postgres;SECRET_KEY=secret`
![image](https://github.com/user-attachments/assets/97a5fa6a-f57f-4bd9-b825-f3345ebffc4d)

