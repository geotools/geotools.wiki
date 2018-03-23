* Contact: [Jorge Gustavo Rocha](https://github.com/jgrocha)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-1234>
* TLDR: Access styles through ResourceInfo

# Description

_Take a couple paragraphs to describe the change, motivations and link out to any design documents. It is especially important to highlight any customer requirements or deadlines._

GeoPackage, PostGIS and Shapefile sidecar files can all be used to associate a StyleLayerDescriptor with a GeoTools FeatureSource.

This proposal introduces ResoureInfo2 with an addition getStyles() method to access these native styles. This is an optional subclass of ResourceInfo that can be implemented by any DataStores with a concept of native styles.

Context:

* The uDig application already uses SLD sidecar files and serves as a prototype for this work.
* GeoPackage has a layer_styles table that contains QGIS and SLD files

Open design questions:

- Should the native styles should be StyleLayerDescriptor, or just FeatureTypeStyle as they are defined per-layer.

- The GeoPackage layer_styles table has a column for styleqml and stylesld, this is probably a mistake for a general purpose specification as it does not allow different versions of the SLD specification to be used and is product specific (the styleqml) file. Recommend switching to schema (name, format, style), where format could be "sld-1.0", "se-1.1", "sld-1.1", "qml-2","mbstyle-8" etc...

References:

* [geoserver-devel email discussion](https://sourceforge.net/p/geoserver/mailman/message/36270142/)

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

1. Introduce ResourceInfo2 with getStyles() method
2. Implement for ShapefileDataStore, using uDig as an example
3. Implement for GeoPackage
4. Implement for PostGIS, using GeoPackage as an example
5. Update the user guide with code example

# API Change

Proposed:

    public interface ResourceInfo2 extends ResourceInfo {
       StyleLayerDescriptor getDefaultStyle();
       Map<String,StyleLayerDescriptor> getStyles();
    }

Alternate:

    public interface ResourceInfo {
       default StyleLayerDescriptor getDefaultStyle(){
          return null;
       }
       default Map<String,StyleLayerDescriptor> getStyles(){
          return Collections.emptyMap();
       }
    }