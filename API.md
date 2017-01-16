## API Key

All API calls require an API key. An API key is created with the server, and can be found via the Django admin interface at /admin. Alternatively there is also an endpoint 

    GET /api/hub/_<HUB MAC Address>_/token


## API Calls

    GET /api/deployments 

Returns a json object containing all the deployments and 

    GET /api/hub/_<HUB MAC Address>_/ping

Method for hub to ping the server

    POST /api/reading

Endpoint used to post new sensor readings to the server.