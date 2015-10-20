*return to [[API Documentation]]*

# API Config #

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