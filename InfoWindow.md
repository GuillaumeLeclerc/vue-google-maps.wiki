# Description

This component represent a google map InfoWindow. It can have two different behavior. Either it is a child of a marker or not.

- __As a child of marker__ : This info window is bound to the marker. The position will be always the same (you should not specify the `position` property for such info windows). And if the user click on the marker the `opened` attribute will be toggled
- __As a child of any other component__: This info window is free. You must set the `position` and `opened` properties

## The content of the Info window

You can set the content of the Info window in two different ways : 

- By using the `content` property. The content of the Info Window will be updated in real time
- By adding html content as a child of the Info window component. The content will also be updated in real time (except for IE, it is refreshed with a frequency of 2Hz)

You can see the examples below if you don't get it

## Properties

- __opened__ (2w) : Boolean: __This is the only non Google property__. It represent the state of the Info window : opened or not.
- __position__ (1w)
- __zIndex__ (2w)
- __content__ (2w) : This one is not required if you use nested HTML inside the Info Window component

# Examples 

## Using `content` and bound to a marker

```vue
<marker :position:"{lat: 0, lng: 0}">
  <info-window content="Hello you can use {{moustache}} expressions here ! "></info-window>
</marker>
```

## Using child elements and not bound to a marker
```vue
<info-window :position="{lat:0, lng:0}">
  I can use <b>HTML</b> here and {{moustache}} expressions too !<br>
  I am not bound to any markers. I'm freeee.
</info-window>
```