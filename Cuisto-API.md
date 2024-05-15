> *Take it with a grain of salt!*
>
> Please note that `cuisto` is still under active development, the API may not be stable and even if I try to keep the changes as little breaking as possible, some breaking changes may still happen.

Cuisto comes with useful classes and function that can help you write your recipes.

## Contents

1. [Command](#command)
    - [Execute a command](#execute-a-command)
    - [Start a child process](#start-a-child-process)
2. [DockerCompose](#dockercompose)
    - [Create a Docker compose configuration file](#create-a-docker-compose-configuration-file)
    - [Read existing file configuration](#read-existing-file-configuration)
    - [Add a service](#add-a-service)


## Command

The Command class exports static function allowing you to execute commands.

Cuisto uses [execa](https://www.npmjs.com/package/execa) under the hood.

### Execute a command

The static `run()` function will run the given command with the given parameter. It takes three arguments:

| Argument  | Type       | Description               |
|-----------|------------|---------------------------|
| `command` | `string`   | the command to execute (ie: `'git'`). |
| `args`    | `string[]` | the arguments and/or options to pass to the command. Every entry in this array will be treated as a space separated argument (ie: `['add', 'path/to/file1', 'path/to/file2']`. |
| `dryRun`  | `boolean`  | if set to `true`, the command will not actually be executed. Can be overriden by the user if they pass the `--dry-run` option to `cuisto`. Default to `false`. |

`run()` returns a `Promise<string>` with the output of the command.

Example:

```js
import { Command } from '@lazybobcat/cuisto-api';

export default async function() {
    const out = await Command.run('echo', ['Hello, world!']);
    // "out" will contain "Hello, world!"

    Command.run('git', ['add', path/to/file1', path/to/file2']);
}
```

### Start a child process

The static `childProcess()` function will run the given command with the given parameter. It takes two arguments:

| Argument  | Type       | Description               |
|-----------|------------|---------------------------|
| `command` | `string`   | the command to execute (ie: `'git'`). |
| `args`    | `string[]` | the arguments and/or options to pass to the command. Every entry in this array will be treated as a space separated argument (ie: `['add', 'path/to/file1', 'path/to/file2']`. |

`childProcess()` returns a `ExecaChildProcess` which is both a promise and a child process instance with method and properties with the output of the command. See [execa](https://www.npmjs.com/package/execa).

Example:

```js
import { Command } from '@lazybobcat/cuisto-api';

export default async function() {
    const subprocess = Command.childProcess('node');
    // ...
    subprocess.kill('SIGTERM');
}
```

## DockerCompose

The `DockerCompose` class reprensents a Docker compose configuration file and contains method to ease its creation as well as to include it in a parent docker-compose file.

### Create a Docker compose configuration file

The `DockerCompose` constructor takes at least two parameters:

| Argument               | Type                             | Description               |
|------------------------|----------------------------------|---------------------------|
| `vfs`                  | `VirtualFS`                      | the virtual file system to create the file in. |
| `filePath`             | `string`                         | the file path and name. |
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


## Dotenv

## FileGenerator

## Gitignore

## VirtualFS

## Yaml

## input

## output