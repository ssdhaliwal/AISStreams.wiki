# AISStreams
### AIS Live Vessel Tracker (v1.0.4)

Capable of handling the entire CONUS NAIS stream live; over 16K vessels.  
- Supports MSGs 1, 2, 3, 5, 18, 19, and 9.
- Provides 10 prior position history
- Purge of latent tracks based on configuration settings in days
- Websocket notification on add, update, and remove

## Requirements for AISParser

- [x] Support over 7K vessels.
- [x] Support live notifications.
- [x] Support co-relation between MSG 5 and position reports.

## Dependencies

* ElsuFoundation
* Commons-codec 1.12
* AISParser

## Using the streams project with live AIS base station
- Running streams "java -jar AISStreamServer.jar"

### configuration file update
- add following additional items to the AISParser configuration
- change the realtime connector host/port
- site.name and site.id are local control items to differentiate the logs

```
<application>
...
	<services>
		<key name="websocket.debug">false</key>
		<key name="websocket.host">localhost</key>
		<key name="websocket.port">18447</key>
		<key name="latency.cleanup.time">60000</key>
		<key name="latency.cleanup.span">5</key>
		<key name="latency.purge.span">15</key>
		<key name="latency.purge.days">1</key>
		<key name="processing.threads">20</key>
		<!--  all/6, debug/5, info/4, warn/3, error/2, fatal/1, none/0 -->
		<key name="processing.debug">error</key>
		<key name="sender.port">31414</key>
		<key name="sender.file">E:\development\opt\nbspace-mars\AISParser\references\test\003669771_20200825.log</key>
		<key name="sender.interval">0</key>
		<activeList>realtime</activeList>
...
		<service name="realtime">
			<attributes>
				<key name="type">net</key>
				<key name="site.host">localhost</key>
				<key name="site.port">31414</key>
				<key name="monitor.noDataTimeout">2500</key>
				<key name="monitor.idleTimeout">5000</key>
				<key name="localStore.mask">%s_%s_%s.txt</key>
				<key name="localStore.directory">services/data/</key>
				<key name="log.rollover.frequency">5</key>
				<key name="log.rollover.periodicity">MINUTE</key>
				<key name="site.name">NAIS</key>
				<key name="site.id">1004</key>
				<!--  raw, matched, none (note logging will affect performance) -->
				<key name="log.type">matched</key>
			</attributes>
		</service>
	</services>
...
<application>
```

### Websocket test view
- Update the websocket host/port to reflect the end-point clients will connect to get updates.
- AISClient/index.html file located under references/ is configured to connect to the default config port above.  Update it to connect to the websocket host/port.

