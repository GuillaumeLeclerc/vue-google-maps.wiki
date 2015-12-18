# Description

This is a container of [Marker](Marker) components. The only special behavior is that when markers are too close to each others they merge and into a single one and the number of markers merged is displayed as a label.

This was implemented using [Maker Clusterer v3](https://googlemaps.github.io/js-marker-clusterer/docs/examples.html) you can check the documentation if you need more information about the parameters.

If you don't have time to read their documentation you the more important property is the `gridSize` it defines how close two marker must be to be merged into a single one.

## Properties

- __maxZoom__ (1w)
- __calculator__ (1w)
- __gridSize__ (1w)
- __styles__ (1w)

## Events

No events

## Allowed components as a child

- [Marker](Marker): All markers inside a cluster will be merged if too close

__All other children will be rendered with no special behavior__

# Example

```vue
<cluster :gridSize="50">
  <marker :position="{lat: 0, lng:0}"></marker>
  <marker :position="{lat: 1, lng:0}"></marker>
</cluster>

```
