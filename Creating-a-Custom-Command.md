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
        /*flags is all the flags that were defined. It uses the linux getopts syntax
          example: --debug-level 2 would make flags be an object: { 'debug-level': 2 }
          if in config the flag name is defined, it can be converted to boolean
        */
    },
    config: {
        flags: {
           debug: Boolean //will make any --debug convert to true/false and dont use text behind it
           debug: { //this will define 'debug' as boolean, with 'd' also being the same thing. 
               type: Boolean,
               aliases: ["d"]
           }
        }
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

## Command Config Options
In the config property you can define these keys:
* usageIfNotSet - This will automatically send the help menu if there are no arguments, not running your code
* flags - Will parse flags into their correct types. Is optional, with default being strings [See above for example]

### Loading Module
If you want to load a module in this command, its as simple as using ModuleManager:
```js
const moduleManager = require('../src/modules/ModuleManager').getInstance();
const myCustomModule = moduleManager.getModule('mymodule')
console.log(myCustomModule.mycustomfunction());
```

