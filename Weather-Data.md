Weather data is collected from [Frost](https://frost.met.no/), an API made my the [The Norwegian Meteorological Institute](https://www.met.no/en). This allows us to collect weather data from weather stations around Norway and match them to our road segments. The process is as follows:

1. Have a database of road segments
2. Have a database of weather data
3. Search Frost API, with parameters selecting data from the past day, with the municipality ID from the road segment, and "met.no" as weather station provider
4. Go through the weather stations, calculating the differences between the segment and the station
5. Save the result from the closest weather station to the "weather data" table with a reference to the road segment
6. Repeat steps 3 - 5 over a specified time interval

