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

parameter            | type       
---                  |---         
maxRoutingTime       | int        
elevation            | bool       
pathSerializer       | string     
**parameter**        | **type**   
polygon              | JSONObject 
➝ minPolygonHoleSize| long       
➝ serializer        | string     
➝ pointReduction    | bool       
➝ values            | JSONArray  
➝➝ value in values | int        
**parameter**        | **type**   
sources              | JSONArray  
➝ jsonSource in sources | JSONObject
➝➝ id               | string    
➝➝ lat              | double    
➝➝ lng              | double    
➝➝ label            | string    
➝➝ tm               | JSONObject
➝➝➝ bike/ebike/walk| JSONObejct
➝➝➝➝ speed        | double    
➝➝➝➝ uphill       | double    
➝➝➝➝ downhill     | double    
➝➝➝ car            | JSONObject
➝➝➝ transit        | JSONObject
➝➝➝➝ transferTime | int       
➝➝➝➝ recommendations| int     
➝➝➝➝ frame        | JSONObject
➝➝➝➝➝ time       | int       
➝➝➝➝➝ date       | int       
➝➝➝➝➝ duration   | int       
**parameter**        | **type**   
targets              | JSONArray  
➝ target in targets | JSONObject 
➝➝ id              | string     
➝➝ lat             | double     
➝➝ lng             | double     
➝➝ label           | string     
