Installing nfldb is a two step process. The first step is to install PostgreSQL 
on your system and import a nfldb database. The second step is to install
the nfldb Python module so that you can interface conveniently with the 
database installed in step one.

Note that this means that the name `nfldb` actually refers to two separate and 
distinct things: the database schema with the NFL data contained inside a
database with that schema, and the Python code that is used to update and query 
that data. In particular, the Python code is **not strictly necessary**. You 
could import the database and query it with any tool you like. However, the 
nfldb module provides several important things:

* A `nfldb-update` script that imports data from `nflgame` and efficiently 
  updates the database with data from active games.
* Convenient Python types for representing data in the database.
* Automatic schema migrations when the schema is changed.
* A convenient query interface for quickly searching the data in the database 
  without having to write any SQL.

Therefore, I strongly encourage the use of the nfldb Python module with the 
nfldb database schema.

One last note before we begin: I am not a Windows user and have therefore not 
devoted any significant resources to making this guide friendly for Windows 
users. I wholeheartedly welcome contributions to make this guide more Windows 
(or Mac) friendly.


## Importing the nfldb database

If you don't already have PostgreSQL installed on your system, [you will need 
to install it](https://wiki.postgresql.org/wiki/Detailed_installation_guides).

Once it's installed, you will need to add a new database that you can import
nfldb into. On Linux with systemd, these are the rough steps that I
tend to follow:

As `root`:

    systemd-tmpfiles --create postgresql.conf
    mkdir /var/lib/postgres/data
    chown -c -R postgres:postgres /var/lib/postgres

As Linux user `postgres`:

    # This makes sure all databases use UTF-8 by default.
    initdb -D /var/lib/postgres/data --locale=en_US.UTF-8 --encoding=UNICODE

Start the postgresql server, login as postgres and set an encrypted password:

    systemctl enable postgresql
    systemctl start postgresql
    psql
    # ALTER ROLE postgres WITH ENCRYPTED PASSWORD 'choose a superuser password';

Now edit `/var/lib/postgres/data/pg_hba.conf` (as `root` or as `postgres`) and 
change all instances of `trust` to `md5`. Restart postgresql:

    systemctl restart postgresql

Create a new user for your nfldb database:

    createuser -U postgres -E -P nfldb

Enter the new user's password twice and then enter the password for postgres
(that you set above with the `ALTER ROLE ...` SQL command). The -E parameter 
specifies that the password should be encrypted.

Create a database with the same name as the user (you will have to enter the
password for the postgres user again):

    createdb -U postgres -O nfldb nfldb

You should now be able to login as that user:

    psql -U nfldb


