Data Models AND RESTful API Design
===

Data Models
---
 We have 4 data models which structure our API.

 [yUML diagram here]()

Season
---
- Season ID
  - An unique id for a league season
- List of Teams
  - A list of team ids of the teams which entered the league contest
- Name of Season
- Name of League
- Year
- Team Standings
 - An ordered list of teams sorted by their performance in the season

Relationships

Game
---
- Game ID
  - An unique id for the specific game
- Season ID
- Date
- Home Team ID
- Away Team ID
- Result
  - The score result of the contest

Relationships

Team
---
- Team ID
  - An unique id for a specific team
- Name
- Logo Picture
- List of Player IDs
- List of Game IDs

Relationships

Player
---
- Player ID
  - An unique id for a specific player
- Team ID
- Name
- Position
- Nationality

Relationships


RESTful API
---
For our API, we wanted to keep cleanliness and functionality in mind. We made the data sparse enough as to allow for anyone to grab the data they want, reducing the number of calls. Yet, we organized our relationships in a manner as to allow for multiple calls to our API to result in the possibility in retrieving non-trivial collections of data.

As of the current moment, we designed our API to only allow developers to GET data and not POST any data. In the future, we aspire to use other soccer APIs to update our database in a timely and redundant manner.

You can see our API at [Apiary](link to api)

RESTful API Calls
---
The data on the site is organized in JSON. We decided to use JSON because it is the industry standard in data formats right now (especially in the domain of web development).

To retrieve a single soccer season:
    `site.me/season/{season_id}`

To retrieve a list of all soccer seasons:
    `site.me/season`


To retrieve a single soccer game:
    `site.me/game/{game_id}`

To retrieve a list of soccer games:
    `site.me/game`


To retrieve a single soccer team:
    `site.me/team/{team_id}`

To retrieve a list of all soccer teams:
    `site.me/team`


To retrieve a single soccer player:
    `site.me/player/{player_id}`

To retrieve a list of all recent soccer players:
    `site.me/player`

