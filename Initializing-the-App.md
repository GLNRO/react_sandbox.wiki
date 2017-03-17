### Initialization Checklist
#### The following will detail the setup necessary to write the application.

##### 1. Initialize the repository by running
```bash
npm init
```
* This will initialize your directory as a node application with a package.json, which you can add dependencies and dev-dependencies to directly or install on the cli.

* The production dependencies include [**react**](https://www.npmjs.com/package/react), [**react-dom**](https://www.npmjs.com/package/react-dom), [**react-router**](https://www.npmjs.com/package/react-router), [**redux**](https://www.npmjs.com/package/redux), and [**redux-thunk**](https://www.npmjs.com/package/redux-thunk).

* For dev dependencies, we'll be using several [**babel**](https://babeljs.io/) packages to transpile our code, allowing us to use ES6 syntax. For development, this project uses [**webpack**](https://webpack.github.io/) to bundle the application as well as [**webpack-dev-server**](https://webpack.github.io/docs/webpack-dev-server.html) to temporarily serve the application. There will be a branch dedicated to configuring the app with nginx coming soon. 

* For testing, the project uses the [**mocha**](https://mochajs.org/) testing framework, the [**chai**](http://chaijs.com/) assertion library, [**jsdom**](https://github.com/tmpvar/jsdom) as a headless browser, [**sinon**](http://sinonjs.org/) for spies/stubs/mocks, and [**enzyme**](https://github.com/airbnb/enzyme) for the react testing utilities. Enzyme plays pretty well with mocha and chai. [**Redux-logger**](https://github.com/evgenyrodionov/redux-logger) and [**react-addon-test-utils**](https://facebook.github.io/react/docs/test-utils.html) are also included to facilitate additional debugging. 

* Additional configuration packages include file-loader and html-webpack-plugin for webpack. 

##### 2. Installing packages

###### Installing production depencies
```bash
npm install <package-name> --save
```

###### Installing dev dependencies
```bash
npm install <package-name> --save-dev
```

Feel free to copy the dependencies directly from the package.json or install them individually. Remember to add node_modules/ to the .gitignore. 
  
   
Next &nbsp;&nbsp; → &nbsp;&nbsp; [Setup Directory](https://github.com/GLNRO/react_sandbox/wiki/Directory-Structure)