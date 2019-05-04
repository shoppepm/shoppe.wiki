**See also: [Creating a package](Creating-a-package.md)**

Shoppe currently makes it possible to use two types of repositories: GitHub repositories and local repositories.

Each repository contains folders for each architecture. These architecture folders have subfolders that contain package information.

To add a repository, add it to the repository file, located by default in ``~/.config/shoppe/repos``.

Each line represents a different repository. The following lines can be added:

```
GithubRepo=user/reponame
Local=/path/to/repository
```

Modify them to your own needs.

If you need an example, check the [official repository](https://github.com/knuxify/shoppe-repos).
