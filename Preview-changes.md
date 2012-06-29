It is necessary to preview changes in the browser as you devleop the site. To help you with this, Punch comes with a development server. 

You can start the Punch server by running `punch s` in the top-most directory of your site directory. This will start the Punch server in port `9009`. In your browser go to `http://localhost:9009` and you will see the index page of your site. Now do any change to a template or content and hit refresh on browser, the change should be reflected immediately. 

### Command Options 

* You can start the Punch server in a different port other than 9009, by issuing the command `punch s 3000`. In this case, server will start on port 3000.

* Also, it is possible to provide a configuration file when starting the server, like this:

`punch s new_config.json`

In this case, Punch server will use the configuration file, `new_config.json` instead of `config.json`. This comes in handy if you want to check your site using different templates or content directories (as in the case of a redesign).



