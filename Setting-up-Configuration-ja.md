Configurationの設定
========================

設定は以下の流れになります。

1. Configuration.jsonファイルを作成する
1. Configuration.jsonファイルをインターネット上に公開する
 * Dropboxなどのストレージサービスの[公開リンク](https://www.dropbox.com/ja/help/16)が利用できます
1. watchappのSettingsより上記URLを設定する

## configuration.json

基本的なConfigurationファイルは以下のような形式になります。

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

* ``clientKey``{string}, ``deviceId``{string} は [IRKit Internet HTTP API](http://getirkit.com/#IRKit-Internet-API) の手順に従って取得できる文字列です
* ``commands`` {Array} は ``name``(名前) と ``message``(赤外線信号) を属性に持つオブジェクトの配列で、最大32個持つことができます
 * ``name`` {string} は 32 Byte 制限の文字列です
 * ``message`` {string} は IRKit Device HTTP APIの[GET /messages](http://getirkit.com/#get-/messages)などで取得可能な文字列です、``"``を``\"``にエンコードしてください

次のようなオプションもあります。

* ``internetHttpApi``{string}: [IRKit Internet HTTP API](http://getirkit.com/#IRKit-Internet-API)のエンドポイントです、デフォルト値は ``"https://api.getirkit.com/1"`` です
* ``useDeviceAPI``{boolean}: ``true``の場合は[IRKit Device HTTP API](http://getirkit.com/#IRKit-Device-API) を使用します、デフォルトは``false``です
* ``privateAddress``{string}: [IRKit Device HTTP API](http://getirkit.com/#IRKit-Device-API) を使う場合の IRKit のIPアドレスです、``useDeviceAPI`` が ``true`` の場合に有効です