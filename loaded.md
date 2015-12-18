## `loaded`

Type: Q promise

It will be resolved when Google maps library is loaded.

You should not really need to use this but it exist just in case.

## Example

```javascript
loaded.then(function(map) {
  console.log('the google map library has been loaded');
})
```