##### BandagedBD
###### Windows and Mac
Re-run the installer program to uninstall BetterDiscord

###### Linux
`betterdiscordctl uninstall`

##### Original BetterDiscord
###### Windows:
* Navigate to `%AppData%\discord[branch]\<version>\modules\discord_desktop_core`
* or run `cmd /c echo module.exports = require('./core.asar'); > %appdata%\discord\0.0.300\modules\discord_desktop_core\index.js`
* Replace `0.0.300` with current Discord version
 ###### OSX:
* Navigate to `~/Library/Application Support/discord[branch]/<version>/modules/discord_desktop_core`
 ###### Linux:
* Navigate to `~/.config/discord[branch]/<version>/modules/discord_desktop_core`
  or `$XDG_CONFIG_HOME/discord[branch]/<version>/modules/discord_desktop_core`

<br>

* delete the `core` folder
* if `index.js.old` exists then delete `index.js` and rename `index.js.old` to `index.js`
* if `index.js.old` does not exist then edit `index.js` to `require('./core.asar')` instead of `require('./core')`
* restart discord