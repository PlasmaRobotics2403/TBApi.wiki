The Team object includes all basic information about an team that TBA documents.

### Variables: 

raw - Contains the raw json array that TBA returns to the api

website - String of team's url

name - String containing the full name of the team

locality - String containing the local location of the team (usually city)

region - String containing the regional location of the team (state for US teams)

country_name - String containing the team's country name

location - String containing locality, region and country name in a single variable

team_number - Integer of the team' number

key - String containing the team ID

nickname - String containing the short name for the team

rookie_year - Integer containing the team's rookie year

motto - String containing the team's motto

For more information regarding class variables, see [The Blue Alliance API Documentation](https://www.thebluealliance.com/apidocs). All variables are in the same format as the official api returns.

### Usage

Objects are returned through the request functions. Once an object is defined, the variables can be accessed through standard python object-oriented syntax. 

For example, take an team object called "team2403" that has already been defined. To print the team's country name:
`print(team2403.country_name)`
and python will print:
`USA`