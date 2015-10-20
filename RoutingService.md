*return to [[API Documentation]]*

# RoutingService #

[Try it!](https://api.route360.net/api_dev/v1/route?cfg=%7B%22sources%22%3A%5B%7B%22lat%22%3A52.50086%2C%22lng%22%3A13.36581%2C%22id%22%3A%22%22%2C%22tm%22%3A%7B%22transit%22%3A%7B%22frame%22%3A%7B%7D%7D%7D%7D%5D%2C%22targets%22%3A%5B%7B%22lat%22%3A52.52562%2C%22lng%22%3A13.30195%2C%22id%22%3A%22%22%7D%2C%7B%22lat%22%3A52.51998%2C%22lng%22%3A13.41714%2C%22id%22%3A%22%22%7D%5D%2C%22pathSerializer%22%3A%22compact%22%7D&cb=jQuery21407051629743073136_1445327375342&key=YWtKiQB7MiZETbCoVsG6&_=1445327375350)

Path: `route`  
Produces: "application/x-javascript;charset=utf-8"  
RolesAllowed: `route` 

Example:
```
GET /route?cfg={"sources":[{"lat":59.911667,"lng":10.750833,"id":"","tm":{"bike":{"speed":20,"uphill":40,"downhill":-20}}}],"targets":[{"lat":59.92285034353424,"lng":10.734672546386719,"id":""}],"pathSerializer":"compact","elevation":true}&cb=jQuery1102016712046810425818_1444997640749&key=ENTER-KEY-HERE&_=1444997640753 HTTP/1.1
Host: api.route360.net
Connection: keep-alive
Accept: */*
Referer: http://sykledit.route360.net/
Accept-Encoding: gzip, deflate, sdch
Accept-Language: en-US,en;q=0.8,de-DE;q=0.6,de;q=0.4
```

Takes parameters:

parameter             | type         | full name
---                   |---           |---
cfg                   | String (JSON)| config
network               | Network      | 
layerManager          |              |
➝ pFrom              | Point        | startingPoint
➝➝ id               | String       | id
➝➝ label            | String       | label
➝➝ x                | double       | x
➝➝ y                | double       | y
routing               |  |
serializer            |  |
