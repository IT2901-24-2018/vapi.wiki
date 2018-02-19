Explain the dataflow and how the different components interact. 

The data in the DAU format is a combination of LatLong and UTM coordinates. The Google Maps API only takes latitude and longitude to display points on the map, so the majority of data has to be converted from UTM -> LatLong. The world zone we are using is 33N. 