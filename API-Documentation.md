# R360 API Documentation #

Path: `/v1/`


## PolygonGetService ##

Path: `polygon`  
Produces: MediaType.APPLICATION_JSON  
RolesAllowed: `polygon`

Example:  
```
GET /v1/polygon?cfg={"sources":[{"lat":32.610202,"lng":-117.003654,"id":"","tm":{"transit":{"frame":{"time":"39600","date":"20150813"}}}}],"elevation":true,"polygon":{"values":[1200],"minPolygonHoleSize":10000000}}&key=ENTER-KEY-HERE HTTP/1.1
Connection: keep-alive
Accept: */*
Accept-Encoding: gzip, deflate, sdch
Accept-Language: en-US,en;q=0.8,de-DE;q=0.6,de;q=0.4
```

parameter | type          | description
---       |---            |---
cb        | String        | prefix of the response
cfg       | String (JSON) | see bottom of the page for explanation
key       | String        | your personal api key

## RoutingService ##

Path: `route`  
Produces: "application/x-javascript;charset=utf-8"  
RolesAllowed: `route` 

Example:
```
GET /route?cfg={"sources":[{"lat":59.911667,"lng":10.750833,"id":"","tm":{"bike":{"speed":20,"uphill":40,"downhill":-20}}}],"targets":[{"lat":59.92285034353424,"lng":10.734672546386719,"id":""}],"pathSerializer":"compact","elevation":true}&cb=jQuery1102016712046810425818_1444997640749&key=ENTER-KEY-HERE&_=1444997640753 HTTP/1.1
Connection: keep-alive
Accept: */*
Accept-Encoding: gzip, deflate, sdch
Accept-Language: en-US,en;q=0.8,de-DE;q=0.6,de;q=0.4
```

Takes parameters:

parameter             | type         | full name
---                   |---           |---
cb                    | String       | prefix of the response
cfg                   | String (JSON)| see bottom of the page for explanation
key                   | String       | your personal api key


## TimeService ##

Path: `time`  
Consumes: MediaType.APPLICATION_JSON  
Produces: MediaType.APPLICATION_JSON  
RolesAllowed: `time`

Example:
```
POST /v1/time?key=ENTER-KEY-HERE HTTP/1.1
Host: api.route360.net
Connection: keep-alive
Content-Length: 5312
Accept: application/json, text/javascript, */*; q=0.01
Origin: http://developers.route360.net
Content-Type: application/json
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.8,de-DE;q=0.6,de;q=0.4
```

Takes parameters:

parameter         | type         | full name
---               |---           |---
key               | String       | your personal api key
config            | String (JSON)| see bottom of the page for explanation

This method returns the server side cached travel times for a set of given source points and a set of given target points. The output of this method looks like this:
 
``` json
[
   {
       "id":"start point 1 id",
       "lat":52.2,
       "lon":12.5,
       "targets":[
           {
               "id":"naturtripID1",
               "latlon":"[52.12345,12.5]",
               "time":"3700"
           },
           {
               "id":"naturtripID2",
               "latlon":"[52.5,12.5]",
               "time":"3700"
           },
           ...
       ]
   },
   ...
 ]
```

### Config ###

Config Parameters:

**parameter**        | **type**   | **unit**  |**possible values**|**description**
---                  |---         |---        |---                |---
maxRoutingTime       | int        | seconds   | positive number   | calculation will end if the maxRoutingTime is exceeded
elevation            | bool       | —         | true/false        | elevation data will be used to calculated a more optimal route
pathSerializer       | string     | —         | compact, geojson  | a string indicating which path (a connection via edges from nodes a to b in a network) serializer to use
**polygon**          | JSONObject | —         | —                 | a polygon object with the following attributes 
— minPolygonHoleSize | long       | sq. m     | positive numbers  | the area threshold of a hole inside a polygon which should not be filled with the corresponding polygon color, this is useful if you want to reduce the (file) size of the returned polygon but note that this decreases accuracy
— serializer         | string     | —         | json, polygon     | in which format to serialize the polygons
— pointReduction     | bool       | —         | true/false        | we perform a server side simplifaction of the polygons, this helps us to keep the transfer and render times short, if you don't need this then you can turn it off
— values             | JSONArray  | seconds   | positive numbers  | this represents the different rings that should be displayed, for example: [300,600,900] means we want to have polygons for 5, 10 and 15 minutes
**sources**          | JSONArray[JSONObject]  | — | —             | all the source points from which to start the routing/polygonization. each point has the following properties 
— id                 | string     | —         | string            | set your applications id for this source point to later on find it in the server's response
— lat                | double     | degree    | -90 to 90         | latitude
— lng                | double     | degree    | -180 to 180       | longitude
— tm                 | JSONObject | —         |                   | all properties of the selected travel mode
—— bike/walk         | JSONObject | —         |                   | an empty JSON object or with these properties:
——— speed            | int        | km/h      | positive number   | the average speed of this travel type
——— uphillPenalty    | int        | meter     | positive number   | we add x meter to the length of a given linestring for each uphill elevation meter 
——— downhillPenalty  | int        | meter     | positive number   | we subtract x meter from the length of a given linestring (min 1m) for each downhill elevation meter 
—— car               | JSONObject | —         |                   | an empty json object, properties will be 
—— transit           | JSONObject | —         |                   | include other modes for transport from to stations (walk/bike)
——— recommendations  | int        | —         | positive number   | number of recommendations that should be returned, only useful for routing not polygonization
——— frame            | JSONObject | —         | —                 | this is legacy code, we could just add time/date/duration directly to transit
———— time            | int        | seconds   | 0 to 86400        | the time of the day (in seconds, 11 am == 11 * 3600 == 39600) when the routing should start
———— date            | int        | date      | currentDate       | the date (yyyymmdd) on which the routing should take place, 19th of October 2015 == 20151019
———— duration        | int        | seconds   | possible number   | **not public**: defines the length of the time frame in which connections are considered for routing
**targets**          | JSONArray[JSONObject]  | —               | | all the target points to which to make a routing. each point has the following properties 
— id                 | string     | —         | ?                 | set your applications id for this target point to later on find it in the server's response
— lat                | double     | degree    | -90 to 90         | latitude
— lng                | double     | degree    | -180 to 180       | longitude