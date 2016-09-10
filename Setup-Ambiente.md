### Prerequisitos

* Ruby: 2.3.1
* Rails: 5.0.0
* PostgreSQL: 9.5.4
* NodeJS
* NPM

### Scripts

Una vez descargado el proyecto y teniendo instalado Ruby, correr:

```sh
$ sudo apt-get install libpq-dev
$ sudo apt-get install postgresql postgresql-contrib
$ sudo -u postgres createuser unix_user
$ sudo -u postgres createdb Creasic_development
$ sudo -u postgres createdb Creasic_test
$ sudo npm install -g bower
```

Para poder ejecutar comandos de Rails, se debe agregar la siguiente linea al .bashrc:

`echo "source \$HOME/.rvm/scripts/rvm" >> ~/.bashrc`

Al ser un proyecto Rails, se debe instalar las Gemas del proyecto:

```sh
$ gem install bundler
$ bundle install
$ rake bower:install
```

Inicializar el Server de Rails:

`rails s`

[¡Acceder a la App!](localhost:3000)

_TO DO: Hacer desaparecer los Warnings_

**Troubleshooting**:

Puede ser que sea necesario configurar el archivo: `/etc/postgresql/9.5/main/pg_hba.conf`

| TYPE   | DATABASE  | ADDRESS      | METHOD      |
| ------ |:---------:|:------------:| -----------:|
| local  | all       | postgres     | ident       |
| local  | all       |              | trust       | 
| host   | all       | 127.0.0.1/32 | trust       |
| host   | all       | ::1/128      | trust       |

y correr luego `sudo service postgresql restart`.

---

Al querer correr `rake bower:install`, puede llegar a salir `‘node’: No such file or directory`.

Correr: `sudo apt-get install nodejs-legacy`
