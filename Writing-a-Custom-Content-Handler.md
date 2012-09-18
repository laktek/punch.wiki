By writing a custom content handler, you can fetch data for your site from any source that can output JSON. This could be a relational database like Postgre, REST API to a web service, document store like MongoDB or a backend service like Firebase. By writing custom content handler you can get Punch to power any kind of a site you want.

In [FavTweets](https://github.com/laktek/favtweets) example, it uses a custom content handler to connect with Twitter API and fetch favorite tweets of a user.

Here's how an implmentation of custom content handler would look like: 

```javascript
	module.exports = {

		isSection: function(request_path) {
			return false;
		},

		negotiateContent: function(request_path, file_extension, request_options, callback) {
			var self = this;
			var error = null;
			var content = {};
			var response_options = {};
			var last_modified = new Date();

			return callback(error, content, response_options, last_modified);
		}
	}
```

Basically, it should implement two functions. Namely, `isSection` and `negotiateContent`.

In Punch, directory paths such as `/blog`, `/archive/code` are treated as sections and an `index` file in the directory will be rendered when such paths are called. Depending on the structure of your site, you can specify which paths should be sections. If your site just have a flat structure, you can simply return false.

Punch will call the `negotiateContent` function, to fetch contents for a given path. Following arguments will be passed with the call: request_path, file_extension, [[request_options|Request Options]] and a callback. 

After fetching content, you must invoke the callback, as shown in the example. 

**Note**: [[Response Options]] defines a list of `response_options` you can set. 

### How to use a custom content handler

To use a custom content handler in a project, you have to define it as a plugin in project's configuration (`config.json`). 

		"plugins": {
			"content_handler": "custom_content_handler" 
		}

Note that, plugin's path should be a valid [Node.js module path](http://nodejs.org/api/modules.html#modules_modules).
