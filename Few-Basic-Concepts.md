Punch helps to maintain a site easily, by separating the content from its presentation. 

Basically, you will have to place the presentational elements used for the site (layouts, precompiled and static assets) in the `templates` directory. As the name implies, `contents` should contain the contents used for the site. 

This is how the file structure of a typical Punch project would be look like:

	.
	| -- config.json
	| -- contents
	|    | -- about.json
	|    | -- _about
	|    |    | -- history.markdown
	|    | -- services 
	|    | 		| -- web_design.json 
	|    | 		| -- web_hosting.json 
	|    | 		| -- seo.json 
	| -- templates
	|		 | -- _layout.mustache
	|    | -- assets
	|    |    | -- logo.jpg
	|    | -- index.mustache
	|    | -- services 
	|    | 		| -- _layout.mustache 

