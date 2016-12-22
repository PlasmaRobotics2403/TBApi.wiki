TBApi supports 6 major and 5 minor data classes, allowing users to pull information from The Blue Alliance API.  The 6 major data classes are build directly based off of the 6 standard models available in [The Blue Alliance API Documentation](https://www.thebluealliance.com/apidocs).  The minor data classes exist due to non-standardized information between FRC Seasons, or non-standardized ways in which data is returned between different events or years through TBA.

Each of the methods provided through a `TBAParser` Object will return a standard object or list of standard objects based off of these 11 data classes.  The sub-attributes of these data classes can be found in Class-level documentation below.

##Raw Data
Users can gather the raw data provided by The Blue Alliance API by simply calling `StandardObject.raw`.  This will return the raw dictionaries gathered when parsing the JSON returned by the API.

##TBATeam
This Class defines an FRC Team and provides it's standard information.

`TBATeam.raw`
* Raw Data Provided when parsing JSON returned by the API

`TBATeam.name`
* The "name" of the team, usually made up of it's sponsors.  To get the name which the team will commonly go by, call `TBATeam.nickname`

`TBATeam.nickname`
* The "nickname" of the team, and the name with which the team will commonly go by
* Alias: `TBATeam.name`

`TBATeam.team_number`
* The team number used to identify this team.  While this is often used to get the team object, it can be useful when dealing with large lists of teams.
* Alias: `TBATeam.number`

`TBATeam.website`
* The Team Website set by the team in _**FIRST**_'s Databases.