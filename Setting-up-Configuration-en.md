Setting up Configuration
========================

## Configuration setup flow.

1. Create the configration.json file
1. Publish the configuration.json file to the internet
 * You can use the [DropBox public link](https://www.dropbox.com/ja/help/16) if you don't not have a web server to publish file
1. Open watchapp's Settings and set the configuration.json url

## configuration.json

Here is a basic configuration file format.

```
{
  "clientKey": "XXXXXXXXXXXXXXXXXXXXXXXXXX",
  "deviceId": "XXXXXXXXXXXXXXXXXXXXXXXXXX",
  "commands": [
    {"name": "AirCold", "message": "{\"format\":\"raw\",\"data\":[0,1,2],\"freq\":38}"},
    {"name": "AirWarm", "message": "{\"format\":\"raw\",\"data\":[1,2,3],\"freq\":38}"},
    {"name": "AirOff", "message": "{\"format\":\"raw\",\"data\":[4,5,6],\"freq\":38}"}
  ]
}
```

* ``clientKey``{string} and ``deviceId``{string} from [IRKit Internet HTTP API](http://getirkit.com/en/#IRKit-Internet-API)
* ``commands`` {Array} is an array of ``Object``, the maximum length is ``32``. The object has ``name`` and ``message`` attributes.
 * ``name`` {string} is a name of IR Signal. 32-byte limit
 * ``message`` {string} is a IR Signal that is gotten by IRKit Device HTTP API [GET /messages](http://getirkit.com/en/#get-/messages). Use backslash escape character ``"`` to ``\"``

Advanced Options:

* ``internetHttpApi``{string}: The endpoint of [IRKit Internet HTTP API](http://getirkit.com/en/#IRKit-Internet-API). Default value: ``"https://api.getirkit.com/1"``.
* ``useDeviceAPI``{boolean}: Use the [IRKit Device HTTP API](http://getirkit.com/en/#IRKit-Device-API) instead of IRKit Internet HTTP API. Default value: ``false``.
* ``privateAddress``{string}: The IP address of IRKit to use [IRKit Device HTTP API](http://getirkit.com/en/#IRKit-Device-API). (``useDeviceAPI`` value is ``true``).