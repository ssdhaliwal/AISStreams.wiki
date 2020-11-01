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

## Using the streams project
### configuration file update
### Websocket test view
### JSON track object

## References
- See AISParser WIKI