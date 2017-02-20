## API Key

All API calls require an API key. An API key is created with the server, and can be found via the Django admin interface at /admin. Alternatively there is also an endpoint 
GET /api/hub/_HUB MAC Address_/token


## API Calls

### GET /api/deployments 

Returns a json object containing information about all deployments

**Example response**
```json
[{
    "id": 1, 
    "hub": {"id": 1, "mac_address": "12:34:56:78:90:01"}, 
    "sensors": [
        {"id": 1, "identifier": "7", "channels": [
            {"friendly_name": "Electricity", "name": "ELEC", "units": "kWh"},
            {"friendly_name": "Battery", "name": "BATT", "units": "%"}]},
        {"id": 2, "identifier": "24", "channels": [
            {"friendly_name": "Temperature", "name": "TEMP", "units": "\u00b0C"}, 
            {"friendly_name": "Humidity", "name": "HUMI", "units": "%"},
            {"friendly_name": "Battery", "name": "BATT", "units": "%"},
            {"friendly_name": "Signal Strength", "name": "RSSI", "units": "%"}]}
]}]
```

### GET /api/deployment/_deployment_id_/data

Returns the sensor data for a deployment. All the following parameters are optional
* sensors - comma separated list of sensor ids, defaults to all sensors
* channels - comma separated list of channels, defaults to all non-hidden channels. Use 'all' to output all channels, including normally hidden channels like signal strength and battery
* simplify - set to false to return all data
* start - limits to data after start date. Formatted like 2017-01-18 16:34:56
* end - limits to data before end date. Formatted like 2017-01-18 16:34:56

**Example response**
```json
[
    {"id": 1, "name": "Electricity 1", "location": "Electricity 1", "channels": [
        {"units": "kWh", "friendly_name": "Electricity", "id": 3, "name": "ELEC", "data": [
            {"time": 1484396686000, "value": 20.0},
            {"time": 1484396927000, "value": 14.607262292528},
            {"time": 1484397088000, "value": 22.0947752915268},
            {"time": 1484398428000, "value": -0.806622165756643},
            {"time": 1484398484000, "value": 3.25527458137051}]}]} 
]
```


### GET /api/hub/_HUB MAC Address_/ping

Method for hub to ping the server

### POST /api/reading

Endpoint used to post new sensor readings to the server.