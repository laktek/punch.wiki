The `templates` directory holds the structure of your site. Punch will iterate over the files in `templates` directory to generate the output. It will check the extension of each file and if it has an extension with an associated renderer (currently, `.mustache` is the only supported render type), Punch will render that template file. Any other file will be copied as it is. Any sub-directories inside `templates` directory will also be traversed and copied to output. 

### Mustache Templates

[[Mustache | http://mustache.github.com/]] is the default template format supoorted by Punch. It is a logic-less template format, that's composed of several special directives.

Following is a sample `mustache` template.

```mustache
	<!doctype html>

	<head>
	<meta charset="utf-8">

	<title>{{title}}</title>
	</head>

	<body>

		<h1>{{title}}</h1>

	 <p>{{{overview}}}</p> 
		
		<ul>
			{{#team}}
				<li><strong>{{name}}</strong> - {{bio}}</li>
			{{/team}}
			{{^team}}
				<li>Sorry the team is empty</li>
			{{/team}
		</ul>
	</body>
	</html>
```
Let's try to understand the directives used in it.

* `{{title}}` is a variable, Punch will look for its value in the corresponding content file. By default, variables are HTML escaped. If you want to use unescaped values, use the 3-curly brace surrounding (eg. `{{{overview}}}`).
* `{{#team}...{{/team}}` is a block. It can correspond to either a boolean, an array or an object. You can also specify a alternate block `{{^team}...{{/team}}` to render when content is empty or falsy.

### Partial Templates

If any template file's name starts with an underscore(`_`), it is treated as a partial template. They won't be rendered directly, but can be rendered inside a main template.

For example, you can create a partial template called `_sidebar.mustache` and then render it inside a main template like this:

```mustache
	<div>
		{{> sidebar }}	
	</div>
```

**Note:** You can include the desired output file's extension in the template filename itself. For example, if you have a template file named `articles.rss.mustache` its rendered output would be `articles.rss`. If no special extension given, output files will be rendered with the default `output_extension`, which is `.html`.
