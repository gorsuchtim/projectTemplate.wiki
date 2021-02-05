### Code rules & consistency

The project template is designed to allow a developer to easily spin up a local server that supports modern development and is live-loaded on update in the browser. It is also designed to support a certain set of code-behavior rules & best practices without enforcing a strict method of development upon every developer who handles it.

* [Format script](https://github.com/gorsuchtim/projectTemplate/wiki/Code-format-script)



#### Prettier

Prettier is an opinionated code formatter. It enforces a consistent style by parsing code and re-printing it with its own rules (ex: line length, indent spacing, single or double quotes).
It is available as an extention in editors but is not universally lvoed. This template does not enforce its use in development but DOES format the code when preparing for production & to merge the code in order to maintain code style consistency.

```
$ npm run build
```

The build script prepares the development/branch code for production by ensuring it has passed linting & formatting requirements and outputting the code into a production file. If any code does not pass the requirements outlined by the template (or updated by the team) the build will fail.