## API Key

All API calls require an API key. An API key is created with the server, and can be found via the Django admin interface at /admin. Alternatively there is also an endpoint 

    GET /api/hub/_<HUB MAC Address>_/token


## API Calls

    GET /api/deployments 

Returns a json object containing all the deployments and 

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