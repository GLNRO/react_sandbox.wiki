### Creating the Directory Structure
#### Before starting to develop, we need to put a few files & directories in place to continue configuring webpack to build and serve the application.

##### Entry Points
The application needs an index.html where the react application will be rendered, and the actual top level react app component to be rendered. These files can also live in the top level of the repository, but for the purpose of this tutorial, index.html will exist in the top level directory, and App.js, our top level app component file will live in src/. 

#### index.html
```html
<!DOCTYPE html>
<html lang="eng">
  <head>
    <meta charset="UTF-8">
    <title>React Redux 3JS Template</title>
  </head>

  <body>
    <div id="main">
    </div>
  </body>
</html>
```
* The entry html file doesn't need to have anything in it other than a container with a unique selector that React will be able to render the application in. Rendering is body is also possible but not as safe.

#### src/App.js
```javascript
import React, {Component} from 'react';

export default class App extends Component {

  render() {
    return(<div><h1>Hello World</h1></div>)
  }
}
```
* App.js doesn't necessarily have to have anything in it at this point. Right now we're importing react and React.Component from which App is extended. App is exported so it can be accessed elsewhere in the project. At present, App doesn't need to do anything complicated, returning a simple message is sufficient. One thing to note is that whenever Html is returned, it must all be surrounded by a single selector. 
&nbsp;&nbsp;
&nbsp;&nbsp;
Next &nbsp;&nbsp; → &nbsp;&nbsp; [Configuring Webpack & Babel]()