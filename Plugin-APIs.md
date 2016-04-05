##API functions provided by BetterDiscord, BetterAPI and webSock
This should help you if you want to write a plugin yourself :)
You should also check out the [testPlugin.js](https://github.com/Bluscream/BetterDiscord-Plugins-and-Themes/blob/master/plugins/testPlugin.plugin.js).

Currently available [BdApi](https://github.com/Jiiks/BetterDiscordApp/blob/master/js/bdapi.js) functions:
```js
BdApi.joinServer("code");
BdApi.injectCSS("id", "css");
BdApi.clearCSS("id");
BdApi.getPlugin("name");
BdApi.getIpc();
BdApi.getCore();
BdApi.getUserIdByName("name");
BdApi.getUserNameById("id");
Core.prototype.alert("title", "text")
```