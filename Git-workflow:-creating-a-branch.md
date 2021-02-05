#### Git workflow: creating a branch

**_Before creating a new branch be sure the local version of develop is up-to-date with the most recent remote (github/online) version of develop_**

1. **Making the branch**
   Once the most recent version of develop has been pulled to the local repository, create a new branch for the task. This can be done easily at the command line using the git command:

```
$ git checkout -b mybranchname
```

2. **Branch naming conventions**
   A good practice is to iterate the `feature/` branch prefix to help track project progress and/or better define tasks. The preferred naming convention is to abbreviate the repo name (ex: projectTemplate could be "PT") and then number the task followed by a brief semantic description as follows:

```
$ git checkout -b feature/PT-001_updates-readme-content
```