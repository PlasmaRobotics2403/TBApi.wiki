The Match object includes all basic information about a match that TBA documents.

Variables:

raw - Contains the raw json array that TBA returns to the api

comp_level - String that describes the competition level of the match

match_number - Integer describing the match number

videos - Array of information about match videos

time_string - String describing the time of the match

set_number - Integer defining the set number of the match

key - String containing the match ID

time - Unix timestamp of match time

score_breakdown - Array of information describing breakdown of match score. Info available varies per year

alliances - Array of data about participating alliances

event_key - String representing key of event match took place at

For more information regarding class variables, see The Blue Alliance API Documentation. All variables are in the same format as the official api returns.

Usage

Objects are returned through the request functions. Once an object is defined, the variables can be accessed through standard python object-oriented syntax.

For example, take an match object called "MatchQuals16" that has already been defined. To print the match's event key: print(MatchQuals16.event_key) and python will print: 2016azfl