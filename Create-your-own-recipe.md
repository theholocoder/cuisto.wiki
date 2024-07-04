## Contents

1. [Initialize the recipe boilerplate code](#initialize-the-recipe-boilerplate-code)
2. [Recipe main functions](#recipe-main-functions)
    - [The default function](#the-default-function)
    - [The preInstall function](#the-preinstall-function)
    - [The postInstall function](#the-postinstall-function)
3. [Recipe metadata](#recipe-metadata)
4. [Test run your recipe](#test-run-your-recipe)


## Initialize the recipe boilerplate code

Go to the directory in which you wish to create the recipe. It can be a brand new project directory or a directory from an existing project. However we strongly suggest for it to be empty.

In this directory execute:

```bash
cuisto new-recipe
```

You will be prompted for a recipe name. The following files will be created:

```
.
├── .eslintrc
├── index.js
├── package.json
└── schema.json
```

Let's go over these files together:

- `.eslintrc`: this file contain a few linting rules for your `.js` files.
- `index.js`: this is the main file for your recipe. The recipe is a JS module. This file contains a default exported function that will be executed by `cuisto` (we'll go over this function below). It may also contain and export a `preInstall` and/or a `postInstall` function. You can add all the code you want to this file, as well as create more JS files.
- `package.json`: this configuration file defines the JS module as well as its dependencies. The module dependencies will be automatically installed by `cuisto` after cloning it and before running it.
- `schema.json`: this files define the recipe metadata such as which file contains the default function as well as "properties" that should be asked to the user via the CLI before executing the recipe. We'll go over this file below.

Finally, you can install node modules with your favorite package manager:

```bash
pnpm install
```

## Recipe main functions

### The default function

The recipe must export a default function that will be executed by `cuisto`:

```js
export default async function() {
    // do stuff...
}
```

`cuisto` will pass an object to this function containing the VFS ([Virtual Filesystem](https://github.com/lazybobcat/cuisto/wiki/Cuisto-API#virtualfs)), the [properties](#properties-ask-the-user-questions) filled by the user (or given through CLI options) as well as the recipe path (**/!\ not the current project path**):

```js
export default function({ vfs, properties, recipePath }) {
    vfs.write('myfile', properties.projectName);
}
```

If you used `cuisto new-recipe` to generate the recipe boilerplate code, you should already have this function as well as example code in your `index.js` file.

Cuisto comes with useful class and functions that will help you handling [input/output](https://github.com/lazybobcat/cuisto/wiki/Cuisto-API#input) as well as the most common file types ([yaml](https://github.com/lazybobcat/cuisto/wiki/Cuisto-API#yaml), [docker compose](https://github.com/lazybobcat/cuisto/wiki/Cuisto-API#dockercompose) configuration, [gitignore  files](https://github.com/lazybobcat/cuisto/wiki/Cuisto-API#gitignore), [dotenv files](https://github.com/lazybobcat/cuisto/wiki/Cuisto-API#dockercompose) and [command execution](https://github.com/lazybobcat/cuisto/wiki/Cuisto-API#command)). See [Cuisto API](https://github.com/lazybobcat/cuisto/wiki/Cuisto-API).

### The preInstall function

This facultative function will be called by `cuisto` (if defined) before the default function. You can use this hook to update the `schema` and the `properties` before the recipe is executed (so before the CLI prompts the user for input).

This function takes one argument which is an object containing the schema as a JSON object, the properties as a `Map<string, any>` and the Virtual Filesystem:

```js
export async function preInstall({ schema, properties, vfs }) {
    // pre install code here...
}
```

### The postInstall function

This facultative function will be called by `cuisto` (if defined) after the default function. You can use this hook to run commands after the recipe has been executed, like commiting the generated files with git.

This function takes no argument:

```js
export async function postInstall() {
    // post install code here...
}
```

## Recipe metadata

Some information about the recipe are store in the `schema.json` file.

### name

The recipe name.

### main js file

The `main` property must contain the relative path to the main JS file (containing the default function).

### properties: ask the user questions

In order to let the user have some choice about the recipe execution, you can add inqueries in the `properties` array.

In order to know what is available, check the [cuistoschema.schema.json](https://github.com/lazybobcat/cuisto/blob/main/cuistoschema.schema.json) schema.

Example:
```json
{
    //...
    "properties": {
        "projectName": {
            "type": "string",
            "description": "What is the name of the project?",
            "required": true
        },
        "reviewers": {
            "type": "choice",
            "multiple": true,
            "default": [""],
            "description": "Who are the merge request reviewers?",
            "choices": [
                {
                    "name": "John Doe",
                    "value": "@john.doe"
                },
                {
                    "name": "Jane Smith",
                    "value": "@jane.smith"
                }
            ]
        },
        "pet": {
            "type": "choice",
            "multiple": false,
            "default": "cat",
            "description": "What's your favorite kind of pet?",
            "choices": [
                {
                    "name": "Cats, of course",
                    "value": "cat"
                },
                {
                    "name": "Dogs are way superior",
                    "value": "dog"
                },
                {
                    "name": "Birds will inherit the eath",
                    "value": "bird"
                }
            ]
        }
    }
}
```

## Test run your recipe

Go to another directory and execute:

```bash
cuisto install /path/to/your/recipe
```
