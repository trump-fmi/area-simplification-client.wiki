This pages specifies the HTTP interface that is supposed to be used for the communication between the client and the corresponding area simplification server.

***

# Simplified areas for a given map section
**Request:**
* URL: `/area/{type}`
* Method: `GET`
* Parameters:
   * nested

```javascript
GET /area/{}?x_min={}&x_max=9.446697235107422&y_min=48.643684969057006&y_max=48.86256912973889&t_min=0.25000000003
```