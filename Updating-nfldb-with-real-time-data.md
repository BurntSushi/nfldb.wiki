Whenever you want to update your database, run the following command:

    nfldb-update

After it terminates, if there were no errors, your database will be completely 
up to date with current game data. To continue updating your database, you can 
set up a [cronjob](https://wiki.archlinux.org/index.php/Cron#Basic_commands)
or [schedule a task on 
Windows](http://windows.microsoft.com/en-us/windows7/schedule-a-task). 
Alternatively, put it in a loop with a pause after each call (this only
works in a Unix-like environment with a bash-like shell):

    while true; do
      nfldb-update
      sleep 15
    done

Which runs `nfldb-update` in 15 second intervals. Doing it any faster than this 
is wasteful, since the data source on NFL.com is only updated (roughly) every 
15 seconds.


### The grimy details

All data in `nfldb` is retrieved via 
[nflgame](https://github.com/BurntSushi/nflgame), which queries a JSON feed on 
NFL.com that is updated approximately every 15 seconds. Those data updates can 
be inserted in your `nfldb` database by running the `nfldb-update` command.

**Warning**: `nfldb-update` can be run on **any** database, including
an empty one; however, you should not initially load your database with
`nfldb-update` since it will be very slow. Instead, please refer to the
[installation](https://github.com/BurntSushi/nfldb/wiki/Installation)
guide for details on how to setup your database.

Running `nfldb-update` on a populated database **will only update data that has 
changed on NFL.com**, which means that it is typically very fast. 
`nfldb-update` will also update your player database periodically with 
up-to-date meta data (like team, position, etc.). If there are no new updates 
available, then `nfldb-update` will not modify your database (which makes it 
idempotent). Finally, `nfldb-update` acquires a write lock on each table, which 
means that it is the only program that can write to the database while it is 
running. (Other programs can still query the database while `nfldb-update` is 
running.) This means that it is actually permissible to have multiple
instances of `nfldb-update` running simultaneously on the same database;
they will not conflict with each other. (Although I can't currently think of
why you would want to do that.)

