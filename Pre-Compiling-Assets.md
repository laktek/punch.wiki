
Writing [CoffeeScript](http://coffeescript.org/) and [LESS](http://lesscss.org/) is painless with Punch. Punch will automaticaly compile them to JS and CSS every time you make a change. This will allow you to enjoy a productive, hassle-free development workflow. 

Similar to static JS and CSS assets CoffeeScript and LESS files should also be placed within the `templates` directory. When calling them in the layouts, use the path of intended output. 

For example, if you have a LESS file in `templates/assets/styles.less`; Calling `<link rel="stylesheet" type="text/css" media="screen" href="/assets/styles.css">` will give the generated CSS file.

### Supporting other Pre-Compilers 

Though, Punch supports CoffeeScritp and LESS out of the box, it's really easy to add support to other pre-compilers. Refer the section on [[Adding Pre-Compilers]] for more details. 
