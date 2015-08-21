# IndexedDB
## ReplayDatabase

Tables:
* failed_info
* failed_replays
* replay
* info

Format:

failed_info

* name
* failure_type
* message
* replay_id
* version {string} - if from upgrade error, supposed version of replay.

failed_replays

* info_id
* data {string} - stringified 

## TaskDatabase

* renders

# FileStorage

# chrome.storage.local

* textures
* default_textures
* options
