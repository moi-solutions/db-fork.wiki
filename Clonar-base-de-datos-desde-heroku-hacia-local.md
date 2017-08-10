La clonación de la base de datos en heroku hacia la local es el primer paso para el lanzamiento del sitio local.

> El comando **heroku** requiere [**heroku-cli**](https://devcenter.heroku.com/articles/heroku-cli) y permiso en el repositorio **gandalf-dev**.

## Creación de respaldo:

    $ heroku pg:backups:capture --app gandalf-dev

## Descargar archivo de respaldo

    $ heroku pg:backups:download --app gandalf-dev

Con esto tendremos un archivo llamado **latest.dump**, que es el respaldo de la base de datos que está en heroku.

## Importar la base de datos en Mac OS

> Requiere [PostgresApp](https://postgresapp.com/) instalado.

Primero debes crear una base de datos llamada **development** en tu instancia de postgres local, para crear la base de datos usa el comando siguiente:

    $ /Applications/Postgres.app/Contents/Versions/9.6/bin/createdb development -h localhost -U postgres -w

El siguiente paso es importar el respaldo a la base de datos **development**, lo conseguimos con el comando siguiente:

    $ /Applications/Postgres.app/Contents/Versions/9.6/bin/pg_restore --verbose --clean --no-acl --no-owner -h localhost -U postgres -d development latest.dump

Cuando el proceso termine tendrás una copia exacta de la base de datos que esta en heroku hacia tu local.

> Habrán algunas alertas, pero debes ignorarlas. 

## Importar la base de datos en Ubuntu

    $ /usr/bin/pg_restore --verbose --clean --no-acl --no-owner --no-password -h localhost -U postgres -d development latest.dump