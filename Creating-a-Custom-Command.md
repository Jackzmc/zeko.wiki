Creating a custom command is similar to creating a module.

### Command File
The basic command should look like this template:
```js
module.exports = {
    init(client,logger) {
      logger.info('Initalized!');  
    },
    exit(client) {
        logger.info("I am now exiting");
    },
    run(client,msg,args,flags,logger) {
        
    },
    config: {
        usageIfNotSet:true,
    },
    help: {
        name:["mycmd"],
        description:' a test command',
        usage:'mycmd help'
    }
}
```
or like this:
```js
exports.run = (client,msg,args,flags,logger) => {
	//code to run
};

exports.config = {
	usageIfNotSet: false
};

exports.help = {
	name: ['mycmd'],
	description: 'a test command',
	usage:'mycmd help'
};
```
The run method will be ran every time sometime times the command name with the prefix.
The init() and exit() methods are completetly optional.
You must have a config and help property, with the help having a minimum of a name (array or string)

If you want to load a module in this command, its as simple as using ModuleManager:
### Loading Module
```js
const moduleManager = require('../src/modules/ModuleManager').getInstance();
const myCustomModule = moduleManager.getModule('mymodule')
console.log(myCustomModule.mycustomfunction());
```

