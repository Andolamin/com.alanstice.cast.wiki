#### API Methods
- (none)
  - [canCast](#canCast)
  - [listDevices](#listDevices)
  - [openBrowser](#openBrowser)
  - [playMedia](#playMedia)
  - [startDiscovery](#startDiscovery)
- media
  - [media/getDuration](#media_getDuration)
  - [media/getPosition](#media_getPosition)
  - [media/getStatus](#media_getStatus)
  - [media/seek](#media_seek)
- playlist
  - [playlist/jumpTo](#playlist_jumpTo)
  - [playlist/next](#playlist_next)
  - [playlist/previous](#playlist_previous)
- controls
  - [controls/fastForward](#controls_fastForward)
  - [controls/pause](#controls_pause)
  - [controls/play](#controls_play)
  - [controls/rewind](#controls_rewind)
  - [controls/stop](#controls_stop)
- volume
  - [volume/getVolume](#volume_getVolume)
  - [volume/setVolume](#volume_setVolume)
  - [volume/volumeDown](#volume_volumeDown)
  - [volume/volumeUp](#volume_volumeUp)

#### <a name="canCast"></a>luna://com.alanstice.cast.service/canCast
Subscribe to be notified if the cast service has discovered targetable devices and is ready to cast. This subscription should drive cast button visibility.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
subscribe        | true     | Boolean | *subscribe* must be **true** to subscribe for status updates
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be always be **false**, must subscribe
errorCode        | true     | Number  | *errorCode* will contain the numeric error code
errorText        | true     | String  | *errorText* will contain a description of the error
##### Subscription Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
subscribed       | false    | Boolean | *subscribed* will be **true** if the subscription is successful, **false** 
canCast          | true     | Boolean | *canCast* will be **true** if the service is ready for casting, **false** otherwise
##### Examples:
```
```
#### <a name="listDevices"></a>luna://com.alanstice.cast.service/listDevices
Indicate the service should start discovery (if it has not already).
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
subscribe        | false    | Boolean | *subscribe* should be **true** to subscribe for updates to discovered devices
##### Response:
Name             | Required | Type         | Description 
---------------- | -------- | ------------ | ----------- 
returnValue      | true     | Boolean      | *returnValue* will be **true** on success, **false** otherwise
devices          | false    | Object Array | *devices* will contain an array of [Device](#Device) objects.
##### Subscription Response:
Name             | Required | Type         | Description 
---------------- | -------- | ------------ | ----------- 
returnValue      | true     | Boolean      | *returnValue* will be **true** on success, **false** otherwise
subscribed       | false    | Boolean      | *subscribed* will be **true** if the subscription is successful, **false** otherwise
devices          | false    | Device Array | *devices* will contain an array of [Device](#Device) objects.
event            | false    | String       | *event* will be one of ["found", "lost"]
device           | false    | Device       | *device* will be the modified device
##### Error Codes:
None
##### Examples:
```
  luna-send -n 1 -f luna://com.alanstice.cast.service/listDevices {}
  {
    "returnValue": true,
    "devices": []
  }

  luna-send -i -f luna://com.alanstice.cast.service/listDevices '{"subscribe": true}'
  {
    "returnValue": true,
    "subscribed": true,
    "devices": []
  }
  {
    "event": "found",
    "device": {
      "id": "0",
      "name": "LG webOS TV",
      "type": "webOS"
    },
    "devices": [
      {
        "id": "0",
        "name": "LG webOS TV",
        "type": "webOS"
      }
    ]
  }
  {
    "event": "lost",
    "device": {
      "id": "0",
      "name": "LG webOS TV",
      "type": "webOS"
    },
    "devices": []
  }
```
#### <a name="openBrowser"></a>luna://com.alanstice.cast.service/openBrowser
Open a URL in the device browser.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
uri              | true     | String  | The target URI for browser navigation
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="playMedia"></a>luna://com.alanstice.cast.service/playMedia
Cast media (audio, video, image) to a device
##### Parameters:
Name             | Required | Type                    | Description 
---------------- | -------- | ----------------------- | ----------- 
target           | true     | String                  | Cast target: must match a found [Device](#Device) ID
media            | true     | Object OR Object array  | Must be a [Media](#Media) object, or array of [Media](#Media) objects
local            | false    | Boolean                 | Flag for if the cast content is stored locally. Default: **false**
title            | false    | String                  | Title to display with media
description      | false    | String                  | Description to display with media
subscribe        | false    | Boolean                 | Subscribe for cast status updates. May not be available on all platforms.
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Subscription Response:
Name             | Required | Type    | Description 
---------------- | -------- | --------| ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise.
subscribed       | false    | Boolean | *subscribed*, returned on first response, will be **true** if successfully subscribed, **false** otherwise
##### Examples:
```
```
#### <a name="startDiscovery"></a>luna://com.alanstice.cast.service/startDiscovery
Indicate the service should start discovery (if it has not already).
##### Parameters:
None
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be always be **true**
##### Error Codes:
None
##### Examples:
```
  luna-send -n 1 -f luna://com.alanstice.cast.service/startDiscovery {}
  {
    "returnValue": true
  }
```
#### <a name="media_getDuration"></a>luna://com.alanstice.cast.service/media/getDuration
Get the media duration
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
subscribe        | false    | Boolean | **true** to subscribe for duration updates, **false** for single poll. Will be internally abstracted as a poll interval if target platform doesn't support subscribing.
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
duration         | false    | Number  | Media duration in seconds
##### Subscription Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise.
subscribed       | false    | Boolean | *subscribed*, returned on first response, will be **true** if successfully subscribed, **false** otherwise
duration         | true     | Number  | Media duration in seconds
##### Examples:
```
```
#### <a name="media_getPosition"></a>luna://com.alanstice.cast.service/media/getPosition
Get (or subscribe to) the media position
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
subscribe        | false    | Boolean | **true** to subscribe for position updates, **false** for single poll. Will be internally abstracted as a poll interval if target platform doesn't support subscribing.
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
position         | false    | Number  | Current media position in seconds
##### Subscription Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise.
subscribed       | false    | Boolean | *subscribed*, returned on first response, will be **true** if successfully subscribed, **false** otherwise
position         | true     | Number  | Current media position in seconds
##### Examples:
```
```
#### <a name="media_getStatus"></a>luna://com.alanstice.cast.service/media/getStatus
Get (or subscribe to) the media status
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
subscribe        | false    | Boolean | **true** to subscribe for status updates, **false** for single poll. Will be internally abstracted as a poll interval if target platform doesn't support subscribing.
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
playState        | false    | String  | The media play state ("playing", "paused", etc)
playingMedia     | false    | String  | The URI (or file path) of the playing media
##### Subscription Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise.
subscribed       | false    | Boolean | *subscribed*, returned on first response, will be **true** if successfully subscribed, **false** otherwise
playState        | true     | String  | The media play state ("playing", "paused", etc)
playingMedia     | true     | String  | The URI (or file path) of the playing media
##### Examples:
```
```
#### <a name="media_seek"></a>luna://com.alanstice.cast.service/media/seek
Seek to the specified position
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
position         | true     | Number  | Seek time, must be in the range [0,duration]
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
#### Examples:
```
```
#### <a name="playlist_jumpTo"></a>luna://com.alanstice.cast.service/playlist/jumpTo
Jump to a specific item in the playlist
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
index            | true     | Number  | Playlist index to seek to
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="playlist_next"></a>luna://com.alanstice.cast.service/playlist/next
Skip to the next item in the playlist
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="playlist_previous"></a>luna://com.alanstice.cast.service/playlist/previous
Skip to the previous item in the playlist
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="controls_fastForward"></a>luna://com.alanstice.cast.service/controls/fastForward
Send the fast forward command to the device. Behavior depends on device implementation.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="controls_pause"></a>luna://com.alanstice.cast.service/controls/pause
Send the pause command to the device. Behavior depends on device implementation.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="controls_play"></a>luna://com.alanstice.cast.service/controls/play
Send the play command to the device. Behavior depends on device implementation.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="controls_rewind"></a>luna://com.alanstice.cast.service/controls/rewind
Send the rewind command to the device. Behavior depends on device implementation.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="controls_stop"></a>luna://com.alanstice.cast.service/controls/stop
Send the stop command to the device. Behavior depends on device implementation.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="volume_getVolume"></a>luna://com.alanstice.cast.service/volume/getVolume
Get the volume from the device. May not work correctly on Chromecast.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
subscribe        | false    | Boolean |  **true** to subscribe for volume updates, **false** for single poll. Will be internally abstracted as a poll interval if target platform doesn't support subscribing.
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
volume           | false    | Number  | If not error occurs, volume will be returned in range [0,100]
##### Subscription Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise.
subscribed       | false    | Boolean | *subscribed*, returned on first response, will be **true** if successfully subscribed, **false** otherwise
volume           | true     | Number  | The device volume, in range [0,100].
##### Examples:
```
```
#### <a name="volume_setVolume"></a>luna://com.alanstice.cast.service/volume/setVolume
Set the volume on the device. May not work correctly on Chromecast
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
volume           | true     | Number  | New volume value, [0,100]
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="volume_volumeDown"></a>luna://com.alanstice.cast.service/volume/volumeDown
Decrease the device volume by one.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
#### <a name="volume_volumeUp"></a>luna://com.alanstice.cast.service/volume/volumeUp
Increase the device volume by one.
##### Parameters:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
target           | true     | String  | Target [Device](#Device) ID to access
##### Response:
Name             | Required | Type    | Description 
---------------- | -------- | ------- | ----------- 
returnValue      | true     | Boolean | *returnValue* will be **true** on success, **false** otherwise
errorCode        | false    | Number  | If an error occurs, *errorCode* will contain numeric error code
errorText        | false    | String  | If an error occurs, *errorText* will contain a description of the error
##### Examples:
```
```
## Objects
##### <a name="Device"></a>Device
An object representing a connectable device
##### Properties
Name     | Type         | Description
-------- | ------------ | -----------
id       | String       | Unique identifier, used to interact with the device
name     | String       | User friendly name for representing the device in UI
type     | String       | Device type. For know, should always be webOS
##### <a name="Media"></a>Media
An object representing cast target media
##### Properties
Name     | Type         | Description
-------- | ------------ | -----------
path     | String       | URI pointing to the media or, if local flag is true, filesystem path to the media
mimeType | String       | The media's mimeType
local    | Boolean      | **true** if the media is stored locally, **false** if it's hosted