### Contents and Templates

Contents are the information you want to communicate to the user.
With Templates we define the best way to represent the contents to user.

Punch maintains a clear seperation between contents and templates. Most CMS and static-site generators fails at this dist
* Only designers should touch the templates.
* Contents no longer means one big block of HTML.

### Static vs Dynamic Sites

### How to organize files?

Unlike other web frameworks, Punch doesn't enforce a rigid file structure to follow. Basically, Punch expects your project to have 2 directories to store the templates and contents. Configurations can be defined in a single `config.json` file or can be defined in multiple files stored in `config` directory. Your site's structure will be defined in the way you organize your templates and contents. Check the section [[Site Structure]].

Here's how a typical Punch project would be organized.
	
	.
	| -- config
	|		 | -- general.json
	|		 | -- plugins.json
	|		 | -- bundles.json
	| -- templates
	|		 | -- _layout.mustache
	|    | -- index.mustache
	|    | -- assets
	|    |    | -- js
	| -- contents
	|    | -- about.json
	|    | -- _about
	|    |    | -- history.markdown
	|    | -- services.json 
	| -- custom_helper.js
			
### Punch is a command-line tool

Punch currently doesn't have a visual interface.

You will have to use the terminal (or command prompt) to get things done with Punch. If you have already [[installed Punch|Installation]], open your terminal and enter `punch`. This will show a list of commands available in punch. 

These commands should be very easy to remember and comes with shortcuts to save your keystrokes (eg. `punch s` to start sever and `punch p` to publish changes).



