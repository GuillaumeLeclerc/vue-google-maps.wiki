# Description

This component display a input field with auto completion for places from google API

__Important__: Be sure you load the `places` library from google to make this component work

```javascript
load("token", version, ['places']);
```

## Properties


### From the google maps api, (go to their documentation for more information)
- __bounds__ (2w)
- __place__ (2w): This is a two way reversed, you can read but write will be ignored
- __componentRestrictions__ (1w)
- __types__ (1w)

### Additional (and cool) features from this library
- __placeholder__ (1w, String): The placeholder inside this input field
- __class__ (1w, String): The class to attach to the input
- __label__ (1w, String): A label to put in front of the input
- __selectFirstOnEnter__ (1w, Boolean): If true, when a user press enter and no place was selected, the first matching place is selected


## Events

- __g-place_changed__

