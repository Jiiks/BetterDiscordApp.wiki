### FAQ Page

This is the FAQ page. Here we will post answers to common questions and fixes to common errors.
If you have a problem, search for it here. We might have a fix.

## I get the following error: "EPERM: operation not permitted..."
Close Discord and run the installer again. It *should* work

## I found a problem! When will it be fixed?
Never, if you don't send an issue here (use the tab Issues on the top of the page)

### Which emotes does BetterDiscord support?
The list is over here - http://betterdiscord.net/emotes

## How to uninstall BetterDiscord?
Answer: Since BetterDiscord doesn't have an uninstall button like most programs, you need to uninstall it by deleting some folders (Note that I am working on a .bat script to automatically delete those for you)
- %appdata%\BetterDiscord
- %localappdata%\Discord\app-x.x.xxx\resources\node_modules\BetterDiscord
- %localappdata%\Discord\app-x.x.xxx\resources\app

## I hate the christmas decorations! How can I remove them?!
It's actually very simple. Just add this code to your Custom CSS                   
`nodecor{} nobottomsnow{} nosnow{} nosantasled{}`  

## I get a JavaScript error on startup!
Solution 1: Delete all the files in `%appdata%\BetterDiscord`                                                       
Solution 2: If that doesn't work, download this file (http://bit.ly/1OTrsf1), and put it in `%appdata%\BetterDiscord`

## How do I install a theme/plugin
To install a plugin, download the file, and put it in `%appdata%\BetterDiscord\plugins`                             
The same goes for themes, but you need to put them in `%appdata%\BetterDiscord\themes`

## Where's `%appdata%\BetterDiscord\` on OS X?
Its equivalent is `~/Library/Preferences/BetterDiscord/`.  
From Finder do `CMD + Shift + G` and type `~/Library/Preferences/BetterDiscord/`. There should be the `plugin` and `theme` folders if BetterDiscord is installed.

*If there are any frequently asked questions that haven't been covered let me know!*