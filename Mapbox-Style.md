* Contact: [jrbeckwith](https://github.com/jrbeckwith), [jody](https://github.com/jodygarnett), [Matt](https://github.com/mattkrusz)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-1234>
* TLDR: Style generator support for mapbox style specification
* Branch: <https://github.com/geotools/geotools/tree/matrix>

# Description

Mapbox has recently defined an open standard for drawing vector tiles that has been picked up by not only their own software but by the OpenLayers team. Initial investigation into this standard shows that it is a "whole" map standard similar to "sld" describing both the layers that make up the map, and the symbology used to represent them visually. All the example uses we can find online are limited to styling a single layer at a time.

Here are the features we are looking to develop (first as a community module) and then extension extension:

* MBStyleParser -  parse provided JSON file into MBStyle object for internal use
- MBStyle data structure - Thin wrapping around parsed JSON file, providing utility methods for access as java objects and conversion to GeoTools data structures (literals, filters, expressions)
* MBStyleGenerator - generate geotools style objects from the MB Style data structure
* SpiteIconFactory - icon factory configured with PNG sheet and json file documenting icon name / location / bound offsets in sprite sheet

While some features (3d extrusions, camera and lighting angle) are not suitable for use by GeoTools the rest of it looks quite fun.
  
References:
  
* [https://www.mapbox.com/mapbox-gl-style-spec/](https://www.mapbox.com/mapbox-gl-style-spec/)
* [https://boundlessgeo.com/2017/01/using-mapbox-style-objects-open-layers/](https://boundlessgeo.com/2017/01/using-mapbox-style-objects-open-layers/)

# Status

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime
* Ben Caradoc-Davies
* Christian Mueller
* Ian Turton
* Justin Deoliveira
* Jody Garnett
* Simone Giannecchini

# Tasks

_This section is used to make sure your proposal is complete (did you remember documentation?) and has enough paid or volunteer time lined up to be a success. Use initials to indicate volunteer, or :warning: where volunteer is neededs. Proposals that lack resources to be successful are unlikely to be approved._

Rough planning:
* Focus on styling a single layer using a mapbox style
  
  * Requires a parser for mapbox style capable of producing the internal geotools style objects; package as a geotools community module.
  *  Setup geoserver extension and integration for new style format

* Whole map styling (optional)
  
  * LayerGroup defines both an order of layers, and the style associated with each layer - this information can be defined from a single mapbox style
  * (Optional) Consider offering SLD the same ability to define a LayerGroup

# API Change

This is an extension and will be responsible for supporting the use of MapBox Style files.

Code example:

    StyledLayerDescriptor style = MapBoxStyle.parse( reader );

Code example:

    String text = "mapbox://styles/mapbox/streets-v9";
    StyledLayerDescriptor style = MapBoxStyle.parse( text );