**Uses the Weather Underground API for weather data.**

## Install

`npm install wundergroundnode`

You may want to get a free API key and implement it into your code, for faster response time.

### Temperature

*&weather* `temp_f <Zip Code>`

Gets the temperature in Fahrenheit for the zip code

*&weather* `temp_c <Zip Code>`

Gets the temperature in Celsius (Metric) for the zip code

### 2-Day Forecast

*&weather* `forecastText <Zip Code>`

Gets the forecast

*&weather* `forecastReport <Zip Code>`

Gets the forecast in a TTS message

### Station

*&weather* `station <Zip Code>`

Gets the airport ICAO airport code for the weather station

## Alerts

`&alerts <City> <State Postal Code>`

Gets the first alert for the requested city, still buggy.