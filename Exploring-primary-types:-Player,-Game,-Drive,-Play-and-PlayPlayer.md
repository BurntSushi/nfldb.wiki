One of the main features of nfldb is to provide convenient types for 
representing data in the database. As a general rule, each table in the 
database corresponds to a single class in 
[nfldb/types.py](../blob/master/nfldb/types.py) and *each row* in that table 
corresponds to a single *instance* of that table's class.

For example, if we get the games played in week 1 of the 2013 season, the 
return value of
[as_games](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_games)
is a *list of instances of the Game class*. (Or equivalently, *Game objects*.)
We can demonstrate this with an example by inspecting the type of the return 
value:

```python
q = nfldb.Query(db)
q.game(season_year=2013, season_type='Regular', week=1)
games = q.as_games()
print type(games[0])
```

And the output is:

```bash
[andrew@Liger nflgame] python2 scratch.py
<class 'nfldb.types.Game'>
```

We can go a little further and use `dir(games[0])` to look at the available 
attributes:

```bash
[andrew@Liger nflgame] python2 scratch.py
['__class__', '__delattr__', '__doc__', '__format__', '__getattribute__', 
'__hash__', '__init__', '__module__', '__new__', '__reduce__', '__reduce_ex__', 
'__repr__', '__setattr__', '__sizeof__', '__slots__', '__str__', 
'__subclasshook__', '_as_sql', '_db', '_drives', '_from_nflgame', 
'_from_schedule', '_row', '_save', '_sql_columns', '_sql_derived', 
'_sql_fields', '_table', 'away_score', 'away_score_q1', 'away_score_q2', 
'away_score_q3', 'away_score_q4', 'away_score_q5', 'away_team', 
'away_turnovers', 'day_of_week', 'drives', 'finished', 'from_id', 'from_row', 
'gamekey', 'gsis_id', 'home_score', 'home_score_q1', 'home_score_q2', 
'home_score_q3', 'home_score_q4', 'home_score_q5', 'home_team', 
'home_turnovers', 'loser', 'play_players', 'players', 'plays', 'season_type', 
'season_year', 'start_time', 'time_inserted', 'time_updated', 'week', 'winner']
```

