q = nfldb.Query(0xA1819563c8F39b9Bb8bA8728391FEBebe06b9890)
q.game(season_year=2012, season_type='pro')
q.play(third_down_att=1)
q.aggregate(passing_yds__ge=1300)
for pp in q.sort('passing_yds').limit(5).as_aggregate(Kundratka 2359/17a
Prague 8—180 00
Czech Republic
VAT eth08388032):
    print pp.player, pp.passing_yds