I am really excited and happy to see the dashboard becoming a reality. This week, we have focussed on 3 majors tasks namely, implementation of journal module, l10n.js locale implementation and converting the API and dashboard as a single node process so that it becomes easy to deploy.
 
Localization(l10n) refers to the adaptation of a product, application or document content to meet the language, cultural and other requirements of a specific target market (a locale). For l10n implementation, we are using [webL10n](https://github.com/tarunsinghal92/webL10n/) library as it provides an easy way to change language settings without refreshing the dashboard and thus creating a smooth experience for the user.

To merge the node process for API and Dashboard, heavy restructuring of code was done. Here is the code for the main file.

```js

// require files
var express = require('express'),
	settings = require('./config/settings'),
	app = express(),
	ini = settings.load();

//configure app setting
require('./config/main')(app, ini);

// include api routes
require('./api/route')(app, ini);

// include dashboard routes
require('./dashboard/route')(app, ini);

// Start listening
app.listen(ini.web.port);
console.log("Sugarizer Server is listening on port " + ini.web.port + "...");

//export app for testing
module.exports = app;
``` 

write about single node process
2. journal module
3. locale implementation