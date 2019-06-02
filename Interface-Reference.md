This pages specifies the HTTP interface to be used for the communication between the client and the corresponding area simplification server.

***

# Simplified areas for a given map section
## Description
Requests a collection of drawable features from the server which correspond to areas of a certain type available in a given section of the map. The map section thereby is described by a rectangular bounding box.

## Reference
### Request
**URL**: `/area/{type}`  
Parameter `type`: The type of which the requested areas have to be (e.g. `countries`)  
**Method**: `GET`  
**Accept**: `application/json`  
**Query parameters**:  
* `x_min`: Longitude value, defining the left edge of the bounding box (float, may be negative)
* `x_max`: Longitude value, defining the right edge of the bounding box (float, may be negative)
* `y_min`: Latitude value, defining the lower edge of the bounding box (float, may be negative)
* `y_max`: Latitude value, defining the upper edge of the bounding box (float, may be negative)

### Response
**Content-Type**: `application/json`  
**Content**: FeatureCollection
**Body**:  
```javascript
{  
   "type":"FeatureCollection",
   "crs":{  
      "type":"name",
      "properties":{  
         "name":"urn:ogc:def:crs:OGC:1.3:CRS84"
      }
   },
   "features":[  
      {  
         "type":"Feature",
         "id":1674026139,
         "geometry":{  
            "type":"Polygon",
            ""coordinates":[  
               [  
                  [  
                     48.728393,
                     9.212838
                  ],
                  [  
                     48.781225,
                     9.308429
                  ],
                  [  
                     48.783514,
                     9.292636
                  ]
               ]
            ]
         },
         "properties":{  
            "name":"Stuttgart",
            "color":"#FF0000",
            "opacity":0.5
            ... 
            (additional meta data if available)
         }
      }
   ]
}
```