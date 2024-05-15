## Contents

1. [Install a GitHub recipe](#install-a-github-recipe)
2. [Install a local recipe](#install-a-local-recipe)
3. [Install a recipe from another git repository](#install-a-recipe-from-another-git-repository)


## Install a GitHub recipe

This is the default way to install a recipe. To execute a recipe hosted on GitHub, simply use the install command:

```bash
cuisto install <recipe> [branch]
```

where `<recipe>` is the `<owner>/<repository>` of the recipe repository (`cuisto` will look for a `schema.json` file). By default the `main` branch will be used, but you can override it by passing a `[branch]` option, allowing you to manage recipe versions.


## Install a local recipe

You can also install recipes that are located on your computer or server by providing a relative path (starting with `.`) or an absolute one:

```bash
cuisto install /path/to/my/recipe
```

## Install a recipe from another git repository

You can add or override recipe sources in the configuration, for example if your recipe is not on GitHub but on Gitlab.

Add a list of git links to repository groups or owner in the `"recipe_sources"` configuration of the `.cuistorc.json` file (this file can be created for you by running the `cuisto init` command). For example:

```json
{
    "$schema": "https://raw.githubusercontent.com/lazybobcat/cuisto/main/cuistorc.schema.json",
    "name": "<projectName>",
    "recipe_sources": [
        "git@gitlab.com:<myorg>/<mygroup>"
    ]
}
```

With such a configuration, `cuisto install customrecipe` will try to look for the recipe in the `git@gitlab.com:<myorg>/<mygroup>/customrecipe.git` repository.
