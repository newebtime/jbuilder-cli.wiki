# project:init

```
$ jbuilder project:init -h

Usage:
  project:init [options] [--] [<path>]

Arguments:
  path                  The path of the directory

Options:
      --name[=NAME]     The project name
      --paths[=PATHS]   Setup the selected path (e.g. --path "src:sources/") (multiple values allowed)
      --infos[=INFOS]   Setup the selected info (e.g. --info "email:email@domain.tld") (multiple values allowed)
  -1, --git-demo        Do not add demo website in .gitignore
  -q, --quiet           Do not output any message
  -n, --no-interaction  Do not ask any interactive question

Help:
 Init a new development project in the directory
```