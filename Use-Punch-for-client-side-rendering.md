It's possible to use the Punch's renderer in the browser as well. All you need to do is include the latest [`mustache.js`](https://github.com/janl/mustache.js/) and the [Punch's renderer](https://github.com/laktek/Punch/tree/master/lib/renderers) in your client-side script.

    ```html
    <script type="text/javascript" src="assets/mustache.js"></script>
    <script type="text/javascript" src="node_modules/punch/lib/renderers/mustache.js"></script>
    ```

Here's how you can use it in the browser:

    ```javascript
    var renderer = new MustacheRenderer();

    renderer.afterRender = function(output){
      document.getElementById("client_block").innerHTML = output;
    };

    renderer.setTemplate('<p>{{content}}</p>');
    renderer.setContent({"content": "test"});
    renderer.setPartials({});
    ```
 
Since Punch's renderer is asynchronous, you can call `setTemplate`, `setContent` and `setPartials` once you have the data (eg. after loading via AJAX). Rendering will happen when the renderer receives all 3 method calls.

**Configuration options**

    ```json
    {
      "template_dir": "templates",      // directory to look for templates
      "content_dir": "contents",        // directory to look for contents
      "output_dir": "public",           // directory to save the generated output
      "output_extension": "html",       // default extension to use for output files
      "shared_content": "shared",       // name of the file/directory of shared content inside `contents`

      // register new renderers or parsers (paths should be valid node.js require paths)

      "renderers": {
        "mustache": "./renderers/mustache" 
      },
      "parsers": {
        "markdown": "./parsers/markdown" 
      }
    };
    ```
