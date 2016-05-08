# Setting up development environment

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



