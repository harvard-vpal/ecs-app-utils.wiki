Only somewhat related to functionality in ecs-app-utils, but keeping here until I find a better place for these notes.

## Migration prep

Testing migrations locally on restored database data may be a good idea before executing migration on remote dbs. 

#### Install `psql` client
Depending on OS:
* `sudo yum install postgresql96`
* `apt-get install postgresql-client-9.6`


#### Create db backup file from remote db
Dumps bridge-prod db to custom-format dump file `bridge_prod_1.0.1_20181211.dump`.

```
# interactively prompts for password before running
pg_dump \
   -Fc bridge_prod > bridge_prod_1.0.1_20181211.dump \
   --host=mydb.asdfadfa.us-east-1.rds.amazonaws.com \
   --port=5432 \
   --username=user \
   --password
```

#### Populate local database from backup file
Assumes database is available locally on port 5430. Prefer to manually drop and recreate database rather than using (--clean and --create options).
```
pg_restore \
  --no-acl --no-owner \
  --dbname=bridge_db \
  --username=bridge \
  --password \
  --port=5430 \
  < bridge_prod_1.0.1_20181211.dump
```

#### Fake apply migration
Likely not needed, but just in case
```
python manage.py migrate --fake module 0005
```

#### Run target migration locally
Recommend setting up service configuration defined in docker-compose file located in configuration root, and mounting in migration folder as a volume.

```
docker-compose run ... python manage.py migration module 0005a
```

## Migrating remote db
Once verifying target migration on database copy, we can apply migration to the target database.

Example: open shell using v.1.0.1 app image against remote dev database. Ensure image is already built, with the new migrations available if needed.

```
# TODO example docker-compose.yml service snippet including hard coded image version and volume mount

services:
    ...
    dev:
        image: ${APP_IMAGE}:2.9.0
        volumes:
        # mount AWS credential info from host (usually needed for getting ssm params in settings)
            - ${HOME}/.aws/credentials:/root/.aws/credentials
    environment:
        # use custom settings file
        - DJANGO_SETTINGS_MODULE=config.settings.custom
        # secret variable locations interpolated by ssm-env
        - SECRET_KEY=ssm:///engine/dev/SECRET_KEY
        - DATABASE_CONNECTION=ssm:///engine/dev/DATABASE_CONNECTION
        # ssm-env config
        - AWS_REGION=us-east-1
```
Recommend using service configuration defined in docker-compose file located in configuration root, and mounting in migrations as a volume.

```
# TODO example docker-compose command to run service
docker-compose run ...
```

Typically, migration would be followed by using ecs-utils CLI to update services to new app version
```
bin/deploy apply --env dev --tag 1.1.0
```


