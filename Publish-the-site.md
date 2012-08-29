Once you have created a site, you will need to publish it to a host. Punch comes with some handy publishing options to make this process easy. 

Here's how you can publish your site to various hosts using different strategies.

### S3

Punch supports publishing to [[Amazon S3|aws.amazon.com]] by default. You should create a new S3 bucket to publish your site and a authentication key to access that bucket.

Then, add those details in your site's `config.json`.

```json
"publish"       : {

	"s3" 	      : {
          "key"       : "auth-key"
	, "secret"    : "secret"
	, "bucket"    : "bucket-name"
	},

}
```

Once you have added the configurations, you can run the following command to publish your site to S3.

```bash
	punch p s3 
```

**Note:** If you have only one publishing strategy you can simply run `punch p`.

### SFTP

You can also publish to any remote host that has `SFTP` support. Make sure you create an empty directory in the remote host to hold the site and then add the following configuration details:

```json
"publish"       : {

	"sftp" 		: {
	  "host" 	: "localhost"
	, "username"	: "user"
	, "port"        : "22"
	, "private_key" : "~/.ssh/id_rsa"
	, "upload_path" : "/home/user/public_html/mysite"
	}

}
```

To publish the site, run:

```bash
	punch p sftp 
```

### Git

Downside of both S3 and SFTP publishing strategies is those will copy all files instead of the changed files. However, if you can use Git for publishing you can commit and push only the files that were changed. Using Git is possible in supported environments such as [[GitHub|http://github.com]]. If you want to publish with Git to your setup, you will need to setup a `post-receive-hook`.

TODO: Add an example for a `post-receive-hook`
