## First steps

This is a step by step tutorial for starting developing in Reactive sandbox.

1. Downlaod [sandbox](https://github.com/stanislavhacker/Reactive/blob/master/Reactive-sandbox.zip?raw=true) and unzip it.
2. Install [node.js](https://nodejs.org/download/) and npm
3. Use command in folder, where you unzip Reactive sandbox:

```
npm install
```

4. After instalation complete you can use `grunt default` to run default task with `clean, jasmine, concat, uglify and css`. This make `Production.js` and `Production.css` file. You can develop your project now.

## Folder structure
`src/` - there is place for your source codes. There is `index.js` and `css.js`. 
 - `index.js` is a start point of your application and you can create another files and folders in `src/` folder. But you must specify this files in Grunfile.js od add multi selector `**/*.js` into `files` array variable. 
 - `css.js` is a special file that cannot be deleted and its use for registering all dom element, that are  used for static css generation. Basically its mean all your view root elements.

`test/` - this folder is used for tests of your application

`lib/` - Reactive library and css.html helper file

`index.html` - Base start point of your app (you can create another with all files list for debug)

`package.json` - Npm description file, fill it base on your project

### Now you are ready to developt your own app!