I'm trying to determine whether there is a stronger association between high passing yards and wins or between high rushing yards and wins. I'm placed the abbreviation of every team in a list, and I am attempting to iterate through the list and execute certain code for each team individually, then place it into an array. I have an array that will be filled with 'Y' or 'N' values for every game last season and an array with 'W' or 'L' values for every game last season. Here is what I have.

    import nfldb
    import numpy as np
    from pprint import pprint

    db = nfldb.connect()
    q = nfldb.Query(db)

    over150 = []
    winLoss = []

    teamRushYds = 0

    teamsList=['ARZ','STL','ATL','BAL','BUF','CAR','CHI','CIN','CLE','DAL','DEN','DET','GB','KC','HOU','IND','JAC','MIA','MIN','NE','NO','NYG','NYJ','OAK','PHI','PIT','SD','SF','SEA','TB','TEN','WAS']

    for t in teamsList:
        for i in xrange(16):
            q.game(season_year=2015,season_type='Regular',week=int(i)+1,home_team=t)
            for g in q.as_games():
                print g
                if g.home_score > g.away_score:
                    winLoss.append('W')
                else:
                    winLoss.append('N')           
            q.player(position='RB')
            for a in q.as_aggregate():
                print a
                teamRushYds += a.rushing_yds
                if teamRushYds > 150:
                    over150.append('Y')
                else:
                    over150.append('N') 
                teamRushYds = 0

    print winLoss
    print over150

This isn't complete. I am just testing to see if I can get the winLoss and over150 arrays. When I run this, it returns two empty arrays, meaning nothing was placed in the winLoss and over150 arrays. Any help is appreciated.

Thanks
