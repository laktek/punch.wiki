In version 0.4, Punch underwent major rewrite at the core. This introduced certain modifications to the flow and how projects should be organized. If your site was created using a version prior to 0.4, follow these tips may help you to migrate it to the new version.

* In the earlier versions, you had to define a layout for each page you have in the site. But with version 0.4, you can have inheritable layouts. Read the [[Layouts]] section for more details.

* Apart from the JSON files named after page names, Punch allowed you to define extended content such as Markdown files inside a directory named by the page name. From version 0.4, these extended directory names must be preceded by an underscore (eg. `index` > `_index`). This will allow you to easily figure out the extended content directories from the directories used for separatng sections.

* Some of the old configuration options became obsolete and some new configuration options were added. Check [[Configuration Options]] for all available configurations. 

* To publish a site, now you only need to run `punch publish` (or `punch p`). No need of specifying the strategy when running the command. Instead, you have to specify the strategy and options in `config.json` as follows:

```javascript
	"publish" : {
		"strategy" : "s3", 
		"options" : {
		  "key" : "key"
		, "secret" : "secret"
		, "bucket" : "bucketname"
		}
	}
```

* In early versions, it was possible to use Punch's renderer also on client side. However, with the version 0.4 this would not be possible as it depends on Node.js' Event Emitter. However, We are planning to introduce a improved workflow for client-side rendering in the future.

