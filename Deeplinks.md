## Search
**https://dlink.maps.me/search**

**Params:**<br>
**query**=food: search query (string)

**Optional params:**<br>
**locale**=en_US: locale (string)<br>
**cll**=34.233456,51.345672: viewport center as latitude (double) comma longitude (double)<br>
**map:** requests search on the map, otherwise - list search results

**Examples:**<br>
Search food category POI on the map with a specific viewport center and English US locale:<br>
https://dlink.maps.me/search?query=food&locale=en_US&cll=34.233456,51.345672&map

**Important note:**
The coordinates are ignored in a while. And search takes place around the current location only.

## Route
**https://dlink.maps.me/route**

**Params:**<br>
**sll**=1,1: source point as latitude (double) comma longitude (double)<br>
**saddr**=Home: source point name (string) (can be "" or null)<br>
**dll**=1,1: destination point as latitude (double) comma longitude (double)<br>
**daddr**=Work: destination point name (string) (can be "" or null)<br>
**type**=vehicle: router type as one of these string values: vehicle, pedestrian, bicycle

**Examples:**
https://dlink.maps.me/route?sll=55.800800,37.532754&saddr=PointA&dll=55.760158,37.618756&daddr=PointB&type=vehicle