* Contact: [Andrea Aime](https://github.com/aaime
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-6035>
* TLDR: When you have 13 bands, you don't prepare 286 different RGB styles in advance
* Branch: <https://github.com/geotools/geotools/tree/matrix>

# Description

SLD allows to pick specific bands out of a raster, for rendering a false color map. Here is an example:

```
<RasterSymbolizer>
  <ChannelSelection>
    <RedChannel>
      <SourceChannelName>2</SourceChannelName>
    </RedChannel>
    <GreenChannel>
      <SourceChannelName>5</SourceChannelName>
    </GreenChannel>
    <BlueChannel>
      <SourceChannelName>7</SourceChannelName>
    </BlueChannel>
  </ChannelSelection>
<RasterSymbolizer>
```
The schema for ``SourceChannelName`` reports usage of a string, and the [interfaces representing it](https://github.com/geotools/geotools/blob/865cc72a90b07841a4c871d1b07fcc8e5defd35b/modules/library/opengis/src/main/java/org/opengis/style/SelectedChannelType.java#L35) are a match.

This was a suitable approach back when SLD 1.0 and SLD 1.1 were defined, but it's definitely showing its age with the current availability of multispectral imagery (e.g., Sentinel 2 has 13 bands) and hyperspectral imagery (drone mounted hyperspectral sensors have typically hundreds of bands).
A way to pick the bands dynamically, without having to cast them in the SLD, is required.

![Multispectral vs Hyperspectral](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/Mono_multi_and_hyperspectral.svg/500px-Mono_multi_and_hyperspectral.svg.png)

This proposal aims at replacing String with Expression in ``SourceChannelName``, so that context free functions like ``env`` can be used to indicate which bands are to be used in a particular rendering session.

```
<RasterSymbolizer>
  <ChannelSelection>
    <RedChannel>
      <SourceChannelName>
          <ogc:Function name="env">
             <ogc:Literal>B1</ogc:Literal>
             <ogc:Literal>2</ogc:Literal>
          </ogc:Function>
      </SourceChannelName>
    </RedChannel>
    <GreenChannel>
      <SourceChannelName>
          <ogc:Function name="env">
             <ogc:Literal>B2</ogc:Literal>
             <ogc:Literal>5</ogc:Literal>
          </ogc:Function>
      </SourceChannelName>
    </GreenChannel>
    <BlueChannel>
      <SourceChannelName>
          <ogc:Function name="env">
             <ogc:Literal>B3</ogc:Literal>
             <ogc:Literal>7</ogc:Literal>
          </ogc:Function>
      </SourceChannelName>
    </BlueChannel>
  </ChannelSelection>
<RasterSymbolizer>
```

We assume that the ``SourceChannelName`` is seldomly used directly in client code, outside of building instances via factory/builders, so we propose a clean API break, while allowing the factories/builders to still work with fixed strings, along with expressions.

# Assigned to Release

GeoTools 20.0, no backport planned

# Status

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime: 
* Ben Caradoc-Davies: 
* Christian Mueller: 
* Ian Turton: 
* Justin Deoliveira: 
* Jody Garnett: 
* Simone Giannecchini: 

# Tasks

1. Update API with a clean break
2. Update [SLD 1.0 parser](https://github.com/geotools/geotools/blob/master/modules/library/main/src/main/java/org/geotools/styling/SLDParser.java#L1410) and [SLD 1.1 parser](https://github.com/geotools/geotools/blob/master/modules/extension/xsd/xsd-sld/src/main/java/org/geotools/sld/bindings/SLDSelectedChannelTypeBinding.java#L97) and the respective schemas used for validation
2. Update [rendering code](https://github.com/geotools/geotools/blob/865cc72a90b07841a4c871d1b07fcc8e5defd35b/modules/library/render/src/main/java/org/geotools/renderer/lite/gridcoverage2d/BandSelectionNode.java#L202) to use expressions
3. Update the [StyleFactory](https://github.com/geotools/geotools/blob/865cc72a90b07841a4c871d1b07fcc8e5defd35b/modules/library/api/src/main/java/org/geotools/styling/StyleFactory.java#L269) and the [style builder in gt-brewer](https://github.com/geotools/geotools/blob/865cc72a90b07841a4c871d1b07fcc8e5defd35b/modules/extension/brewer/src/main/java/org/geotools/styling/builder/SelectedChannelTypeBuilder.java#L38) to allow usage of Expression, while retaining the old method using String for backwards compatibility.
3. Update the CSS parser to handle dynamic expression
4. Make sure YSLD and MBStyle can at least compile and work as they used to (ideally, also work with expressions, if not too hard)
5. Update documentation both in GeoTools and GeoServer

# API Change

Before:

````Java
import org.geotools.filter.Filter;
public void exampleMethod( DataStore store, Filter filter){
    FeatureCollection collection = store.getFeatures( filter )
     ...   
}
````

After:

````Java
import org.opengis.filter.Filter;
public void exampleMethod( Source source, Filter filter){
    Collection collection = source.content( filter )
    ...   
}
````