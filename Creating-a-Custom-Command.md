Creating a custom command is similar to creating a module.

### Syntax
The basic command should look like this template:
```js
module.exports = {
    init(client,logger) {
      logger.info('Initalized!');  
    },
    exit(client,logger) {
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
               aliases: ["d"], //is optional
               default: true //is optional, can be string too
               description: "An example description of flags purpose" //is optional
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
or like this: (this is the bare minimum)
```js
exports.run = (client,msg,args,flags,logger) => {
    //code to run
};

exports.config = {
};

exports.help = {
	name: ['mycmd'],
	description: 'a test command',
	usage:'mycmd help'
};
```
The run method will be ran every time sometime times the command name with the prefix.
The init() and exit() methods are completely optional.
You must have a config and help property, with the help having a minimum of a name (array or string)

## Command Config Properties
In the config property you can define these keys:
* usageIfNotSet - This will automatically send the help menu if there are no arguments, not running your code
* flags - Will parse flags into their correct types. Is optional, with default being strings [See above for example]
* hideFlags - Will not automatically show the flags option above in help menu.
* hidden - Will not be shown in the help menu. 

## Command Help Properties
These properties will be used in the help menu
* name - Can either be a string or an array of names. First string will be main name
* example - Example text to add to the help menu
* description - Description of what the command does
* usage - A usage syntax for the command. Will automatically prepend client prefix
* fields - An array of discord embed fields (format: `[{name,value}]`)

### Loading Module
If you want to load a module in this command, its as simple as using ModuleManager:
```js
const moduleManager = require('../src/modules/ModuleManager').getInstance();
const myCustomModule = moduleManager.getModule('mymodule')
console.log(myCustomModule.mycustomfunction());
```

