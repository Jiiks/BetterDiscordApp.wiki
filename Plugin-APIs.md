**The current version of BetterDiscord is deprecated and will only receive bug fixes. You may want to develop plugins for [BetterDiscord v2](https://github.com/JsSucks/BetterDiscordApp) instead, however it is in active development and the plugin API has no documentation and is subject to change.**

IMPORTANT: Name your plugins `*.plugin.js` or they won't load.

## Building a plugin

Take a look at the [Example Plugin](https://gist.github.com/Jiiks/71edd5af0beafcd08956) for a template.

Checkout some of the plugins from the official [BetterDiscord repository](https://github.com/Jiiks/BetterDiscordApp/blob/master/Plugins).

Currently available [BdApi](https://github.com/Jiiks/BetterDiscordApp/blob/master/dev/js/12api.js) functions:

```js
// Join a server with invite code
BdApi.joinServer("code");
// Inject CSS to `head` element with identifier, don't forget to remove it on stop
BdApi.injectCSS("id", "css");
// Clear your CSS
BdApi.clearCSS("id");
// Interact with other plugins
BdApi.getPlugin("name");
// Currently pointless since the ipc doesn't have any backend returns
BdApi.getIpc();
// Get the BetterDiscord core module
BdApi.getCore();
// Attempts to return userid by username
BdApi.getUserIdByName("name");
// Attempts to return username by userid
BdApi.getUserNameById("id");
// Displays a simple alert box, will be moved to BdApi.alert("title", "content") soon
Core.prototype.alert("title", "text");

// Save some information to disk (as JSON)
bdPluginStorage.set(pluginName, key, value);
// Get the stored information
bdPluginStorage.get(pluginName, key);
```

## Third-party libraries

Some plugin developers have written their own libraries for developing plugins (some functions, such as monkey patching and accessing Discord's webpack modules are built into BDv2):

- [Lib Discord Internals](https://github.com/samogot/betterdiscord-plugins/tree/master/v2/1Lib%20Discord%20Internals) \[1]
- [Zere's Plugin Library](https://github.com/rauenzi/BetterDiscordAddons/blob/master/Plugins/PluginLibrary.js) \[1]
- [BDfunctionsDevilBro](https://github.com/mwittrien/BetterDiscordAddons/blob/master/Plugins/BDfunctionsDevilBro.js) \[2]

\[1] Licensed under the MIT license  
\[2] Not licensed

## Details

### Plugins are limited to one file

There can be multiple files in the BetterDiscord plugins directory, but to prevent junk and prevent future collisions, it is best practice to include your entire plugin within one file.

### Plugins require a special header

BetterDiscord requires two lines at the beginning of a plugin file to identify it:

```js
//META{"name":"testPlugin"}*//
function testPlugin() {}
```

Without these, your plugin will not be identified by BD properly and will not show up in the list.

### Discord isn't just a browser

Discord is Node.js and Chromium as one. BetterDiscord plugins can use all built-in Node.js functions and modules. It is possible to include pure JS modules within your plugin using [webpack](https://webpack.js.org) or any other JS module bundler. Native modules will work, but are not supported (at least until BDv2 is released) and you'll have to compile and distribute binaries for the following platforms:

- Windows 32-bit with Electron 1.6 (Node.js API version 53)
- Darwin (macOS) 64-bit with Electron 1.6 (Node.js API version 53)
- Linux 64-bit with Electron 1.6 (Node.js API version 53)

For Discord Canary (and likely PTB and stable soon) you'll need binaries for these platforms:

- Windows 32-bit with Electron 2.0 (Node.js API version 57)
- Darwin (macOS) 64-bit with Electron 2.0 (Node.js API version 57)
- Linux 64-bit with Electron 2.0 (Node.js API version 57)

### Plugins are susceptible to throttling

By default, Discord will throttle plugins when it is minimised or otherwise not visible onscreen. Currently there are no in-plugin workarounds for this. Throttling is the same as Chromium, functions like `setInterval` and `setTimeout` will be throttled to at least 1000ms.

### Add namespaces to your events

When listening on events like `$(document).on('dblclick', ...)`, use a namespace such as `$(document).on('dblclick.myplugin', ...)` in order to easily unload all events with `$(document).off('dblclick.myplugin')` without affecting Discord and other plugins.