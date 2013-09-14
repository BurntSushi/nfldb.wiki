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

