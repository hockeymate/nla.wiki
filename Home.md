### Data source

The data is retrieved from the league's game center at https://www.sihf.ch/de/game-center/national-league#/today/league/asc/page/0/ 

1. Go to the game center
2. Go to shot tracker
3. You will find the API url:s in the code

There are shot and player info available since 2018-2019 season. Similar info is also available from NBL

### Game ids

The game ids are running logically like this: Starting with year, then some fixed values and finally game id starting from 1

2020/2021 game range
- First: https://www.sihf.ch/de/game-center/game/#/20211105000001
- Last: https://www.sihf.ch/de/game-center/game/#/20211105000361

2019/2020 game range
- First: https://www.sihf.ch/de/game-center/game/#/20201105000001
- Last: https://www.sihf.ch/de/game-center/game/#/20201105000300

2018/2019 game range
- First: https://www.sihf.ch/de/game-center/game/#/20191105000001
- Last: https://www.sihf.ch/de/game-center/game/#/20191105000377

### Data retrieval

There are two endpoints; one having the basic info about the game and the players, the other having the shots.
The data is retrieved in **nla_db_stats.py** which stores it in the local mongo database called **NLA_STATS**