Custom events can be ran before and after their core events. 
Before custom events can cancel the core/after from running

The before and after properties are optional. (It then wont don't do anything)

## Syntax
```js
module.exports = {
    before() {
      
    },
    after() {

    }
}
```
If you want to be able to cancel the core event and the after event from running then you need to return a promise with `{cancel:true}`.
#### Example
```js
module.exports = {
    before() {
        return new Promise((resolve,reject) => {
            resolve({cancel:true})
        })
    }
}
```