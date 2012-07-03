To generate a site, you should store site's templates and contents in two separate directories. You can use the `punch setup` to create this default directory structure.

```bash
punch setup [path]
```
If no `path` is given, command will be setup the structure inside current directory. Otherwise, it will create a new directory for the path. For example, `punch setup ~/sites/my_punch_site` will create a directory named `my_punch_site` in `~/sites`. 

Apart from the templates and contents directories, `punch setup` will also create a `config.json` file with the default configurations. Edit this file to [[change the default configurations | Configuration options]].

### Boilerplates

You can also download a boilerplate such as Collin Olan's [Backfist](https://github.com/collino/backfist) and start building your site on it.