Creating a custom module is easy!

### Module File
The basic module should look like this template:
```js
module.exports = {
    init(client,logger) {
        //anything you wish to run
    },
    config: {
        name: 'mymodule' //this will auto be filed with the files name if undefined
        //any module configuration to be added here
    }
    mycustomfunction(a,b) {
      return a+b;  
    },
    exit(client) {
        //any cleanup code
    }
}
```

A basic module doesn't need anything in the exports. The init(), exit() functions and the config property are all optional.
If you wish to load this module from a command, another module, or event it is as simple as using the ModuleManager.

### Loading Module
```js
const moduleManager = require('../src/modules/ModuleManager').getInstance();
const myCustomModule = moduleManager.getModule('mymodule')
console.log(myCustomModule.mycustomfunction());
```