### JSON track object (2 formats)
- native parsed message
```
{
  "transponder":"A",
  "type":1,
  "typeText":"Position report - Class A Scheduled",
  "repeat":0,
  "mmsi":368038090,
  "status":8,
  "statusText":"Under way sailing",
  "rateOfTurn":-127.0,
  "speed":0.0,
  "accuracy":false,
  "logitude":-90.20349,
  "latitude":29.120314,
  "course":360.0,
  "heading":511,
  "second":50,
  "maneuver":0,
  "maneuverText":"Not available (default)",
  "raim":false,
  "radio":82156,
  "commState":{
	 "syncState":0,
	 "syncStateText":"UTC direct",
	 "csSOTDMA":{
		"accessScheme":"SOTDMA",
		"timeout":5,
		"receivedStations":472
	 }
  },
  "commtech":"SOTDMA",
  "aisVersion":2,
  "imo":8964836,
  "callSign":"WDK2707",
  "shipName":"GOL SAPPHIRE",
  "shipType":0,
  "shipTypeText":"Not available (default)",
  "dimension":{
	 "toBow":9,
	 "toStern":35,
	 "toPort":7,
	 "toStarboard":4
  },
  "epfd":15,
  "epfdText":"Undefined",
  "month":0,
  "hour":24,
  "day":0,
  "minute":60,
  "daught":3.7,
  "destination":"",
  "dte":0,
  "dteText":"Available",
  "assignedMode":0,
  "regional":0,
  "cs":false,
  "display":false,
  "dsc":false,
  "band":false,
  "msg22":false,
  "assigned":false,
  "commFlag":0,
  "commFlagText":"SOTDMA",
  "aidType":"",
  "aidTypeText":"",
  "offPosition":"",
  "virtualAid":"",
  "partNumber":"",
  "auxiliary":"",
  "vendorId":"",
  "model":"",
  "serial":"",
  "positionHistory":[
	 {
		"speed":0.0,
		"longitude":-90.2035,
		"latitude":29.120317,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:17.017 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.20348,
		"latitude":29.120314,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:16.016 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.20348,
		"latitude":29.120317,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:16.016 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.20347,
		"latitude":29.12032,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:16.016 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.20347,
		"latitude":29.1203,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:16.016 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.203476,
		"latitude":29.120314,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:16.016 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.20348,
		"latitude":29.120306,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:16.016 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.20349,
		"latitude":29.12031,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:16.016 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.20348,
		"latitude":29.120323,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:16.016 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.20348,
		"latitude":29.120314,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:16.016 UTC"
	 },
	 {
		"speed":0.0,
		"longitude":-90.20348,
		"latitude":29.120314,
		"course":360.0,
		"heading":511,
		"updateTime":"2020-11-01 23:59:17.017 UTC"
	 }
  ],
  "createTime":"2020-11-01 23:58:29.029 UTC",
  "updateCounter":487,
  "period":"PT47.502S",
  "updateTime":"2020-11-01 23:59:16.016 UTC"
}
```

- websocket message is provided in json data array
```
{
   "message":[
      "A",
      1,
      "Position report - Class A Scheduled",
      0,
      368038090,
      8,
      "Under way sailing",
      -127.0,
      0.0,
      false,
      -90.20349,
      29.120314,
      360.0,
      511,
      50,
      0,
      "Not available (default)",
      false,
      82156,
      {
         "syncState":0,
         "syncStateText":"UTC direct",
         "csSOTDMA":{
            "accessScheme":"SOTDMA",
            "timeout":5,
            "receivedStations":472
         }
      },
      "SOTDMA",
      2,
      8964836,
      "WDK2707",
      "GOL SAPPHIRE",
      0,
      "Not available (default)",
      {
         "toBow":9,
         "toStern":35,
         "toPort":7,
         "toStarboard":4
      },
      15,
      "Undefined",
      0,
      24,
      0,
      60,
      3.7,
      "",
      0,
      "Available",
      0,
      0,
      false,
      false,
      false,
      false,
      false,
      false,
      0,
      "SOTDMA",
      "",
      "",
      "",
      "",
      "",
      "",
      "",
      "",
      "",
      [
         {
            "speed":0.0,
            "longitude":-90.2035,
            "latitude":29.120317,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:17.017 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.20348,
            "latitude":29.120314,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:16.016 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.20348,
            "latitude":29.120317,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:16.016 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.20347,
            "latitude":29.12032,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:16.016 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.20347,
            "latitude":29.1203,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:16.016 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.203476,
            "latitude":29.120314,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:16.016 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.20348,
            "latitude":29.120306,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:16.016 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.20349,
            "latitude":29.12031,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:16.016 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.20348,
            "latitude":29.120323,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:16.016 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.20348,
            "latitude":29.120314,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:16.016 UTC"
         },
         {
            "speed":0.0,
            "longitude":-90.20348,
            "latitude":29.120314,
            "course":360.0,
            "heading":511,
            "updateTime":"2020-11-01 23:59:17.017 UTC"
         }
      ],
      "2020-11-01 23:58:29.029 UTC",
      487,
      "PT47.502S",
      "2020-11-01 23:59:16.016 UTC"
   ],
   "state":"update"
}
```

## References
- See AISParser WIKI

## Release notes
