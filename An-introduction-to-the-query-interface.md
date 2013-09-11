The Query class is the focal point of the nfldb Python module, as it provides 
an interface to quickly search nfldb's database and return results in 
convenient Python types.

Before we get started, please *briefly familiarize yourself* with the
[API for the Query class](http://pdoc.burntsushi.net/nfldb#nfldb.Query). 
Namely, get a feel for the methods available and get your juices flowing by 
reading a few of the examples.


### Getting started

Before we can use the Query class, we first need to connect to the nfldb 
database. If you've followed the [installation 
instructions](https://github.com/BurntSushi/nfldb/wiki/Installation) 
successfully, then the following Python program should run successfully:

```python
import nfldb
db = nfldb.connect()
```

The
[nfldb.connect](http://pdoc.burntsushi.net/nfldb#nfldb.connect)
function will read your configuration file, connect to the database, perform 
any available schema upgrades to your database and return a handle to the 
database. `nfldb.connect` can also take specific connection information if you 
don't want to use a configuration file.

The next step is running a successful query. The
[nfldb.Query](http://pdoc.burntsushi.net/nfldb#nfldb.Query)
constructor takes a `db` parameter that it uses to connect to the database.
Search criteria can then be specified with the following methods:
[game](http://pdoc.burntsushi.net/nfldb#nfldb.Query.game),
[drive](http://pdoc.burntsushi.net/nfldb#nfldb.Query.drive),
[play](http://pdoc.burntsushi.net/nfldb#nfldb.Query.play),
[player](http://pdoc.burntsushi.net/nfldb#nfldb.Query.player) or
[aggregate](http://pdoc.burntsushi.net/nfldb#nfldb.Query.aggregate).
Once criteria have been specified, results can be retrieved with one of the 
following methods:
[as_games](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_games),
[as_drives](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_drives),
[as_plays](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_plays),
[as_play_players](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_play_players),
[as_players](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_players) or
[as_aggregate](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_aggregate).

If all is well, then the following should print the first four preseason games 
of the 2013 season for the Patriots:

```python
import nfldb
db = nfldb.connect()

q = nfldb.Query(db)
q.game(season_year=2013, season_type='Preseason', team='NE')
for g in q.as_games():
    print g
```

And the output:

```
[andrew@Liger nflgame] python2 scratch.py 
Preseason 2013 week 1 on 08/09 at 07:30PM, NE (31) at PHI (22)
Preseason 2013 week 2 on 08/16 at 08:00PM, TB (21) at NE (25)
Preseason 2013 week 3 on 08/22 at 07:30PM, NE (9) at DET (40)
Preseason 2013 week 4 on 08/29 at 07:30PM, NYG (20) at NE (28)
```

From here on out, examples will omit the first two lines that import nfldb and 
connect to the database.

