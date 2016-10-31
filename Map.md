# Description

This is the root element. You will have to put all `vue-google-maps` inside. otherwise they will not be displayed at all. This component represent the map itself

If the map is not displayed make sure you have loaded `vue-google-maps` with a valid API token.

## Properties

- __`center`__ (2w) : represent the center of the map and has this form : `{lat: number, lng: number}`
- __`bounds`__ (2w) : represents the bounds of the map. To set the bounds, call the method `fitBounds` on the underlying map or on the `Map` component
- __`zoom`__ (2w) : represents the zoom level of the google maps and must be a positive integer
- __`options`__ (1w) : this is the standard ma option object. Don't forget there is vue binding on all properties. If you change it then the map will update automatically!
- __`heading`__ (2w) : Not sure what it is (you should check the google maps documentation for this one
- __`mapTypeId`__ (2w) : Represent the type of the map displayed. It can take multiple values and the four provided by google are : `hybrid`, `terrain`, `roadmap` and `satellite`. You can of course add yours. You will need access to the google object to do so. And you need google maps to be loaded in order to do this. You will need to import the `loaded` promise and then do `loaded.then(function() { /* the google object is defined now */})`

## Javascript Object Properties
- __`vm.mapObject`__ : represents the internal `google.maps.Map` object.
- __`vm.mapCreated`__ : a promise that is resolved to the `google.maps.Map` object when it is created.

## Events

The names are self explanatory, if you want more details you can go on the Google maps documentation these are just wrapper over them.

- __`g-bounds_changed`__
- __`g-click`__
- __`g-dblclick`__
- __`g-rightclick`__
- __`g-mousemove`__
- __`g-mouseout`__
- __`g-mouseover`__
- __`g-drag`__
- __`g-dragend`__
- __`g-dragstart`__
- __`g-idle`__
- __`g-resize`__
- __`g-tilesloaded`__

## Callable Methods

Callable methods are a way to call methods on the underlying Google maps object. You can do it either by calling them on the map vue instance or sending an event `g-methodName`

- __panBy__
- __panTo__
- __panToBounds__
- __fitBounds__

Fore more information on how these methods works please refer to the google API reference
## Allowed components as children

- [Marker](Marker)
- [Cluster](Cluster)
- [InfoWindow](InfoWindow)

__All non `vue-google-maps` components will be displayed after the map if you put them inside the Map component__

## Examples 

```vue

<map
  :center="{lat:0, lng:0}"
  @g-click="clicked++"
></map>
```