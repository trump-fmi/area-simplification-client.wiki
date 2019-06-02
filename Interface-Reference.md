This pages specifies the HTTP interface to be used for the communication between the client and the corresponding area simplification server.

***

# Simplified areas for a given map section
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
            "type":"Point",
            "coordinates":[  
               9.180013200000001,
               48.7784485
            ]
         },
         "properties":{  
            "lbl_fac":24,
            "name":"Stuttgart",
            "osm":1674026139,
            "prio":103817,
            "t":11.775877969464476
         }
      },
      {  
         "type":"Feature",
         "id":1634285386,
         "geometry":{  
            "type":"Point",
            "coordinates":[  
               9.0840067,
               48.75186050000001
            ]
         },
         "properties":{  
            "lbl_fac":12,
            "name":"Büsnau",
            "osm":1634285386,
            "prio":59532,
            "t":0.8483360157610703
         }
      }
   ]
}
```

## Example

```javascript
GET /area/{}?x_min={}&x_max=9.446697235107422&y_min=48.643684969057006&y_max=48.86256912973889&t_min=0.25000000003
```