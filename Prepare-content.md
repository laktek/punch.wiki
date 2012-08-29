When rendering templates, Punch will look for the corresponding content in `contents` directory. For example, if you have template called `templates/about/company_history.mustache`, its content should be available in `contents/about/company_history.json`.

### Content Extensions

By default, Punch expects the content to be available as a `JSON` document. Apart from that, you can have provide any additional content as a directory. For the above example, this directory should be `cotents/about/company_history`. Inside this directory content should be available in formats that Punch can parse (currently Punch can parse `JSON` and `markdown`). So content files inside `company_history` directory could be `overview.markdown`, `timeline.json`, `past_directors.json` & etc.

### Shared Content

If you create a JSON file with the name `shared.json` or a directory named `shared` directly under `contents`, its content can be consumed by all templates of your site. For example, you can use `shared.json` to set the main navigation links of the site.

```json
	{
		"navigation": [
			{
				"title": "Home",
				"link": "index.html"
			},
			{
				"title": "About",
				"link": "about.html"
			},
			{
				"title": "Services",
				"link": "services.html"
			},
			{
				"title": "Contact",
				"link": "contact.html"
			}
		]
	}
```