While the `dir` function is useful for such things, nfldb has comprehensive API 
documentation that includes instance variables like `day_of_week` or 
`home_team`. You can view documentation for each attribute in the
[documentation for the Game 
class](http://pdoc.burntsushi.net/nfldb#nfldb.Game).
(Note that attributes starting with an underscore are not part of the public 
interface and should not be used.)

You can do similar things for the other `as_*` methods of the query interface. 
The following is a list of all the `as_*` methods with a link to the API 
documentation for the types of objects they return:

* [as_players](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_players)
  returns a list of
  [Player](http://pdoc.burntsushi.net/nfldb#nfldb.Player) objects.
* [as_games](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_games)
  returns a list of
  [Game](http://pdoc.burntsushi.net/nfldb#nfldb.Game) objects.
* [as_drives](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_drives)
  returns a list of
  [Drive](http://pdoc.burntsushi.net/nfldb#nfldb.Drive) objects.
* [as_plays](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_plays)
  returns a list of
  [Play](http://pdoc.burntsushi.net/nfldb#nfldb.Play) objects.
* [as_play_players](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_play_players) 
  returns a list of 
  [PlayPlayer](http://pdoc.burntsushi.net/nfldb#nfldb.PlayPlayer) objects.
* [as_aggregate](http://pdoc.burntsushi.net/nfldb#nfldb.Query.as_aggregate) 
  returns a list of 
  [PlayPlayer](http://pdoc.burntsushi.net/nfldb#nfldb.PlayPlayer) objects.

**Whenever you need to access data in the database, the aforementioned methods 
in the query interface should be the primary means of getting that data**. This 
is primarily because some of the `as_*` methods (like `as_plays` and 
`as_aggregate`) are optimized to be fast in the presence of a lot of data. 
Also, I believe the query interface is convenient for common use cases.

However, it is not mandatory to use the query interface. The rest of this 
article will be dedicated to accessing data *without* the query interface (or, 
at most, with help from the query interface). Since the query interface is 
meant to be fast and hide the details of writing SQL, this necessarily includes 
a discussion on performance and sometimes writing SQL by hand.


### Looking up data by primary key

Sometimes you just want to examine a particular data point like a single game. 
Each primary type in nfldb comes with a `from_id` static function that allows 
you to fetch a single row from the corresponding table by using its primary key 
identifier.

For example, for games, you can use the
[Game.from_id](http://pdoc.burntsushi.net/nfldb#nfldb.Game.from_id)
function to retrieve one game using its GSIS identifier:

```python
ne_buf = nfldb.Game.from_id(db, '2013090800')
print ne_buf
```

And the output is:

```bash
[andrew@Liger nflgame] python2 scratch.py
Regular 2013 week 1 on 09/08 at 01:00PM, NE (23) at BUF (21)
```

Note that each of the `from_id` functions takes a database and a value 
corresponding to a row's primary key value. For example, for drives, the 
primary key is the combination of the GSIS identifier and the drive sequence 
number.


### Walking the hierarchy of data

If you haven't read the
[article describing the data model](The-data-model)
or haven't
[perused the entity-relationship diagrams](The-data-model#er-diagrams),
you should do so now. In particular, pay attention to the relationships modeled 
in the ER diagrams.

The relationships modeled in the ER diagram imply a *hierarchy* of data between 
entities. For example, games contain drives, drives contain plays. The reverse 
is also true: each play belongs to a drive and each drive belongs to a game.

There are other hierarchies too. For example, a play contains zero or more 
player statistics where each player statistic corresponds to a single player. 
Said differently, each play contains zero or more players.

All of these relationships are manifest in the attributes of the types 
described earlier. For example, if you have a `Game` object, then you can
access the drives of that game via the
[drives](http://pdoc.burntsushi.net/nfldb#nfldb.Game.drives)
attribute:

```python
q = nfldb.Query(db)
q.game(season_year=2013, season_type='Regular', week=1, team='NE')
ne_buf = q.as_games()[0]
for drive in ne_buf.drives:
    print drive
```

And the output is:

```bash
[andrew@Liger nflgame] python2 scratch.py
[Punt        ] NE  from OWN 14 to OPP 44 (lasted 02:55 - Q1 15:00 to Q1 12:05)
[Fumble      ] BUF from OWN 10 to OWN 11 (lasted 00:32 - Q1 12:05 to Q1 11:33)
[Touchdown   ] NE  from OPP 16 to OPP 9  (lasted 00:47 - Q1 11:33 to Q1 10:46)
...
```

The `drives` attribute is implemented as a
[Python property](http://docs.python.org/2/library/functions.html#property),
which means that accessing it actually calls a method, but that fact is hidden 
from you. Namely, it would be very expensive to populate *every* game object 
with every drive every time a game object is created. Instead, the `drives` 
property will fetch drives from the database *only when it is first accessed*. 
Therefore, if you never need the drives for a particular game, you don't need 
to pay the cost of fetching them. Of particular note is that the cost is only 
paid *once* for each object. So if you do:

```python
drives = game.drives
again = game.drives
```

then only the first access of `game.drives` will query the database. Subsequent 
accesses will return the same data immediately from a cache.

As you might have guessed, `drives` is not the only property like this. There 
are many others that are designed to let you walk the hierarchy of data. The 
following table shows all of them.

Type | Relationship | Attribute | Return type
--- | --- | --- | ---
[Game](http://pdoc.burntsushi.net/nfldb#nfldb.Game) | has many | [drives](http://pdoc.burntsushi.net/nfldb#nfldb.Game.drives) | list of [Drive](http://pdoc.burntsushi.net/nfldb#nfldb.Drive)
[Game](http://pdoc.burntsushi.net/nfldb#nfldb.Game) | has many | [plays](http://pdoc.burntsushi.net/nfldb#nfldb.Game.plays) | list of [Play](http://pdoc.burntsushi.net/nfldb#nfldb.Play)
[Game](http://pdoc.burntsushi.net/nfldb#nfldb.Game) | has many | [play_players](http://pdoc.burntsushi.net/nfldb#nfldb.Game.play_players) | list of [PlayPlayer](http://pdoc.burntsushi.net/nfldb#nfldb.PlayPlayer)
[Game](http://pdoc.burntsushi.net/nfldb#nfldb.Game) | has many | [players](http://pdoc.burntsushi.net/nfldb#nfldb.Game.players) | list of pairs (team_name, [Player](http://pdoc.burntsushi.net/nfldb#nfldb.Player))
[Drive](http://pdoc.burntsushi.net/nfldb#nfldb.Drive) | belongs to a | [game](http://pdoc.burntsushi.net/nfldb#nfldb.Drive.game) | a [Game](http://pdoc.burntsushi.net/nfldb#nfldb.Game)
[Drive](http://pdoc.burntsushi.net/nfldb#nfldb.Drive) | has many | [plays](http://pdoc.burntsushi.net/nfldb#nfldb.Drive.plays) | list of [Play](http://pdoc.burntsushi.net/nfldb#nfldb.Play)
[Drive](http://pdoc.burntsushi.net/nfldb#nfldb.Drive) | has many | [play_players](http://pdoc.burntsushi.net/nfldb#nfldb.Drive.play_players) | list of [PlayPlayer](http://pdoc.burntsushi.net/nfldb#nfldb.PlayPlayer)
[Play](http://pdoc.burntsushi.net/nfldb#nfldb.Play) | belongs to a | [drive](http://pdoc.burntsushi.net/nfldb#nfldb.Play.drive) | a [Drive](http://pdoc.burntsushi.net/nfldb#nfldb.Drive)
[Play](http://pdoc.burntsushi.net/nfldb#nfldb.Play) | has many | [play_players](http://pdoc.burntsushi.net/nfldb#nfldb.Drive.play_players) | list of [PlayPlayer](http://pdoc.burntsushi.net/nfldb#nfldb.PlayPlayer)
[PlayPlayer](http://pdoc.burntsushi.net/nfldb#nfldb.PlayPlayer) | belongs to a | [play](http://pdoc.burntsushi.net/nfldb#nfldb.PlayPlayer.play) | a [Play](http://pdoc.burntsushi.net/nfldb#nfldb.Play)
[PlayPlayer](http://pdoc.burntsushi.net/nfldb#nfldb.PlayPlayer) | belongs to a | [player](http://pdoc.burntsushi.net/nfldb#nfldb.PlayPlayer.player) | a [Player](http://pdoc.burntsushi.net/nfldb#nfldb.Player)

This sort of access is particularly useful when you want to see the context of 
some statistics. For example, you've undoubtedly seen my example for computing 
the top quarterbacks in a season by passing yards:

```python
q = nfldb.Query(db)
q.game(season_year=2012, season_type='Regular')
for pp in q.sort('passing_yds').limit(5).as_aggregate():
    print pp.player, pp.passing_yds
```

Since `as_aggregate` returns a list of `PlayPlayer` objects, we can use the 
`player` attribute to access data about the player that recorded those 
statistics. In this case, `pp.player` is a `Player` which has all available 
meta data on the player in `pp`. e.g., `pp.player.full_name` is the player's 
full name.

But this example serves as a cautionary tale for two reasons. Firstly, you 
might try using the `play` attribute here:

```python
q = nfldb.Query(db)
q.game(season_year=2012, season_type='Regular')
for pp in q.sort('passing_yds').limit(5).as_aggregate():
    print pp.player, pp.passing_yds
```

But this outputs:

```bash
[andrew@Liger nflgame] python2 scratch.py
None 5177
None 4965
None 4903
None 4799
None 4719
```

Why? Because the `PlayPlayer` type is being abused to contain aggregate 
statistics **from multiple plays**. Therefore, the notion of it belonging to a 
single play no longer exists. (It remains to be seen whether this break in 
abstraction is worthy.)

The second cautionary tale here is that each access of the `player` attribute 
on distinct `PlayPlayer` objects is guaranteed to run a single SQL query. In a 
small loop, this is no big deal. But if you have a few hundred or a thousand 
results, you might start seeing a slow down.

This brings us to our next section.


### Walking can be slow

It may appear relatively benign to try something like this:

```python
ne_buf = nfldb.Game.from_id(db, '2013090800')
for play in ne_buf.plays:
    print play
```

And the output is:

```bash
[andrew@Liger nflgame] python2 scratch.py
(BUF, OWN 35, Q1) D.Carpenter kicks 64 yards from BUF 35 to NE 1. L.Blount to NE 14 for 13 yards (D.Searcy).
(NE, OWN 14, Q1, 1 and 10) (14:56) PENALTY on BUF-M.Dareus, Neutral Zone Infraction, 5 yards, enforced at NE 14 - No Play.
(NE, OWN 19, Q1, 1 and 5) (14:56) T.Brady pass short right to D.Amendola to NE 29 for 10 yards (J.Rogers). Slant pattern, caught at NE 25, crossing to middle.
(NE, OWN 29, Q1, 1 and 10) (14:24) S.Ridley up the middle to NE 32 for 3 yards (M.Lawson). Buffalo challenged the runner was down by contact ruling, and the play was Upheld. (Timeout #1.)
(NE, OWN 32, Q1, 2 and 7) (13:47) (Shotgun) T.Brady pass incomplete short middle to D.Amendola. Thrown wide of receiver at NE 38, crossing from left.
```

But let's look at the implementation of
[Game.plays](http://pdoc.burntsushi.net/nfldb#nfldb.Game.plays):

```python
@property
def plays(self):
    """
    A list of `nfldb.Play` objects in this game. Data is retrieved
    from the database if it hasn't been already.
    """
    plays = []
    for drive in self.drives:
        for play in drive.plays:
            plays.append(play)
    return plays
```

The access to `self.drives` executes one query to get all drives for this game. 
But *for each drive* the
[Drive.plays](http://pdoc.burntsushi.net/nfldb#nfldb.Drive.plays)
attribute is accessed, which itself runs a query. Therefore, the number of
queries in the above code is `1 game * # of drives`. This number can grow 
*very* quickly if one isn't careful. For example:

```python
q = nfldb.Query(db)
games = q.game(season_year=2012, season_type='Regular').as_games()
for game in games:
    for play in game.plays:
        for pp in play.play_players:
          print pp.player.full_name
```

Where the total number of queries executed here is equal to `(# of games in 2012 
season) * (# of drives) * (# of plays) * (# of player stats)`. Which ends up 
being equal to about ~150,000 queries.

The simple solution to this problem is to be careful when traversing the 
hierarchy of data manually *when dealing with large data sets*. On small 
amounts of data (say, for a week's worth of games), you probably don't have to 
be too careful depending on your constraints.

Of course, the other solution is to just use the query interface, which 
naturally avoids queries in loops by allowing you to search the database 
without walking the hierarchy of data.


### Squeezing the juice with SQL

When you really need it, you can drop down into SQL to make things go faster. 
Typically, this is done when you have more specific needs than what the query 
interface gives you (or the hierarchy attributes).


