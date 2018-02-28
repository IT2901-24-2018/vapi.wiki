# How to use the MET API

We are going to use a simple form of forecasting the weather to inform/warn about the road conditions. The MET API are providing this feature for this project, and bellow is an explanation/tutorial of how to use the different API's.

### How to use the Locationforecast API
The [Locationforecast](https://api.met.no/weatherapi/locationforecast/1.9/documentation) is an API for a full forecast for one location, for a nine-day period starting with the current day. This is our main API for the forecast data, providing us with a full fledged forecast, though we are fore the most part interested in the data connected to precipitation. 

#### Description 
The API includes data for a number of different parameters to present the forecast. The parameters are temperature, wind speed, wind direction, pressure, precipitation, cloudiness, fog, lowClouds, mediumClouds, highClouds and humidity. Though the most essential parameter for our case is the precipitation and maybe temperature. This way we can, with the inclusion of a weathericon, keep the visualization of the data to a more simplistic, clean and refined format.

#### Parameters
The API uses two parameters to execute the get call
* lat , latitude in decimal degrees
* lon , longitude in decimal degrees 

Example of a request URL with lat and lon for Trondheim would be
 
[https://api.met.no/weatherapi/locationforecast/1.9/?lat=63.446827&lon=10.421906](https://api.met.no/weatherapi/locationforecast/1.9/?lat=63.446827&lon=10.421906)

#### Layout
The format that the API deliver data in a XML file with different wrappers 
[XML schema](https://api.met.no/weatherapi/locationforecast/1.9/?lat=63.446827&lon=10.421906)

Structure with product data from a request sent 28-02-2018 15:36

* weatherdata xmlns:xsi="" xsi:noNamespaceSchemaLocation="" created=""
    * meta
        * model name="" termin="" runend="" nextrun="" from="" to=""
        * model name="" termin="" runend="" nextrun="" from="" to=""
    * product class="pointData"
        * time datatype="forecast" from="2018-02-28T15:00:00Z" to="2018-02-28T15:00:00Z" 
            * location altitude="5" latitude="63.4468" longitude="10.4219"
                * temperature id="TTT" unit="celsius" value="-8.7"
                * windDirection id="dd" deg="110.1" name="E"
                * windSpeed id="ff" mps="3.7" beaufort="3" name="Lett bris"
                * windGust id="ff_gust" mps="6.6"
                * areaMaxWindSpeed mps="8.7"
                * humidity value="59.2" unit="percent"
                * pressure id="pr" unit="hPa" value="1046.7"
                * cloudiness id="NN" percent="0.0"
                * fog id="FOG" percent="0.0"
                * lowClouds id="LOW" percent="0.0"
                * mediumClouds id="MEDIUM" percent="0.0"
                * highClouds id="HIGH" percent="0.0"
                * dewpointTemperature id="TD" unit="celsius" value="-15.7"
        * time datatype="forecast" from="2018-02-28T14:00:00Z" to="2018-02-28T15:00:00Z"
           * location altitude="5" latitude="63.4468" longitude="10.4219"
                * precipitation unit="mm" value="0.0" minvalue="0.0" maxvalue="0.0"
                * symbol id="Sun" number="1"
        * time datatype="forecast" from="2018-02-28T13:00:00Z" to="2018-02-28T15:00:00Z"
            * location altitude="5" latitude="63.4468" longitude="10.4219"
                *




* weatherdata includes general information of formatting for the XML schema, and date/time for when the request happened.
    * meta
        * model Includes a nametag "LOCAL" with data of when the data from the schema was created and when the request was sent.
        * model Includes a nametag "EPS" with data of when the data from the schema is ending.
    * product
        * time The wrapper for the forecast, consisting of datatype, from and to. Datatype has the value "forecast", from is the time for the most recent whole hour in the format "yyyy-mm-ddThh:mm:ssZ", and to is the same recent hour  in the format "yyyy-mm-ddThh:mm:ssZ".
 
 


### How to use the Weathericon API
The Weathericon is an API for displaying weathericons, for example the [sun](https://api.met.no/weatherapi/weathericon/1.1/?symbol=1&content_type=image/png). It is only a compliment to the base MET API and doesn't include any new data besides the opportunity to visualize the weather in a neat way. 

#### Description
The API uses the symbol id provided in the locationforecast API, where each number correlates to a symbol, for example 1 = sun, 10 = rain, etc. 

#### Parameters
The API mainly use two parameters that are mandatory in the api call
* symbol , an int ranging mainly from 1 to 50, providing us with the index for the symbols. 
* content_type , specifies the format of the image to be returned. Example is content_type=image/png and content_type=image/svg, witch returns the symbol as a .png and .svg respectively.

 There is also two additional parameters which are non-mandatory 
* is_night , if moon-symbol is wanted, use is_night=1
* is_polarnight , if polar night symbol is wanted, use is_polarnight=1

An exaple of an api request would look similar to this: 

[https://api.met.no/weatherapi/weathericon/1.1/?symbol=5&content_type=image/png](https://api.met.no/weatherapi/weathericon/1.1/?symbol=5&content_type=image/png)

For more documentation look up the official documentation for the [MET api](https://api.met.no/weatherapi/weathericon/1.1/documentation).



