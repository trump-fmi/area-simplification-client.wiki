This pages specifies the HTTP interface that is supposed to be used for the communication between the client and the corresponding area simplification server.

***

# Requesting available area types
## Description
Requests a list of available area types from the server. Each of those types represents an endpoint that may be addressed by the client in order to retrieve area-related data for this type (e.g. countries, water, ...).

## Reference
### Request
**Method**: `GET`  
**Accept**: `application/json`  
**URL**: `/areaTypes`  
**Parameters**: None  

### Response
**Content-Type**: `application/json`  
**Body**:  
```javascript
{  
   "pathPrefix":"area",                    //Path prefix to be used for requesting areas
   "endpoints":[                           //List of endpoints (one endpoint per type)
      {  
         "name":"Countries",               //Name of the type to display
         "description":"Country borders",  //Description
         "key":"countries"                 //Key to use to address this type (see request below)
      },
      {  
         "name":"Oceans",
         "description":"Oceans of the world",
         "key":"oceans"
      }
   ]
}
```

***

# Requesting simplified areas for a map section
## Description
Requests a collection of drawable features from the server which corresponds to areas of a certain type that are available in a given section of the map. The map section thereby is described by a rectangular bounding box. In addition, the current zoom value is passed to the server.

## Reference
### Request
**Method**: `GET`  
**Accept**: `application/json`  
**URL**: `/area/{type}?x_min=9.014453&x_max=9.372539&y_min=48.680194&y_max=48.898919`  
**Parameters**:  
* `type`: The type of which the requested areas have to be (e.g. `countries`)
* `x_min`: Longitude value, defining the left edge of the bounding box (float, may be negative)
* `x_max`: Longitude value, defining the right edge of the bounding box (float, may be negative)
* `y_min`: Latitude value, defining the lower edge of the bounding box (float, may be negative)
* `y_max`: Latitude value, defining the upper edge of the bounding box (float, may be negative)
* `zoom`: Zoom value (float, [0, 28])

### Response
**Content-Type**: `application/json`  
**Body**:  
```javascript
{  
   "type":"FeatureCollection",
   "crs":{  
      "type":"name",
      "properties":{  
         "name":"urn:ogc:def:crs:OGC:1.3:CRS84"     //Coordinate system to use
      }
   },
   "features":[                                     //Array of features
      {  
         "id":12345                                 //ID that identifies this feature
         "type":"Feature",
         "geometry":{  
            "type":"Polygon",
            "coordinates":[       //Array of array of coordinate tuples [lon, lat]
               [  
                  [9.212838, 48.728393],
                  [9.274101, 48.788067],
                  [9.133223, 48.853727],
                  [9.079837, 48.753767],
                  [9.190256, 48.694945]
               ]
            ]
         },
         "properties":{  
            "name":"Stuttgart",               //Name of the area
            "color":"#FF0000",                //Fill color for the polygon
            "border-color":"#FFFF00",         //Color of the border
            "opacity":0.5                     //Opacity of the area [0, 1]
            //... additional meta data (if available)
         }
      }
   ]
}
```