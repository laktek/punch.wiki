Helpers provide a simple, but powerful way to augment a page's output at the time of rendering. This can be useful to add context specific data into the page (such as current time or current path) or to enhance existing data.

Punch ships with a minimal set of [[default helpers|Helpers]]. But you can easily create your own helpers as per your requirements. 

[AssetBundleHelper](https://github.com/laktek/punch/blob/master/lib/helpers/asset_bundle_helper.js), which is available in Punch as a default helper and [SiteHelpers](https://github.com/laktek/favtweets/blob/master/site_helpers.js) in [FavTweets](https://github.com/laktek) are good case studies to understand the capabilities of helpers.

### Setup

Punch will load (require) all available helpers when you start the server or calls `punch generate`. After loading a helper, Punch will call the `setup` function of the helper. It will pass configuration options defined for the site as an object.

```javascript
	setup: function(config) {
		// initialize and store any required configuration settings
	}
```

### Lifecycle

When serving a request, Punch will call the `get` function in each available helper with the following arguments: request path, file extension, [[request options|Request Options]] and a callback.

```javascript
	get: function(basepath, file_extension, options, callback){
		var error = null;
		var tag_helpers = {};
		var block_helpers = {};
		var response_options = {};
		var last_modified = new Date();

		return callback(error, { "tag": tag_helpers, "block": block_helpers }, response_options, last_modified);
	}
```

The `get` function, should invoke the callback with the arguments as specified in the example. If there's an error Punch will ignore any other arguments passed. 

### Tag & Block Helpers

Tag and block helpers defines special tags that you can use in the layouts. Primary difference between a tag and block helper is, tag helper cannot accept arguments (eg. `{{timestamp}}`), while block helper can accept arguments (eg. `{{#upcase}}hello{{/upcase}}`). In Mustache, block helpers are treated as lambda sections. 

### Response Options

Apart from the tag and block helpers, you can pass another object called `response_options`. [[Response Options]] defines a list of `response_options` you can set. 

The following code is from the [SiteHelper](https://github.com/laktek/favtweets/blob/master/site_helpers.js) of [FavTweets](https://github.com/laktek/favtweets) example. See how it sets a cookie using response options.

```javascript
	get: function(basepath, file_extension, request_options, callback) {
		var self = this;
		var response_options = { "header": {} };

		if (basepath === "/index") {
			response_options.header["Set-Cookie"] = "bg=" + getRandomInt(0, 1);
			return callback(null, { "index": true }, {}, response_options); 
		} else {
			return callback(null, { "index": false }, {}, response_options); 
		}
	}
```

### Last Modified

You can optionally pass a last modified date for a helper call. This is useful for invalidating the cache and force rendering.

### How to use a custom helper 

To use a custom helper in a project, you have to define it as a plugin in project's configuration (`config.json`). 

		"plugins": {
			"helpers": {
				"custom_helper": "custom_helper_path" 
			}
		}

Path of the custom helper should be specified as a valid [Node.js module path](http://nodejs.org/api/modules.html#modules_modules).

