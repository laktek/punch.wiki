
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

You have to place the layouts, partials and static assets used for your site in the `templates` directory. Please read the section [[Site Structure]] and [[Create Templates]] to learn how to organize these files within the `templates` directory.

`Contents` directory is where you put the content files. [[Add Contents]] section will explain how you should define and organize site's contents. 

Configurations can be either defined in a single `config.json` file or broken into multiple files by sections and stored in a directory named `config`. 

### Punch is a command-line tool

If you are coming from a traditional CMS background, you might expect to have a GUI to interact with Punch. While there's a possibility of introducing GUI in future, but for now Punch is only accessible from the terminal (or command-prompt). 

If you have already [[installed Punch|Installation]], open your terminal and enter `punch`. You will see a list of commands along with a short description of wheat they do. 

These couple of commands should be very easy to remember and by using the shortcodes you can reduce the number of keystrokes (eg. `punch s` to start sever and `punch p` to publish changes).
