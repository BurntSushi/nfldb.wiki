This is a guide for setting up `postgresql` on an Ubuntu system (which does not use ```systemd```). It may vary a bit depending on your software versions, but hopefully it is close enough to get you started. To reduce duplication, I have removed most of the text before and after the instructions, since it applies to all linux distros, and have also removed notes about Windows or Mac installation, as the point of this wiki is to be Ubuntu-specific (though my guess would be it applies to most Debian-based systems). Thus, please start your installation by reading the beginning of the main [installation wiki](https://github.com/BurntSushi/nfldb/wiki/Installation).

**It is important that you install the database before the nfldb Python 
module**. This is to prevent nfldb from accidentally creating an empty database 
and inserting all of the data via the `nfldb-update` script. While this will 
work, it will take considerably longer than importing a ready-made database.


## A note about users

Many of the bash commands below need to be run as a specific user (i.e., `root` or `postgres`). To run a single command as root, start that line with `sudo`. To run a single command as `postgres`, precede it with `sudo -u postgres`.

For convenience, you can also run all commands as `postgres` by typing:

    sudo su - postgres

You should note the bash prompt change as a result.


## Setting up the nfldb database

If you don't already have PostgreSQL installed on your system, [you will need 
to install it](https://wiki.postgresql.org/wiki/Detailed_installation_guides). There are specific Ubuntu installation [instructions](https://help.ubuntu.com/community/PostgreSQL), but it should be as simple as running the following command as `root`.

    apt-get install postgresql postgresql-contrib


### Creating a database

Once PostgreSQL is installed, you will need to add a new database that you can 
import nfldb into. On Ubuntu, here are the rough steps that I followed:

As `root`:

    mkdir /var/lib/postgresql/data
    chown -c -R postgres:postgres /var/lib/postgresql

Start the postgresql server, login as `postgres` and set an encrypted password (the single quotes DO need to surround your password):

    service postgresql enable
    service postgresql restart
    psql -U postgres
    # ALTER ROLE postgres WITH ENCRYPTED PASSWORD 'choose a superuser password';

_If you get an error about the lock file when you try to restart_ (I did not, but my friend did), you might need to run this command as `root`:

    chown -R postgres:postgres /var/run/postgresql/

Now edit `/etc/postgresql/9.1/main/pg_hba.conf` (as `root` or as `postgres`) replacing `9.1` with whatever you postgres version is and find the line that reads:

    local    all    all    peer

And change `peer` to `md5`.

Then restart:

    service postgresql restart

Create a new user for your nfldb database:

    createuser -U postgres -E -P nfldb

Enter the new user's password twice and then enter the password for postgres
(that you set above with the `ALTER ROLE ...` SQL command). The -E parameter 
specifies that the password should be encrypted. The user does not need to be a superuser, nor do they need to be able to create new roles. I said that they should be allowed to create new databases, but to be honest I'm not sure if that matters or not.

Create a database with the same name as the user (you will have to enter the
password for the postgres user again):

    createdb -U postgres -O nfldb nfldb

And enable the `fuzzystrmatch` extension so that you can do fuzzy player 
searching with 
[player_search](http://pdoc.burntsushi.net/nfldb#nfldb.player_search):

    psql -U postgres -c 'CREATE EXTENSION fuzzystrmatch;' nfldb

Note that the above command requires superuser access, which is what the
`-U postgres` is for (it logs in as the `postgres` user).

You should now be able to login as that user and connect to `nfldb`:

    psql -U nfldb nfldb


### Importing the nfldb database

[Download a zip file of the SQL to create the 
database](http://burntsushi.net/stuff/nfldb/nfldb.sql.zip).
Unzip it with whatever utility you like. Once **you've unzipped the downloaded 
file**, you can import it into the database you created in the previous step:

    psql -U nfldb nfldb < nfldb.sql

Depending on your machine, this step may take a while. On my considerably beefy 
machine, it takes a couple minutes. (Most of the time is spent creating 
indexes.)

To make sure it worked, try connecting to the database and viewing the list
of tables:

    [andrew@Liger nfldb] psql -U nfldb nfldb
    psql (9.2.4)
    Type "help" for help.
    
    nfldb=# \d
               List of relations
     Schema |    Name     | Type  | Owner  
    --------+-------------+-------+-------
     public | drive       | table | nfldb
     public | game        | table | nfldb
     public | meta        | table | nfldb
     public | play        | table | nfldb
     public | play_player | table | nfldb
     public | player      | table | nfldb
     public | team        | table | nfldb
    (7 rows)

If you're a Windows user, you'll need to look for a way to import a SQL file
into an empty database. Note that you **still need to unzip the downloaded file 
first.**


## Installing the nfldb Python module

If you've made it this far, congratulations&mdash;the hard part is over!
The `nfldb` Python module should be installed through `pip` from
[PyPI](https://pypi.python.org):

    pip2 install nfldb

It will automatically install dependencies for you (which include `nflgame`,
`psycopg2`, `pytz` and `enum34`). As a matter of personal preference, I installed it with the `--user` flag (as my normal user, not as `root` or `postgres`). Without that flag, you may need to install as `root`.

If you don't have `pip` on your machine, then you should first make sure that 
Python 2.7.x is installed (and **not** Python 3.x). Then, to install `pip`, 
follow the instructions in this
[StackOverflow answer](http://stackoverflow.com/a/12476379/619216).

Note that [nfldb's PyPI page](https://pypi.python.org/pypi/nfldb) also 
has a download link to a Windows installer that might work for you if you 
already have Python installed on your system. However, I don't believe it will
automatically install dependencies for you. Your best bet, I think, is to get
`pip` working on your machine.


### Configuring nfldb

Once the nfldb Python module is installed, only one step remains: we need to 
tell nfldb how to connect to the database you created earlier. You'll need
to find the default configuration file that was installed with nfldb, or use the sample in the [repository](https://github.com/BurntSushi/nfldb/blob/master/config.ini.sample). On Unix
based systems, it will probably be in one of these locations:

    /etc/xdg/nfldb/config.ini.sample
    /usr/share/nfldb/config.ini.sample
    /usr/local/share/nfldb/config.ini.sample

If you used the `--user` flag with your pip install, it should be here:

    ~/.local/share/nfldb/config.ini.sample

If you can't find it, use the `locate` command. If that doesn't show up, then run `updatedb` as `root` and try to `locate` again. You should copy the file into your default configuration directory and name it 
`config.ini`:

    mkdir -p $HOME/.config/nfldb
    cp .local/share/nfldb/config.ini.sample ~/.config/nfldb/config.ini

Once you have a `config.ini` file (and ***not*** a `config.ini.sample` file),
open it with your favorite text editor and fill in the information. If you've
followed the above instructions, then the only thing you must change is the
`password` setting. You may also want to change the `timezone` setting
or else game times will not be correct for you.


## Testing that nfldb is installed and working

The remainder of the instructions should be platform-independent, so please finish the process on the main [installation wiki](https://github.com/BurntSushi/nfldb/wiki/Installation)