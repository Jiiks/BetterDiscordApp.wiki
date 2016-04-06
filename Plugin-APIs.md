IMPORTANT: Name your plugins `*.plugin.js` this will be enforced in the plugin loader soon.

##Building a plugin
Take a look at the [Example Plugin](https://gist.github.com/Jiiks/71edd5af0beafcd08956) for a template

Checkout some of the plugins from the official [BetterDiscord Repository](https://github.com/Jiiks/BetterDiscordApp/blob/master/Plugins).

If you're interested in highly random and experimental plugins, checkout [BlueScreams Repository](https://github.com/Bluscream/BetterDiscord-Plugins-and-Themes/tree/master/plugins)

Currently available [BdApi](https://github.com/Jiiks/BetterDiscordApp/blob/master/js/bdapi.js) functions:
```js
//Join a server with invite code
BdApi.joinServer("code");
//Inject css to `head` element with identifier, don't forget to remove it on stop
BdApi.injectCSS("id", "css");
//Clear your css
BdApi.clearCSS("id");
//Interact with other plugins
BdApi.getPlugin("name");
//Currently pointless since the ipc doesn't have any backend returns
BdApi.getIpc();
//Get the BetterDiscord core module
BdApi.getCore();
//Attempts to return username by userid
BdApi.getUserIdByName("name");
//Attempts to return userid by username
BdApi.getUserNameById("id");
//BdApi.setPlaying("game"); Disabled for now
//BdApi.setStatus("status"); Disabled for now
//Displays a simple alert box, will be moved to BdApi.alert("title", "content") soon
Core.prototype.alert("title", "text")
```

##Details

####Plugins are limited to one file.
There can be multiple files in the BetterDiscord plugins directory, but to prevent junk and prevent future collisions,
it is best practice to include your entire plugin within one .js file.

####Plugins have a special identifier
BetterDiscord requires two lines at the beginning of a plugin file to identify it:
```
//META{"name":"testPlugin"}*//
function testPlugin() {}
```

Without these, your plugin will not be identified by BD properly and will not show up in the list.


####Discord isn't just a browser
Discord is node.js and chromium as one. BetterDiscord plugins can use all native node.js functions and modules.
It is possible to include pure js node modules within your plugin using webpack. Any modules that require
compilation and/or do not have pure js alternatives will of course not work.

####Plugins are susceptible to throttling.
By default, Discord will throttle plugins when Discord is minimized.
Currently there are no in-plugin workarounds to fix this.
Throttling is the same as chromium, functions like setInterval and setTimeout will be throttled to at least 1000ms

####Add namespaces to your events.
When creating selectors like $(document).on('dblclick'), instead use a namespace such as
$(document).on('dblclick.dce') in order to easily unload the event with $(document).off("dblclick.dce")
without unloading all dblclick events.






