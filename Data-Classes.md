TBApi supports 6 major and 5 minor data classes, allowing users to pull information from The Blue Alliance API.  The 6 major data classes are build directly based off of the 6 standard models available in [The Blue Alliance API Documentation](https://www.thebluealliance.com/apidocs).  The minor data classes exist due to non-standardized information between FRC Seasons, or non-standardized ways in which data is returned between different events or years through TBA.

Each of the methods provided through a `TBAParser` Object will return a standard object or list of standard objects based off of these 11 data classes.  The sub-attributes of these data classes can be found in Class-level documentation below.

Jump To:
* [Raw Data](#raw-data)
* [TBATeam](#tbateam)
* [TBAEvent](#tbaevent)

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
* This is also different from the team_key used directly when gathering team information.  This key can be accessed through `TBATeam.key`
* Alias: `TBATeam.number`

`TBATeam.key`
* The key used to gather information about FRC Teams through the API.  In the form of `frc0000` where `0000` is the team number with no leading zeros (aka `frc2`, `frc254` or `frc2403`).

`TBATeam.locality`
* The City of the team derived from parsing the address registered with _**FIRST**_ by TBA.

`TBATeam.region`
* The State of the team derived from parsing the address registered with _**FIRST**_ by TBA.

`TBATeam.country_name`
* The Country of the team derived from parsing the address registered with _**FIRST**_ by TBA.
* This key main gain an alias in the future, but currently one must call the full `TBATeam.country_name`

`TBATeam.location`
* The Long form address that includes city, state, ZIP code, and country as provided by _**FIRST**_.

`TBATeam.rookie_year`
* The first competition season in which the team participated.

`TBATeam.motto`
* The Team's motto.

`TBATeam.website`
* The Team Website set by the team in _**FIRST**_'s Databases.

##TBAEvent
`TBAEvent.raw`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.key`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.event_code`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.name`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.short_name`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.official`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.start_date`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.end_date`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.year`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.timezone`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.location`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.venue_address`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.event_type`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.event_type_string`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.event_district`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.event_district_string`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.website`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.facebook_eid`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.webcast`
* Documentation coming soon.  Thanks for understanding

`TBAEvent.alliances`
* Documentation coming soon.  Thanks for understanding