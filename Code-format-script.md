#### Format script
It is important (particularly for a team) to develop projects following a set standard of code quality and style/formatting. Forcing a developer to write in a particular way, however, can create conflict and decrease productivity. It is important to allow a developer to work to the best of their ability & in their own way.

To maintain consistency in production code this template uses an `npm run format` script to handle auto-formatting a developer's code via [eslint](https://github.com/gorsuchtim/projectTemplate/wiki/Eslint) and Prettier.

The format script can be run at the developer's discretion to validate code in development and it is also run in the build process when preparing code for production.

```
$ npm run format
```