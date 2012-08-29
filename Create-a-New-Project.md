You can create a new Punch project, by running the command `punch setup`.

```bash
	punch setup mysite
```
This will create  in a directory named `mysite` relative to the current path. If you don't specify a path, new site will be created in the current path.

### Boilerplate

You can also specify a boilerplate to use when creating the site. When a boilerpalte is provided, Punch will simply copy its structure to your new site. There are several publicly available [[Boilerplates]] that you can download. Also, you can use one of your existing Punch projects as the boilerplate for the new one.

```bash
 punch setup mysite -t ~/resources/boilerplates/backfist 
```

This will create a new site using the boilerplate at `~/resources/boilerplates/backfist`.

