It is painless to use pre-compilable assets such as [CoffeeScript](http://coffeescript.org/) and [LESS](http://lesscss.org/) in Punch. Every time you make a change, Punch will automaticaly re-compile them.

Similar to static assets(JS and CSS), pre-compilable assets should also be placed within the `templates` directory. Then you can call them in the layouts, as you would call a static asset. 

For example, if you have a LESS file in `templates/assets/styles.less`, you can simply call it as `/assets/styles.css`, to get the CSS output.

Check this screencast of editing a LESS file with Punch, to get a better idea of the development workflow:

<iframe src="http://www.screenr.com/embed/5rJ8" width="650" height="396" frameborder="0"></iframe>

### Supporting other Pre-Compilers 

Though, Punch supports CoffeeScritp and LESS out of the box, it's really easy to add support to other pre-compilers. Refer the section on [[Adding Pre-Compilers]] for more details. 
