Here's a step by step guide on how to create a simple HTML site using Punch.

* First of all we should create a new directory for our site. (`mkdir awesome_site`)

* Then, go inside the directory (`cd awesome_site`) and run the command `punch setup`.

* This will create two directories to hold `templates` and `contents`. Also, it will add a `config.json` file which contains the default configuration for Punch.

* Say we want to have a page called `about.html`, to give an overview of the company and details of the team members.

* First we must create a corresponding template for the page inside `templates` directory.

* Here's how our `about.mustache` template will look like.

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
		</ul>
	</body>
	</html>
```

* Now inside `contents` directory let's create a file called `about.json` to hold the corresponding content.

* We'll add the following content in `about.json`.
  
```json
	{
		"title": "About Us",
		"team": [
			{
				"name": "Pointy-Haired Boss",
				"bio": "Incompetent Manager"
			},

			{
				"name": "Wally",
				"bio": "Senior Engineer"
			},

			{
				"name": "Dilbert",
				"bio": "Engineer"
			}
		]
	}
```

* We also have a lengthy company overview written in markdwon format. Instead of adding it to the `about.json` file, we'll be keeping it seperately. For that we create a new directory named `about` inside the `contents` directory and save the markdown file there as `overview.markdown`.

* To generate and view the site, go back to the top-most directory (`cd ../`) and run the command `punch server`.

* This will start the Punch dev server on port `9009` and store the generated pages in a directory named `public`.

* Finally, point your browser to `http://localhost:9009/about.html` to see the generated about page.
