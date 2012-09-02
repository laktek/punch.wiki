
### Organization of a Project 

This is how the file structure of a typical Punch project would be look like:
	
	.
	| -- config
	|		 | -- general.json
	|		 | -- plugins.json
	|		 | -- bundles.json
	| -- contents
	|    | -- about.json
	|    | -- _about
	|    |    | -- history.markdown
	|    | -- services.json 
	| -- templates
	|		 | -- _layout.mustache
	|    | -- index.mustache
	|    | -- assets
	|    |    | -- logo.jpg
	| -- custom_helper.js

You have to place the layouts, partials and static assets used for your site in the `templates` directory. Contents that you wish to present, must be kept in the `contents` directory 

Configurations can be either defined in a single `config.json` file or broken into multiple files by sections and stored in a directory named `config`. 

### Punch is a command-line utility 

The easiest way to deal with Punch is by using the Terminal (or command prompt). There are plans to introduce a GUI for Punch in future.

If you have already [[installed Punch|Installation]], open your terminal and enter `punch`. You will see a list of commands, along with short descriptions of what they do. 

These couple of commands should be very easy to remember and by using the shortcodes you can reduce the number of keystrokes (eg. `punch s` to start sever and `punch p` to publish changes).
