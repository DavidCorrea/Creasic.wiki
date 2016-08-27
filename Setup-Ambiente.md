**TO DO**: Mejorar como presentar la información de esta página.

- Ruby 2.3.1
- Rails 5.0.0
- `sudo apt-get install libpq-dev`
- `sudo apt-get install postgresql postgresql-contrib`
- `sudo apt-get install nodejs`
- `sudo -u postgres createuser _unix_user_`
- `sudo -u postgres createdb Creasic_development`

En `/etc/postgresql/9.5/main/pg_hba.conf`:

* `local   all             postgres                                ident`
* `local   all             all                                     trust`
* `host    all             all             127.0.0.1/32            trust`
* `host    all             all             ::1/128                 trust`

- `sudo service postgresql restart`
- `echo "source \$HOME/.rvm/scripts/rvm" >> ~/.bashrc`
- `gem install bundler`
- `bundle install`
- `rails s`