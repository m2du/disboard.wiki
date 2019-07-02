## Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * `Splash`
* `/register`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/channels/home/:channelId`
  * `ServerIndex`
  * `DMIndex`
    * `DMListItem`
  * `MessageIndex`
    * `MessageListItem`
* `/channels/:serverId/:channelId`
  * `ServerIndex`
  * `ChannelIndex`
    * `ChannelListItem`
  * `MessageIndex`
    * `MessageListItem`