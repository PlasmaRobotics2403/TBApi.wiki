The Event object includes all basic information about an event that TBA documents.

### Variables: 

raw - Contains the raw json array that TBA returns to the api

key - String containing the event ID

website - String of event's url

official - Boolean whether event is official or offseason, true if official

end_date - String containing the date that the event ends

name - String containing the full name of the event

short_name - String containing the shortened name of the event

facebook_eid - String containing the event's facebook eid

event_district_string - String containing name of event's district

venue_address - String containing address of event venue

event_district - Integer representing the event district as a constant

location - String containing city and state provided by FIRST

event_code - String containing alphabetical portion of event key (minus year)

year - Integer that contains the year event took place

webcast - Array of information defining webcast details

timezone - String containing timezone that event takes place in

alliances - Array containing detailed information regarding event alliances

event_type_string - String representing event type

start_date - String containing the date that the event begins

event_type - Integer representing event type

For more information regarding class variables, see [The Blue Alliance API Documentation](https://www.thebluealliance.com/apidocs). All variables are in the same format as the official api returns.

### Usage

Objects are returned through the request functions. Once an object is defined, the variables can be accessed through standard python object-oriented syntax. 

For example, take an event object called "AZNorth2016" that has already been defined. To print the event's key:
`print(AZNorth2016.key)`
and python will print:
`2016azfl`