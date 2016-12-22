TBApi supports 6 major and 5 minor data classes, allowing users to pull information from The Blue Alliance API.  The 6 major data classes are build directly based off of the 6 standard models available in [The Blue Alliance API Documentation](https://www.thebluealliance.com/apidocs).  The minor data classes exist due to non-standardized information between FRC Seasons, or non-standardized ways in which data is returned between different events or years through TBA.

Each of the methods provided through a `TBAParser` Object will return a standard object or list of standard objects based off of these 11 data classes.  The sub-attributes of these data classes can be found in Class-level documentation below.

##Raw Data
Users can gather the raw data provided by The Blue Alliance API by simply calling `StandardObject.raw`.  This will return the raw dictionaries gathered when parsing the JSON returned by the API.

