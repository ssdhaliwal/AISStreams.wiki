# AISStreams
### AIS Live Vessel Tracker (updated for development release)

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
			</attributes>
		</service>
	</services>
...
<application>
```

### Websocket test view
- Update the websocket host/port to reflect the end-point clients will connect to get updates.
- AISClient/index.html file located under references/ is configured to connect to the default config port above.  Update it to connect to the websocket host/port.

### JSON track object

## References
- See AISParser WIKI