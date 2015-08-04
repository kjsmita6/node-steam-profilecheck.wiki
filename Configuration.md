There is an example config in the example folder, but for full documentation you can look at this table.

To initialize the bot, you must `require` the module. You do this by doing 
```javascript
var ProfileCheck = require('steam-profilecheck');
```

Once it is required, you must instantiate it. You do this by typing after it
```javascript
var Bot = new ProfileCheck(username, password, options);
```
Where `username` is your steam login name, `password` is the password, and `options` is an object that matches the information in the table below:

Option Name | Usage| Type | Default Value | Required
------------|------|------|---------------|---------
guardCode   | Steam guard code received by email | String | None | If no sentryfile, yes
gamesPlayed | Array of appIDs to idle in | Integer | None | No
sentryfile | Name of the sentry (ssfn) file that is generated to store steamguard information | String | username.sentry | No
steamrep | Whether to look up a steamID in steamrep | Boolean | True | No
log_colorize | Whether to colorize the console output | Boolean | True | No
log_timestamp | Whether to put timestamps in the console | Boolean | True | No

Once your config file is complete, you need to call
```javascript
Bot.connect();
``` 
to connect your bot to the steam network. Once this is done, you may get an error. If you have steamguard enabled in your account you will get `warn: 63`. 63 means that steamguard requires a guard code. When you get this error, the bot will stop and the process will exit with error code 1. Once you receive the email from steamguard, enter the code in the guardCode option in your config file and restart it. It was successful if it says `info: Logged in!`. If you get `warn: 65`, that means the guardCode was wrong. Once it logs in, delete the guardCode option from your config file to prevent getting 65. 

And that's all. Now your bot is logged in and blocking all private profiles and scammers. If you need any help, please feel free to contact me via one of the methods in the readme or open an issue.


