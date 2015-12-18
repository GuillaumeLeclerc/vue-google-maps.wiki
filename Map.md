# Description

This is the root element. You will have to put all `vue-google-maps` inside. otherwise they will not be displayed at all. This component represent the map itself

If the map is not displayed make sure you have loaded `vue-google-maps` with a valid API token.

## Properties

- __`center`__ (2w) : represent the center of the map and has this form : `{lat: number, lng: number}`
- __`zoom`__ (2w) : represents the zoom level of the google maps and must be a positive integer
- __`heading`__ (2w) : Not sure what it is (you should check the google maps documentation for this one
- __`mapTypeId`__ (2w) : Represent the type of the map displayed. It can take multiple values and the four provided by google are : `hybrid`, `terrain`, `roadmap` and `satellite`

## Events

The names are self explanatory, if you want more details you can go on the Google maps documentation these are just wrapper over them.

- __`click`__
- __`dblclick`__
- __`rightclick`__
- __`mousemove`__
- __`mouseout`__
- __`mouseover`__
- __`drag`__
- __`dragend`__
- __`dragstart`__
- __`idle`__
- __`resize`__
- __`tilesloaded`__

## Allowed components as children

- [Marker](Marker)
- [Cluster](Cluster)
- [InfoWindow](InfoWindow)

__All non `vue-google-maps` components will be displayed after the map if you put them inside the Map component__