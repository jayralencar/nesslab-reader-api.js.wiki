Create a new object just requiring the module:
```js
var reader = require('nesslab-reader-api');
```

## reader.connect(ip, port);
The connection will trigger the events **error** or **connect**

## reader.init();
Init reading tags - Event called: **tag**

## reader.stop();
Stop reading tags

## reader.close();
Shutdown the socket connection.

## reader.reboot();
Reboot reader

## reader.disableAntenna(antennaport[, callback]);
Disable antenna reading by port;

## reader.enableAntenna(antennaport[, callback]);
Enable antenna reading by port;







