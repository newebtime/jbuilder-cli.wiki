# Quick start

A small tutorial to show you how to create a `com_todo` component. I'll suppose you already installed the CLI using composer.

## Summary

[Init the project](https://github.com/newebtime/jbuilder-cli/wiki#init-the-project)
```
$ jbuilder project:init
    What is the package name?
    > todo
    Use the default structure?
    > yes
    Use the default informations (author, copyright, etc)? 
    > yes
    Add the demo in .gitignore?
    > yes
    Add the fof30 in .gitignore?
    > yes
```
[Install the requirements](https://github.com/newebtime/jbuilder-cli/wiki#install-the-requirements)
```
$ jbuilder project:install
    > Setup MySQL informations
```
[Create a new component](https://github.com/newebtime/jbuilder-cli/wiki#create-a-new-component)
```
$ jbuilder component:add com_todo
    Use the default structure?
    > yes
    Use the default informations (author, copyright, etc)?
    > yes
    Install the component on the demo?
    > yes
```
[Add a new entity](https://github.com/newebtime/jbuilder-cli/wiki#add-a-new-entity)
```
$ jbuilder component:entity com_todo --name=todos
    What table generator do you want to use for this entity?
    > 0
```
Enjoy ;-)

## Create the project

### Init the project

First we will need to init a new project in an empty directory. Create a new one if it is not done yet.

```
$ mkdir todo
$ cd todo
```

We will need now to init the structure and informations of this project.

```
$ jbuilder project:init
```

You will be able to add all the information for this project (author, website, ect) and change the default structure if needed. For information, the default structure is this following:

```
demo/               (Joomla website)
src/                (Package root)
    +-- components/     (Components root)
    +-- libraries/      (Libraries root)
```

For this tutorial we will go with de default structure, and `todo` for the package name.

### Install the requirements

```
$ jbuilder project:install
```

The next step is to install the requirement:

* A Joomla demo/test website
* FOF3 library

Both are currently needed and mandatory to generate later the component entities. It will also allow you later to link your new components inside the test website automatically.

> Warning. Currently the test/demo website need to be inside your project directory.

This step will take some time and need Internet to work. It will download the last version of Joomla and install it in the `demo/` project directory. Then, it will download the last version of FOF3 inside the `libraries` project directory and install it on the demo website.

You should now have something like that

```
demo/
    +-- (website files)
src/
    +-- components/
    +-- libraries/
    |     +-- fof/
    |           +-- (library files)
    +-- pgk_todo.xml
```

### Create a new component

We need now to add the component itself.

```
$ jbuilder component:add com_toto
```

Once again it will ask you for the default structure and informations, but for the component this time. We will use the default. For information, the default structure is the following:

```
com_name/
    +-- backend/      (Admin component)
    +-- frontend/     (Site component)
    +-- language/     (Language directory)
    +-- media/        (Media directory)
```

This command will generate the default directories and files, and install the component in the demo website. Your structure should be now:
```
[...]
src/
    +-- components/
    |     +-- com_todo/
    |           +-- backend/
    |                 +-- access.xml
    |                 +-- config.xml
    |                 +-- todo.php
    |                 +-- todo.xml
    |           +-- frontend/
    |                 +-- todo.php
    |           +-- language/
    |                 +-- backend/en-GB/
    |                       +-- en-GB.com_todo.ini
    |                 +-- frontend/en-GB/
    |                       +-- en-GB.com_todo.ini
    |           +-- media/
    |           +-- todo.xml
[...]
```

And if you check on the administration of the demo website, you will notice that the component is already installed.

### Add a new entity

Ok we have our component, now we need to add an entity to it. The `com_todo` is supposed to show a list of todos, so let call the entity `todos`

```
$ jbuilder component:entity com_todo --name=todos
    What table generator do you want to use for this entity?
    > 0
```

The CLI will ask you is you want to load a default database table for this entity, create one using the builder or skip it (warning: the Model and Layouts cannot be generated without a table). We will use the `default` choice.

If you check now the component sources `src/components/com_todo` you can see that `MVC` and the layouts were automatically generated.

You can now go on the administrator of the demo website and start adding some todos.

Of course if you want custom fields you can select `builder` instead of `default`. In this case the CLI will ask you which kind of fields you want to add. You can build your database table like that directly from the CLI (P.S: the `id` field is automaticaly generated).