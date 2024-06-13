> *Take it with a grain of salt!*
>
> Please note that `cuisto` is still under active development, the API may not be stable and even if I try to keep the changes as little breaking as possible, some breaking changes may still happen.

Cuisto comes with useful classes and function that can help you write your recipes.


## Contents

- [Execute shell commands and scripts with Execa](#execute-shell-commands-and-scripts-with-execa)
- [DockerCompose](#dockercompose)
  * [Create a Docker compose configuration file](#create-a-docker-compose-configuration-file)
  * [Read existing file configuration](#read-existing-file-configuration)
  * [Add a service](#add-a-service)
- [DotEnv](#dotenv)
  * [Create a DotEnv file](#create-a-dotenv-file)
  * [Read environment variables from a DotEnv file](#read-environment-variables-from-a-dotenv-file)
  * [Add environment variables to a DotEnv file](#add-environment-variables-to-a-dotenv-file)
- [FileGenerator](#filegenerator)
  * [Create a FileGenerator](#create-a-filegenerator)
  * [Generate files from a source directory](#generate-files-from-a-source-directory)
  * [Variable directory and file names](#variable-directory-and-file-names)
  * [Dynamic template files with EJS](#dynamic-template-files-with-ejs)
    + [Print a variable](#print-a-variable)
    + [If statements](#if-statements)
    + [Loops](#loops)
- [Gitignore](#gitignore)
  * [Create a Gitignore file](#create-a-gitignore-file)
  * [Read patterns from a Gitignore file](#read-patterns-from-a-gitignore-file)
  * [Add patterns to a Gitignore file](#add-patterns-to-a-gitignore-file)
- [VirtualFS](#virtualfs)
  * [Read a file](#read-a-file)
  * [Write to a file](#write-to-a-file)
  * [Delete a file or a directory](#delete-a-file-or-a-directory)
  * [Rename/move a file or a directory](#rename-move-a-file-or-a-directory)
  * [Check if a file or a directory exists](#check-if-a-file-or-a-directory-exists)
  * [Check if a file is a file](#check-if-a-file-is-a-file)
  * [Get the contents of a directory](#get-the-contents-of-a-directory)
- [Yaml](#yaml)
  * [Parse yaml content](#parse-yaml-content)
  * [Create yaml content](#create-yaml-content)
- [input() helper](#input---helper)
  * [string](#string)
  * [number](#number)
  * [boolean](#boolean)
  * [choice](#choice)
- [output() helper](#output---helper)
  * [static](#static)
  * [animated](#animated)
  * [errorAndExit](#errorandexit)


## Execute shell commands and scripts with Execa

By default, recipes have a dependency on [execa](https://www.npmjs.com/package/execa), an npm package that runs commands.

We suggest you refer to execa documentation in order to learn about everything it provides. We're only gonna go over the basics in this wiki.

You can use `$` followed by a string containing your command in order to execute it. Command runs are asynchronous, if you want the output or return code you'll have to `await`.

Example:

```js
import { $ } from 'execa';

export default async function() {
    const {stdout} = await $`echo "Hello, world!"`;
    // "stdout" will contain "Hello, world!"

    const {stdout} = await execa`npm run build`;
    // Print command's output
    console.log(stdout);
}
```



## DockerCompose

The `DockerCompose` class is provided by the `@lazybobcat/cuisto-api` npm package. It represents a Docker compose configuration file and exposes method to ease its creation as well as to include it in a parent docker-compose file.

### Create a Docker compose configuration file

The `DockerCompose` constructor takes at least two parameters:

| Argument               | Type                             | Description                                                  |
| ---------------------- | -------------------------------- | ------------------------------------------------------------ |
| `vfs`                  | `VirtualFS`                      | the virtual file system to create the file in.               |
| `filePath`             | `string`                         | the file path and name.                                      |
| `includeInComposeFile` | `string, null` (default: `null`) | Either the filepath to the docker-compose file that should include the one we are creating or `null` if the file must not be included anywhere. |

Example:

```js
import { DockerCompose } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const compose = new DockerCompose(vfs, 'path/to/docker-compose.yaml');
    compose.addServices({
        // ...
    });
}
```

### Read existing file configuration

If the file already exists, you can read its contents and get a `DockerComposeConfiguration` object using the `readConfiguration()` method. This method does not take any argument.

Te `DockerComposeConfiguration` object is defined as:

```typescript
type DockerComposeConfiguration = {
    version?: string; // The "version" header of the docker-compose file (deprecated)
    include?: string[]; // The "include" section of the docker-compose file
    services?: ComposeServices; // The "services" section of the docker-compose file (see below)
    volumes?: ComposeVolumes; // The volumes section of the docker-compose file (see below)
    networks?: { // The networks section of the docker-compose file
        [name: string]: {
            driver: string;
        };
    };
}
```

Example:

```js
import { DockerCompose } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const compose = new DockerCompose(vfs, 'docker-compose.yaml');
    const config = compose.readConfiguration();
    config.services['webserver'].ports.push('8043:443');
}
```

### Add a service

The method `addServices()` will add the provided services configurations to the docker-compose file. This method does not override any content unless a service with the exact same name already exists. It takes the services definition as a parameter, which is of type `ComposeServices`:

```typescript
type ComposeServices = {
    [name: string]: {
        image: string;
        ports?: string[];
        volumes?: string[];
        environment?: {
            [name: string]: string;
        };
        profiles?: string[];
        networks?: string[];
        depends_on?: string[];
        extends?: {
            service: string;
            file: string;
        };
    };
}
```

Example:

```js
import { DockerCompose } from '@lazybobcat/cuisto-api';

export default async function({ vfs, properties }) {
    const database_image = 'mariadb:11.3.2'; // This could change depending on the architecture/user inputs.
    const compose = new DockerCompose(vfs, 'docker-compose.yaml');
    config.addService({
        'php': {
            'build': `./docker/php`,
            'profiles': [
                'dev',
                'prod',
            ],
            'environment': {
                'DATABASE_HOST': 'database:${DATABASE_LISTEN_PORT}',
                'DATABASE_DB': '${DATABASE_DB}',
                'DATABASE_USER': '${DATABASE_USER}',
                'DATABASE_PASSWORD': '${DATABASE_PASSWORD}',
            },
            'volumes': [
                `./src:/app`,
            ],
            'working_dir': '/app',
        },
        'database': {
            'image': database_image,
            'profiles': [
                'dev',
                'prod',
            ],
            'environment': {
                'MARIADB_ROOT_PASSWORD': '${DATABASE_ROOT_PASSWORD}',
                'MARIADB_DATABASE': '${DATABASE_DB}',
                'MARIADB_USER': '${DATABASE_USER}',
                'MARIADB_PASSWORD': '${DATABASE_PASSWORD}',
            },
            'volumes': [
                './var/mysql:/var/lib/mysql'
            ],
            'ports': [
                '${properties.hostDBPort}:3306', // we can use the user input to define our sevice
            ]
        },
    });
}
```

## DotEnv

The `DotEnv` class is provided by the `@lazybobcat/cuisto-api` npm package. It represents a `.env` file (and derivate such as `.env.local`, `.env.dist`, etc.) and exposes methods to read and add environment variables to these files.

### Create a DotEnv file

The `DotEnv` constructor takes two parameters:

| Argument   | Type                      | Description                                    |
| ---------- | ------------------------- | ---------------------------------------------- |
| `vfs`      | `VirtualFS`               | the virtual file system to create the file in. |
| `filePath` | `string`, default: `.env` | the file path and name.                        |

Example:

```js
import { DotEnv } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const dotenv = new DotEnv(vfs, '.env.dist');
}
```

### Read environment variables from a DotEnv file

The method `readEnvironmentVariables()` allows you to get the environment variables defined in a `.env` file. It returns a dictionary (`Record<string, string>`) of the file contents, ignoring any commented lines.

```js
import { DotEnv } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const dotenv = new DotEnv(vfs);
    const variables = dotenv.readEnvironmentVariables();
    console.log(variables);
    console.log(variables['DATABASE_DSN']);
}
```

### Add environment variables to a DotEnv file

The method `addEnvironmentVariables(variables)` takes a `Record<string, string>` as parameter and will add each property and value to the `.env` file.

```js
import { DotEnv } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const dotenv = new DotEnv(vfs);
    dotenv.addEnvironmentVariables({
        DATABASE_DSN: 'mysql://database:3346/awesometable',
        DATABASE_USER: 'awesomeapp',
    });
}
```



## FileGenerator

The `FileGenerator` class is provided by the `@lazybobcat/cuisto-api` npm package. `FileGenerator` is the best way to generate a hierarchy of files and directories quickly. You can provide it with a source directory and a destination and the files from the source directory will be copied to the destination. The files and file names will be parsed in order to replace variables and execute some templating code using [EJS](https://ejs.co/).

### Create a FileGenerator

The `FileGenerator` constructor takes only one parameter, which is the Virtual Filesystem

| Argument | Type        | Description                                    |
| -------- | ----------- | ---------------------------------------------- |
| `vfs`    | `VirtualFS` | the virtual file system to create the file in. |

Example:

```js
import { FileGenerator } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const fg = new FileGenerator(vfs);
}
```

### Generate files from a source directory

You can generate files where your recipe is executed from source files contained in your recipe by using the `generateFiles(sourceDirectory, targetDirectory, variables)` method. It preserves the directory and file tree of the source directory.

All the changes to the Virtual Filesystem will be applied **at the end** of the recipe default function execution, provided the user accepts them.

| Argument          | Type                      | Description                                                  |
| ----------------- | ------------------------- | ------------------------------------------------------------ |
| `sourceDirectory` | `string`                  | the directory containing your template files that you wish to copy over. |
| `targetDirectory` | `string`                  | the directory in which the template files should be copied, inside you Virtual Filesystem (vfs). |
| `variables`       | `Record<string, unknown>` | the variables to replace in your template files (if any).    |

Example:

```js
import { FileGenerator } from '@lazybobcat/cuisto-api';

export default async function({ vfs, recipePath, properties }) {
    const applicationName = properties.applicationName || 'my-app';
    const fg = new FileGenerator(vfs);
    // generate the files from the templates/ directory at the root of project
    fg.generateFiles(`${recipePath}/templates`, vfs.root, {
        applicationName,
        someVariable: 'some value',
    });
}
```

### Variable directory and file names

You can dynamically change directory and file names when they are copied to the destination directory using `__<variable name>__` in the file or directory name.

Example:

```
// If the tree inside the source directory looks like this:
src/
├─ __applicationName__/
│  ├─ __applicationName__.config.ts
├─ package.json

// And if the provided variables are: {applicationName: 'helloworld'}

// The generated file tree will look like:
src/
├─ helloworld/
│  ├─ helloworld.config.ts
├─ package.json
```

### Dynamic template files with EJS

We strongly suggest you to check the [EJS documentation](https://ejs.co/) in order to be aware of everything you can do with it. But we'll go over the basics.

#### Print a variable

```ejs
This application is called: <%= applicationName %>
```

You can use the `<%= ... %>` syntax to print a variable provided to the `generateFiles()` method. For exemple, let say we have a README.md file in which we want to replace some information when the it is generated:

```markdown
# <%= projectName %>

## Requirements

<%= projectName %> requires the following:

* docker
* npm <%= npmVersion %>

## Installation

...
```

#### If statements

```js
bootstrapApplication(App, {
    providers: [
        provideHttpClient(),
        <% if (enableXYZfeature) { %>
        // this code will only be generated if "enableXYZfeature" is true
        provideXYZ();
        <% } %>
    ]
});
```

#### Loops

```ejs
<!-- merge request template -->
<!-- list of changes -->
- first change
-

/reviewers <% reviewers.forEach(function(reviewer) { %><%= reviewer %><% }); %>

```



## Gitignore

The `Gitignore` class is provided by the `@lazybobcat/cuisto-api` npm package. It represents a `.gitignore` file and exposes methods to read and add patterns to these files.

### Create a Gitignore file

The `Gitignore` constructor takes two parameters:

| Argument   | Type                            | Description                                    |
| ---------- | ------------------------------- | ---------------------------------------------- |
| `vfs`      | `VirtualFS`                     | the virtual file system to create the file in. |
| `filePath` | `string`, default: `.gitignore` | the file path and name.                        |

Example:

```js
import { Gitignore } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const gitignore = new Gitignore(vfs, 'src/.gitignore');
}
```

### Read patterns from a Gitignore file

The method `readPatterns()` allows you to get the patterns defined in a `.gitignore` file. It returns a string array (`string[]`) of the file contents, ignoring any commented lines.

```js
import { Gitignore } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const gitignore = new Gitignore(vfs, 'src/.gitignore');
    const patterns = gitignore.readPatterns();
    console.log(patterns);
    console.log(patterns.includes('src'));
}
```

### Add patterns to a Gitignore file

The method `addPatterns(patterns)` takes a `string[]` as parameter and will add each pattern  to the `.gitignore` file.

```js
import { Gitignore } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const gitignore = new Gitignore(vfs, 'src/.gitignore');
    gitignore.addPatterns([
        'node_modules/',
        'dist/',
        '!dist/.gitkeep'
    ]);
}
```



## VirtualFS

The `VirtualFS` class is provided by the `@lazybobcat/cuisto-api` npm package. It represents a virtual file system that can be used to simulate file operations. It uses a mix of the real file system and the virtual files written to it. It also keeps track of every changes made to the file system, without them being really applied.

The Virtual Filesystem of your project (or the directory in which you execute the recipe) is provided to the recipe default function.

VirtualFS is at the core of many other helper classes, as those will create or modify files on this file system. Changes will automatically be applied at the end of the execution of the default recipe function, provided the user allows them after reviewing them.

```js
import { VirtualFS } from '@lazybobcat/cuisto-api';

/**
 * @param vfs VirtualFS
 */
export default async function({ vfs }) {
    // ...
}
```

### Read a file

The method `read()` allows you to read a file from the file system. It can be a real existing file, a real file that has virtually been modified or even a entirely virtual file.

| Argument   | Type                         | Description                                                  |
| ---------- | ---------------------------- | ------------------------------------------------------------ |
| `filePath` | `string`                     | the path to the file you want to get the contents from.      |
| `encoding` | `BufferEncoding | undefined` | the encoding with which to read to file, ie: 'utf-8'. If none is provided, the `read()` method will return a `Buffer` instead of a `string`. |

The `read()` method can return:

- a `string` containing the file contents if an `encoding` is provided
- a `Buffer` representing the file contents if `encoding` is not provided
- `null` if the file has not been found or cannot be read

```js
export default async function({ vfs }) {
    const license = vfs.read('LICENSE', 'utf-8');
    if (license.includes('MIT')) {
        console.log('This is an MIT license!');
    }
    
    const json = JSON.parse(vfs.read('package.json', 'utf-8'));
    console.log(`Version: ${json.version}`);
}
```

### Write to a file

The method `write(filePath, content, mode)` will put the provided content to the file. Any existing content will be erased.

| Argument   | Type                            | Description                                                  |
| ---------- | ------------------------------- | ------------------------------------------------------------ |
| `filePath` | `string`                        | the path to the file you want to write the contents to.      |
| `content`  | `Buffer | string`               | the content to write to the file.                            |
| `mode`     | `Mode` (number), from `node:fs` | the mode can only affect newly created file, it contains the permissions to set to the written file, ie: `0o666` or `0o600` |

```js
export default async function({ vfs }) {
    const contents = JSON.stringify({
        project: 'my-application',
        contactInformation: {
            email: 'email@example.com'
        }
    }, null, 4);

    // Put the contents to the "src/my-app/config.json" file:
    vfs.write('src/my-app/config.json', contents);
}
```

### Delete a file or a directory

The method `delete(filePath)` will delete the provided file or directory.

| Argument   | Type     | Description                                           |
| ---------- | -------- | ----------------------------------------------------- |
| `filePath` | `string` | the path to the file or directory you want to delete. |

```js
export default async function({ vfs }) {
    vfs.delete('src/test.md');

    // Delete the "app2" application directory
    vfs.delete('src/app2');
}
```

### Rename/move a file or a directory

The method `rename(fromPath, toPath)` will delete the provided file or directory.

| Argument   | Type     | Description                                           |
| ---------- | -------- | ----------------------------------------------------- |
| `fromPath` | `string` | the path to the file or directory you want to rename. |
| `toPath`   | `string` | the new path to the file or directory.                |

```js
export default async function({ vfs }) {
    vfs.rename('src/app2', 'src/my-awesome-application');
    vfs.rename('RAEDME.md', 'README.md');
}
```

### Check if a file or a directory exists

The method `exists(filePath)` will check if a file or directory exists and has not been deleted (either in the virtual file system or the real one). Returns a `boolean`.

| Argument   | Type     | Description                                                  |
| ---------- | -------- | ------------------------------------------------------------ |
| `filePath` | `string` | the path to the file or directory you want to check the existence. |

```js
export default async function({ vfs }) {
    vfs.exists('src'); // returns true
    vfs.delete('src');
    vfs.exists('src'); // returns false
}
```

### Check if a file is a file

The method `isFile(filePath)` will check whether a file (returns `true`) is a file or a directory. Returns a `boolean`. If the provided path points to a directory or to nothing, `false` is returned.

| Argument   | Type     | Description                                          |
| ---------- | -------- | ---------------------------------------------------- |
| `filePath` | `string` | the path to the file or directory you want to check. |

```js
export default async function({ vfs }) {
    vfs.isFile('src'); // returns false
    vfs.isFile('src/README.md'); // returns true
}
```

### Get the contents of a directory

The method `children(path)` will list the child files and directories names of the directory pointed by `path`. It returns a `string[]`. If the path does not point to a directory or does not exists, an empty array will be returned.

| Argument | Type     | Description                                                  |
| -------- | -------- | ------------------------------------------------------------ |
| `path`   | `string` | the path to the directory from which you want to list the children nodes. |

```js
export default async function({ vfs }) {
    const children = vfs.children('src'); // returns true
    if (children.includes('apps') && !isFile('src/apps')) {
        console.log('The src/apps directory exists!');
    }
}
```



## Yaml

The `Yaml` class is provided by the `@lazybobcat/cuisto-api` npm package. It has been designed to work similarly to the javascript `JSON` class.

### Parse yaml content

The static method `parse(data)` will convert a stringified yaml content to an object.

| Argument | Type     | Description                                        |
| -------- | -------- | -------------------------------------------------- |
| `data`   | `string` | the yaml string to convert to a javascript object. |

```js
import { Yaml } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const contents = vfs.read('config/routes/routing.yaml', 'utf-8');
    const routes = Yaml.parse(contents);
    console.log(routes);
    console.log(routes.homepage);
}
```

### Create yaml content

The static method `stringify(data, space)` will convert an object to a stringified yaml content.

| Argument | Type                   | Description                                        |
| -------- | ---------------------- | -------------------------------------------------- |
| `data`   | `object`               | the javascript object to convert to a yaml string. |
| `space`  | `number`, default: `2` | the number of spaces for the yaml indentation.     |

```js
import { Yaml } from '@lazybobcat/cuisto-api';

export default async function({ vfs }) {
    const routes = {
        homepage: {
            path: '/',
            controller: 'App\Controller\HomepageController::index'
        }
    };
    vfs.write('config/routes/routing.yaml', Yaml.stringify(routes, 4));
}
```

## input() helper

The `input()` helper is provided by the `@lazybobcat/cuisto-api` npm package. It provides a way to interact with the user through the terminal and getting values from his inputs.

It is especially useful in the `preInstall()` and `postInstall` recipe hooks and should not be used in the default function since other asynchronous outputs could be printed at the same time.

It returns a singleton object without useful methods:

### string

The `string(message, defaultValue, required)` prompts the user for a textual input.

| Argument       | Type                        | Description                                                  |
| -------------- | --------------------------- | ------------------------------------------------------------ |
| `message`      | `string`                    | the prompt to display to the user.                           |
| `defaultValue` | `string | undefined`        | the default value in case the prompt is not answered by the user. |
| `required`     | `boolean`, default: `false` | if true then the user must provide an answer, the prompt cannot be left empty. |

```js
import { input } from '@lazybobcat/cuisto-api';

export async function postInstall({ pauseSpinner }) {
    // the "pauseSpinner" stops cuisto's current spinner if any
    pauseSpinner();
    const feedback = await input().string(
        'The recipe has been installed successfully. Do you want to give any feedback?',
        'no feedback provided',
        false
    );
    
    // do something with "feedback"...
}
```

### number

The `number(message, defaultValue, required)` prompts the user for a numeral input.

| Argument       | Type                        | Description                                                  |
| -------------- | --------------------------- | ------------------------------------------------------------ |
| `message`      | `string`                    | the prompt to display to the user.                           |
| `defaultValue` | `number | undefined`        | the default value in case the prompt is not answered by the user. |
| `required`     | `boolean`, default: `false` | if true then the user must provide an answer, the prompt cannot be left empty. |

```js
import { input } from '@lazybobcat/cuisto-api';

export async function postInstall({ pauseSpinner }) {
    // the "pauseSpinner" stops cuisto's current spinner if any
    pauseSpinner();
    const mark = await input().number(
        'How would you rank it on a scale of 1 to 5?',
        undefined,
        true
    );
}
```

### boolean

The `boolean(message, defaultValue, required)` prompts the user for a boolean input.

| Argument       | Type                        | Description                                                  |
| -------------- | --------------------------- | ------------------------------------------------------------ |
| `message`      | `string`                    | the prompt to display to the user.                           |
| `defaultValue` | `number | undefined`        | the default value in case the prompt is not answered by the user. |
| `required`     | `boolean`, default: `false` | if true then the user must provide an answer, the prompt cannot be left empty. |

```js
import { input } from '@lazybobcat/cuisto-api';

export async function postInstall({ pauseSpinner }) {
    // the "pauseSpinner" stops cuisto's current spinner if any
    pauseSpinner();
    const hadFun = await input().boolean(
        'Did you have fun?',
        undefined,
        true
    );
}
```

### choice

The `choice(message, choices, multiple, required)` prompts the user for a boolean input. This method can return a `string` is `multiple` is set to `false`, otherwise it does return an array of strings `string[]`.

| Argument   | Type                               | Description                                                  |
| ---------- | ---------------------------------- | ------------------------------------------------------------ |
| `message`  | `string`                           | the prompt to display to the user.                           |
| `choices`  | `{name?: string, value: string}[]` | the choices displayed to the user. `name` contains the string that will be displayed (if provided, otherwise `value` is used) and `value` contains the actual value that will be returned by `choice()` |
| `multiple` | `boolean`, default: `false`        | the default value in case the prompt is not answered by the user. |
| `required` | `boolean`, default: `false`        | if true then the user must provide an answer, the prompt cannot be left empty. |

```js
import { input } from '@lazybobcat/cuisto-api';

export async function postInstall({ pauseSpinner }) {
    // the "pauseSpinner" stops cuisto's current spinner if any
    pauseSpinner();
    const hobbies = await input().choices(
        'What are your hobbies?',
        [
            { name: 'I like to code', value: 'coding' },
            { name: 'Make and eat pizza', value: 'cooking' },
            { name: 'Sports', value: 'sports' },
            { name: 'Watch the TV', value: 'resting' },
        ],
        true
    );
}
```



## output() helper

The `output()` helper is provided by the `@lazybobcat/cuisto-api` npm package. It provides a way to interact with the user by displaying information.

It returns a singleton object without useful methods:

### static

The `static(message)` will simply send a formatted message to the output (usually, the console).

| Argument  | Type     | Description                      |
| --------- | -------- | -------------------------------- |
| `message` | `string` | the text to display to the user. |

```js
import { output } from '@lazybobcat/cuisto-api';

export default async function() {
    output().static('Hello dear user, thank you for using my recipe!');
}
```

### animated

The `animated(message, task, level)` will display a spinner with the given message. The spinner will change to a checkmark icon if the promise is successful and an error icon if an error happens.

| Argument  | Type                                                | Description                                                  |
| --------- | --------------------------------------------------- | ------------------------------------------------------------ |
| `message` | `string`                                            | the text to display next to the spinner icon.                |
| `task`    | `Promise<T>` or a function returning a `Promise<T>` | the promise that should be waited on by the spinner and on which depends the resulting spinner icon (success or error). |
| `level`   | `number`, default: `2`                              | the indentation level of the spinner, in case the spinner is the child of some other output. |

```js
import { output } from '@lazybobcat/cuisto-api';
import { $ } from 'execa';

export default async function() {
    await output().animated(
        'Commiting...',
        $('git', ['commit', '-m', 'chore: project initialization']),
    );
}
```

### errorAndExit

The `errorAndExit(message)` will display the provided message before terminating the process.

| Argument  | Type     | Description                      |
| --------- | -------- | -------------------------------- |
| `message` | `string` | the text to display to the user. |

```js
import { output } from '@lazybobcat/cuisto-api';

export default async function() {
    //...
    if (somethingIsWrong) {
        output().errorAndExit('Oops, something went wrong! Exiting...');
    }
}
```
