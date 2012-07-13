Punch gives you the flexibility to change most of its default behaviour to suit your requirement. The configuration options should be passed as a `JSON` document. Punch will assume this configuration file is `config.json`, but you can also specify which configuration file Punch should use, when exectuing a command.

Here is `JSON` representation with all configuration options available in Punch. Values provided here are the default values.

*Note:* Though each option is annotated with comments; comments are not allowed in a `JSON` document. Remove them if you're copying and pasting this into your configuration file. 

```json
{
  "template_dir": "templates",      // directory to look for templates
  "content_dir": "contents",        // directory to look for contents
  "output_dir": "public",           // directory to save the generated output
  "output_extension": "html",       // default extension to use for output files
  "shared_content": "shared",       // name of the file/directory to look for shared content. This should be inside `contents`

  // Configuration for Punch's development server
  "server": {
    "port": 9009, // port to run Punch's server
    "generate_interval": 10000,     // time interval in which the site should be re-generated
    "serving_only": false // if this is set to true, site will not be re-generated
  },

  // Configure different publishing strategies (S3 and SFTP are available by default)
  "publish"       : {

    "s3" : {
        "key"       : "key"
      , "secret"    : "secret"
      , "bucket"    : "mysite"
    },

    "sftp" : {
        "host"       : "localhost"
      , "username"   : "user"
      , "port"       : "22"
      , "private_key": "~/.ssh/id_rsa"
      , "upload_path": "/home/user/public_html/mysite"
    }
  },

  // register new renderers, parsers or publishers (paths should be valid node.js require paths)
  // This will be moved to a separate plugin configuration in future.
  "renderers": {
    "mustache": "./renderers/mustache" 
  },

  "parsers": {
    "markdown": "./parsers/markdown" 
  },

  "publishers": {
    "s3": "./publishers/s3"
  }

};
```