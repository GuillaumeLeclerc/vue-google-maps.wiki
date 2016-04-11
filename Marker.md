## Description

This component display a google maps marker on the map

## Properties
All the properties are the ones from the Google map Marker object. Here is the list. If you want more details about them read the Google Maps documentation.

- __animation__ (2w)
- __attribution__ (1w)
- __clickable__ (2w)
- __cursor__ (2w)
- __draggable__ (2w)
- __icon__ (2w)
- __label__ (1w)
- __opacity__ (1w)
- __place__ (1w)
- __position__ (2w)
- __shape__ (2w)
- __title__ (2w)
- __zIndex__ (2w)
- __visible__ (2w)

## Events

- __g-click__
- __g-rightclick__
- __g-dblclick__
- __g-drag__
- __g-dragstart__
- __g-dragend__
- __g-mouseup__
- __g-mousedown__
- __g-mouseover__
- __g-mouseout__

## Allowed children components

- [InfoWindow](InfoWindow): If you add an InfoWindow as a child of a Marker then the Info window will follow the position of the marker and a click on the marker will toggle the visibility of the InfoWindow

__Other components will be rendered as if they were not siblings of the Marker Component__


## Setup custom icon for the markers

Before you can add custom icons for your markers, you have to add `:icon.sync="m.icon"` to your marker component in your view.

In your Javascript where you push the markers you need to add the icon url like this:
```javascript
//Push new markers on the map.
this.markers.push(
 {
  icon: { url: '/your/url' }
 }
);
```