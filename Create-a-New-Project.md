A new site can be created by running the command, `punch setup`. If you specify a path, the new site will be created there.

```bash
	punch setup mysite
```
In the above example, site will be created in a directory named `mysite` relative to the current path. If you don't specify a path, new site will be created in the current path.

You can also specify a boilerplate to use when creating the site. When a boilerpalte is provided, Punch will simply copy its structure to your new site. There are several publicly available [[Boilerplates]] that you can download. Also, you can use one of your existing Punch projects as the boilerplate for the new one.

```bash
 punch setup mysite -t ~/resources/boilerplates/backfist 
```

This will create a new site using the boilerplate at `~/resources/boilerplates/backfist`.

