## Contents

1. [Installation](#installation)
2. [Use the Docker image instead of the node module](#use-the-docker-image-instead-of-the-node-module)
    - [Volume](#volume)
    - [File permissions](#file-permissions)
3. [Initialize the configuration file](#initialize-the-configuration-file)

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

`cuisto` can take per-project configurations from a `.cuistorc.json` file. You can create and initialize this file by simply running:

```bash
cuisto init [project-name]
```




