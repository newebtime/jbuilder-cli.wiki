# Work In Progress

***

# Quick start

A small tutorial to show you how to create a `com_todo` component. I'll suppose you already install the CLI using composer.

## Create the project

### Init the project

First we will need to init a new project in an empty directory. Create a new one if it is not done yet.

```
$ mkdir todo
$ cd todo
```

We will need now to init the structure and informations of this project.

```
$ php jbuilder project:init
```

You will be able to add all the information for this project (author, website, ect) and change the default structure if needed. For information, the default structure is this following:

```
demo/               (Joomla website)
src/                (Package root)
	components/     (Components root)
	libraries/      (Libraries root)
```

For this tutorial we will go with de default structure.

### Install the requirement

```
$ php jbuilder project:install
```

The next step is to install the requirement:

* A Joomla demo/test website
* FOF3 library

Both are currently needed and mandatory to generate later the component entities. It will also allow you later to link your new components inside the test website automatically.

> Warning. Currently the test/demo website need to be inside your project directory. Also currently the website need to be created using the `project:install`, I'll add later a way to use existant website.

This step will take some time and need Internet to work. It will download the last version of Joomla and install it in the `demo/` project directory. Then, it will download the last version of FOF3 inside the `libraries` project directory and install it on the demo website.
