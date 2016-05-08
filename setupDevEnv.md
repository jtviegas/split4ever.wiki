# Setting up development environment

## setup steps
1. install node  
`$ sudo apt-get install nodejs npm`
2. install grunt  
`$ sudo npm install -g grunt-cli`
3. clone the main project repository  
`$ git clone git@github.com:split4ever/main.git`
4. get into the project folder  
`$ cd main`
5. install project dependencies  
`$ npm install`
6. load grunt  
`$ grunt &`  
...grunt will be watching on `*.js` and `*.css` files on the `src` folder and if there are changes it will kick off a set of tasks:  
 * clean - delete files in `dist/ui` and `dist/backend` folders  
 * concat - concat all `*.js` files into `dist/ui/js/main.js` and all `*.css` files into `dist/ui/css/main.css`  
 * copy - copies `src/ui/index.html` to `dist/ui/`, all `src/backend/` to `dist/backend/`, all images to `dist/ui/img/`  

## notes about development

### _folder structure_
* src - main source folder  
 * backend - nodejs source files
 * ui - single-page-application (spa) html, css, javascript and other resource files
* dist - distribution folder, compiled artifacts
* scripts - dev process scripts, to deploy and test or manage any other dev life cycle stage
* qa - quality assurance folder: unit tests, nowadays only backend tests. Unit tests to `model.js` are implemented to assert mongo db collections editing. Try to run it from the main folder with: `grunt cafemocha`

### _backend_

#### use cases
* provide the spa - we'll do this with `express.static` routing in `index.js`; 
* provide read-only rest api to the mongo db collections through the application http port;
* provide read/write rest api to the mongo db collections through the application https port;

#### guidelines
Every use case will comprise one endpoint with its associated router implementation.  
Every router should then be defined in a folder under `src/backend`. That folder should have a `route.js` file that would define all the endpoint methods.  
As an example, check `'/api/collections'` endpoint defined in `index.js` . It points then to the `route.js` existing in the `collections` folder. `route.js` then defines all the methods in the endpoint and uses other js dependencies to fulfill its purpose( see `functions.js` ).

### _ui_

#### use cases
* browse items
* load more items as page slides down
* view item
* delete item
* edit item
* add item

#### guidelines
* application kicks off in index.html:  
`    ...`  
    `<script>`  
        `//load the app module and give him the body as a container for its html`  
        `$(function () { APP.run( { container: $('#main')  }); });`  
    `</script>`  
    `</head>`  
    `<body id="main"> </body>` 
* all javascript classes are extending `Module` class defined in `src/ui/js/base/module.js`
* `APP` is a global javascript object, providing two functions, `run` and `findModule`,  defined in `src/ui/js/main.js` which purpose is to bootstrap the application creating an `app` object based on the `App` class, defined in `src/ui/js/app.js`. It also defines the modules in the application ( see `appModulesConf` object ) ;

 