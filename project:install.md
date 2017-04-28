# project:install

```
$ jbuilder project:install -h

Usage:
  project:install [options]

Options:
      --skip-joomla                      Skip to install joomla
      --skip-fof                         Skip to install fof
      --skip-package                     Skip to install package
      --mysql-login[=MYSQL-LOGIN]        site:install mysql-login
      --mysql-host[=MYSQL-HOST]          site:install mysql-host
      --mysql-database[=MYSQL-DATABASE]  site:install mysql-database
      --joomla[=JOOMLA]                  The version of joomla (The version should not be less than to 3.4.2)
  -q, --quiet                            Do not output any message
  -n, --no-interaction                   Do not ask any interactive question

Help:
 Download and install the dependency for the project (Joomla, FOF, package)
```

## Limitations

* Joomla installation need `git` to be installed
* Joomla installation will not work on Windows