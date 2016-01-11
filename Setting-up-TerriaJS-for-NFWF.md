## Useful endpoints: 
Test TerriaJS instance at NERACOOS: 
http://neracoos.org:8201

Data Source Editor here: 
http://terria.io/DataSourceEditor/
(e.g. try scrolling to the bottom, dropping the URL "http://neracoos.org/terriaconfig/neracoos.json" in there, and clicking "load")

## lessons learned
(starting with lessons that @rsignell-usgs has learned):

1) you can set autoplay to false so that time dependent layers don't
start playing automatically, which is *never* what I want.
https://github.com/rsignell-usgs/map/blob/rich/index.js#L241

2) You can set the initial view to be the gulf of maine
https://github.com/rsignell-usgs/map/blob/rich/wwwroot/testing/nfwf.json#L15-L20

3) You can change the default base map:
https://github.com/rsignell-usgs/map/blob/rich/wwwroot/testing/nfwf.json#L21

4) Add the domain of every data source to the `proxyDomains` list in `config.json`:
https://github.com/rsignell-usgs/ehzrap/blob/master/config/config.json#L2-L27

5) If the server supports CORS, then add it to the `corsDomains` list in the dataset specification file:
https://github.com/rsignell-usgs/ehzrap/blob/master/config/config.json#L2-L27


