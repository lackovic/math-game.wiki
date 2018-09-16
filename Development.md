## Table of Contents

1. [Development setup](#development-setup)
    * [Version control](#version-control)
    * [Source code editor](#source-code-editor)
    * [Graphics](#graphics)
    * [Infrastructure resources](#infrastructure-resources)
2. [Live demo](#live-demo)
3. [Documentation](#documentation)

## Development setup

### Version control

* [Git](https://git-scm.com/)
* [TortoiseGit](https://tortoisegit.org/)

### Source code editor

* [Visual Studio Code](https://code.visualstudio.com/)
  * Extensions:
    1. [Node.js Extension Pack](https://marketplace.visualstudio.com/items?itemName=waderyan.nodejs-extension-pack)
    1. [Angular Extension Pack](https://marketplace.visualstudio.com/items?itemName=doggy8088.angular-extension-pack)
    1. [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)
  * Custom settings:

```javascript
{
    "editor.mouseWheelZoom": true,
    "files.autoSave": true,
    "files.exclude": {
        "client/node_modules": true,
        "client/dist": true,
        "client/firebase/public": true,
        "server/node_modules": true,
        "server/dist": true
    }
}
```

### Graphics

* [Inkscape](https://inkscape.org/)
* [SVG optimiser](http://petercollingridge.appspot.com/svg-optimiser)

### Infrastructure resources

* [Angular, version 6](https://angular.io/)
* [Angular CLI](https://cli.angular.io/)
* [Angular ng-bootstrap](https://ng-bootstrap.github.io/)
* [Node.js, version 10.4.0](https://nodejs.org/)
* [Express](http://expressjs.com/)
* [Socket.IO](https://socket.io/)

## Live demo

* Client deployed on [Google Firebase](https://firebase.google.com/)
* Server deployed on [Heroku](https://www.heroku.com/)

## Documentation

* [Bootstrap 4 components](https://getbootstrap.com/docs/4.0/components/alerts/)
* [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Real Time Apps with TypeScript: Integrating Web Sockets, Node & Angular](https://medium.com/dailyjs/real-time-apps-with-typescript-integrating-web-sockets-node-angular-e2b57cbd1ec1)
* [About READMEs](https://help.github.com/articles/about-readmes/)
* [Angular Router: Query Parameters](https://alligator.io/angular/query-parameters/)
* [Deploying on Google Firebase](https://firebase.google.com/docs/hosting/deploying)
* [Deploying Node.js Apps on Heroku](https://devcenter.heroku.com/articles/deploying-nodejs)
* [Play by Play: Fundamentals of Angular Testing](https://app.pluralsight.com/library/courses/play-by-play-fundamentals-of-angular-testing)
* [Angular Unit Testing](https://codecraft.tv/courses/angular/unit-testing/overview/)


