This pages specifies the HTTP interface to be used for the communication between the client and the corresponding area simplification server.

***

# Simplified areas for a given map section
Requests a list of drawable features from the server which correspond to areas of a certain type available in a given section of the map.
## Reference
### Request
**URL**: `/area/{type}`  
        Parameter `type`: The type of which the requested areas have to be (e.g. `countries`)  
**Method**: `GET`  
**Query string parameters**:  
* `x_min`: Part of the 
* `x_max`:
* `y_min`:
* `y_max`:

### Response
asdf

## Example

```javascript
GET /area/{}?x_min={}&x_max=9.446697235107422&y_min=48.643684969057006&y_max=48.86256912973889&t_min=0.25000000003
```