## API Key

All API calls require an API key. An API key is created with the server, and can be found via the Django admin interface at /admin. Alternatively there is also an endpoint 

    GET /api/hub/<HUB MAC Address>/token


## API Calls

    GET /api/deployments 

Returns a json object containing information about all the deployments

    [{"id": 1, 
    "hub": {"id": 1, "mac_address": "12:34:56:78:90:01"}, 
    "sensors": [{"id": 1, "identifier": "7", "channels": [
    {"friendly_name": "Electricity", "name": "ELEC", "units": "kWh"}, 
    {"friendly_name": "Battery", "name": "BATT", "units": "%"}]},
    {"id": 2, "identifier": "8", "channels": [
    {"friendly_name": "Electricity", "name": "ELEC", "units": "kWh"},
    {"friendly_name": "Battery", "name": "BATT", "units": "%"}]}, {"id": 3, "identifier": "9", "channels": [{"friendly_name": "Electricity", "name": "ELEC", "units": "kWh"}, {"friendly_name": "Battery", "name": "BATT", "units": "%"}]}, {"id": 4, "identifier": "10", "channels": [{"friendly_name": "Electricity", "name": "ELEC", "units": "kWh"}, {"friendly_name": "Battery", "name": "BATT", "units": "%"}]}, {"id": 5, "identifier": "23", "channels": [{"friendly_name": "Temperature", "name": "TEMP", "units": "\u00b0C"}, {"friendly_name": "Battery", "name": "BATT", "units": "%"}, {"friendly_name": "Signal Strength", "name": "RSSI", "units": "%"}]}, {"id": 6, "identifier": "24", "channels": [{"friendly_name": "Temperature", "name": "TEMP", "units": "\u00b0C"}, {"friendly_name": "Humidity", "name": "HUMI", "units": "%"}, {"friendly_name": "Battery", "name": "BATT", "units": "%"}, {"friendly_name": "Signal Strength", "name": "RSSI", "units": "%"}]}, {"id": 7, "identifier": "25", "channels": [{"friendly_name": "Temperature", "name": "TEMP", "units": "\u00b0C"}, {"friendly_name": "Humidity", "name": "HUMI", "units": "%"}, {"friendly_name": "Battery", "name": "BATT", "units": "%"}, {"friendly_name": "Signal Strength", "name": "RSSI", "units": "%"}]}, {"id": 8, "identifier": "26", "channels": [{"friendly_name": "Temperature", "name": "TEMP", "units": "\u00b0C"}, {"friendly_name": "Humidity", "name": "HUMI", "units": "%"}, {"friendly_name": "Battery", "name": "BATT", "units": "%"}, {"friendly_name": "Signal Strength", "name": "RSSI", "units": "%"}]}]}] 

    GET /api/deployment/<deployment_id>/data

Returns the sensor data for a deployment
### Parameters
All parameters are optional
* sensors - comma separated list of sensor ids, defaults to all sensors
* channels - comma separated list of channels, defaults to all non-hidden channels. Use 'all' to output all channels, including signal strength and battery
* simplify - set to false to return all data
* start - limits to data after start date. Date formatted as 
* end - limits to data before end date. Date formatted as


    GET /api/hub/_<HUB MAC Address>_/ping

Method for hub to ping the server

    POST /api/reading

Endpoint used to post new sensor readings to the server.