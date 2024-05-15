## Contents

1. [Installation](#installation)
2. [Use the Docker image instead of the node module](#use-the-docker-image-instead-of-the-node-module)
    - [Volume](#volume)
    - [File permissions](#file-permissions)

## Installation

`cuisto` requires git and Node 18+ to run (but we suggest you install or use the latest LTS). Install it using pnpm, npm or whatever you prefered package manager may be:

```bash
npm install -g @lazybobcat/cuisto-cli
```

Check if the installation worked by executing:

```bash
cuisto --version
```

Please note that the globally installed node modules may need to be in your `$PATH` environment variable in order to use `cuisto` as a command.  Please refer to your package manager and OS documentation if you are unable to use the `cuisto` command after successfully installing it.



## Use the Docker image instead of the node module

`cuisto` is also available as a [Docker image](https://hub.docker.com/r/lazybobcat/cuisto). In order to use the image, execute:

```bash
docker run --rm -it -v $(pwd):/app -u $(id -u):$(id -g) lazybobcat/cuisto <command>
```

This commands run the `lazybobcat/cuisto`, passing it a `<command>`.

### Volume
The `-v $(pwd):/app` option creates a volume mapping your current working directory (`$(pwd)`) to the container directory in which cuisto is executed (thus, it allows cuisto to use your file system). Without it, nothing will change on your computer.

### File permissions
The `-u $(id -u):$(id -g)` tells docker to run with the current user permissions. Without it, docker will run as root (thus creating files with root only permissions in your project).


## Initialize the configuration file

todo


## Install a recipe

To execute a recipe hosted on GitHub, simply use the install command:

```bash
cuisto install <recipe> [branch]
```

where `<recipe>` is the `<owner>/<repository>` of the recipe repository (`cuisto` will look for a `schema.json` file). By default the `main` branch will be used, but you can override it by passing a `[branch]` option, allowing you to manage recipe versions.

You can also install recipes that are located on your computer or server by providing a relative path (starting with `.`) or an absolute one:

```bash
cuisto install /path/to/my/recipe
```

You can add or override recipe sources in the configuration, for example if your recipe is not on GitHub but on Gitlab. See [Configuration](#configuration) if you find yourself in this situation.
