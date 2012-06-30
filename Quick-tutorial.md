This tutorial will show you how to create a simple HTML site with Punch, preview it and then publish it to the web.

* First of all, let's create the structure for new site by running `punch setup mysite`. 

  This will create a new directory named `mysite` in your current path, inside this directory you will find two directories named `templates` and `contents`. Also, there is a file called `config.json`, which holds the default configurations for the site.

* Next, I will move on to create the templates for the site. I prefer using [HTML5 boilerplate](http://html5boilerplate.com/) as a scaffold for my site templates, so I download and extract its stripped version. 

* I'm creating the template for the index page by renaming `index.html` to `index.mustache`. [Mustache](http://mustache.github.com/) is a template format Punch can render. 

Here's the body of my template for the index page:

```mustache
	<body>
		<header>
			<h1>{{title}}</h1>
		</header>

		<div role="main">
			<img src="{{avatar}}" alt="My avatar"/>
			<p>{{content}}</p>
		</div>
	</body>
```

