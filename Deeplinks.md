# Search
**https://dlink.maps.me/search?**

Params:
query=food: search query (string)

Optional params:
locale=en_US: locale (string)
cll=34.233456,51.345672: viewport center as latitude (double) comma longitude (double)
map: requests search on the map, otherwise - list search results

Examples:
Search food category POI on the map with a specific viewport center and English US locale:
https://dlink.maps.me/search?query=food&locale=en_US&cll=34.233456,51.345672&map

# Route
**https://dlink.maps.me/route?**

**Params:**
the parameters order bellow is necessary:
sll=1,1: source point as latitude (double) comma longitude (double)
saddr=Home: source point name (string) (can be "" or null)
dll=1,1: destination point as latitude (double) comma longitude (double)
daddr=Work: destination point name (string) (can be "" or null)
type=vehicle: router type as one of these string values: vehicle, pedestrian, bicycle

**Examples:**
https://dlink.maps.me/route?sll=55.800800,37.532754&saddr=PointA&dll=55.760158,37.618756&daddr=PointB&type=vehicle