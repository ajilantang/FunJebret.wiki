# Footbal API

## Preview
The API from [APIFootbal.com](https://apifootball.com/), this API will be use to get list of match schedule for every week. 

## How to use
The Endpoint [GET]:

```
https://apifootball.com/api/?action=get_events&from={start_date}&to={stop_date}&league_id={League ID}&APIkey={Your API Key}
```

The Example : 
```
https://apifootball.com/api/?action=get_events&from=2017-08-21&to=2017-08-27&league_id=79&APIkey=9821be861b0e24b7a8dc51aaec301ec8aeedbd64546d3eeb4c37600c2feacd54
```

The Response : 
```
[
    {
        "match_id": "203619",
        "country_id": "170",
        "country_name": "Italy",
        "league_id": "79",
        "league_name": "Serie A",
        "match_date": "2017-08-26",
        "match_status": "",
        "match_time": "18:00",
        "match_hometeam_name": "Genoa",
        "match_hometeam_score": "",
        "match_awayteam_name": "Juventus",
        "match_awayteam_score": "",
        "match_hometeam_halftime_score": "",
        "match_awayteam_halftime_score": "",
        "match_live": "0",
        "goalscorer": [],
        "cards": []
    },
    ...
]
```

