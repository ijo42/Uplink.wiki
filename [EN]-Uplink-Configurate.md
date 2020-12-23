Configurate

##### Content of Uplink.json:

Parameter `clientId` is the **App Id** from Discord Console

`smallDataUid` - Uid of small icon (late referenced in `displayUrls.small`)

`hideUnkownIPs` - if true, IP addresses that are not whitelisted will be displayed as *unknown-server*

The `displayUrls` block is responsible for links up to *.JSON resources

##### displayUrls

In this block you must set links to .JSON resource.

You may use:

* Direct web-link to .JSON. It's been proceeds independently of App Id. (link ends with `.json`)
* Link to web-folder. It's will search this folder for `${appid}.json` file. (link ends with `/`)
* Local-file-configuration. It's will search file with specified name in /config/Uplink folder (start with `file://`)

so, displays.

* `gui` is responds for translations. Please, be care for placeholders (`%s`)
* `server` is responds for game-servers. Where player play.
* `small` is list of asset of small icon. Usually, the icon of a project or mod pack. UID from there must equals with config definition. 

Examples.

1. Translation for ru in local-file-definition

   Put File ru.json (must be `*.json`) in /config/Uplink (/config/Uplink/ru.json)

   Set `displayUrls.gui` in config to `file://ru.json`

   Enjoy!

2. Project-based Presence

   Put File presence.json to root of your site (e.g `example.com/presence-servers.json`)

   Set `displayUrls.server` to `https://example.com/presence-servers.json`

   Enjoy!

3. Github-Fork-Based Presence

   Fork me!

   Upload to `data` branch onto folder `data/server` .JSON file with your's App ID (`${appid}.json`)

   Set displayUrls.server to `https://raw.githubusercontent.com/${github-username}/Uplink/data/data/server/`

   It's will parse folder by key `${appid.json}`. If findn't will use default *in-jar config*

   Enjoy

4. If you try but can't find *displayUrls Examples*

   Just go to `https://github.com/ijo42/Uplink/tree/data/data` it's all there

5. Also Asset Examples

   `https://github.com/ijo42/Uplink/tree/data/ExampleAssets` with default keys