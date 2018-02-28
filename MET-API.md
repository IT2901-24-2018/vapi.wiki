# How to use the MET API

We are going to use a simple form of forecasting the weather to inform/warn about the road conditions. The MET API are providing this feature for this project, and bellow is an explanation/tutorial of how to use the different API's.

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



