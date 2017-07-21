* Contact: [John Schulz](https://github.com/johngschulz)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5786>
* TLDR: Support for hue rotate and saturation for 3 or 4 band rasters
* Branch: <https://github.com/geotools/geotools/tree/matrix>

Create a new rendering transformation option.  This approach would be considered a raster-to-raster transformation and would require creating and executing a new process and operation/function and extending its use to the `<Transformation>` SLD.

This will allow the transformation to adjust the color of 3 band rasters by changing the color space to rotate the images hue for aesthetic purposes before styling the raster layer.

The steps that need to be taken are:
1. Create a new HueRotateProcess.java at org.geotools.process.raster looking something like:

        public class HueRotateProcess implements RasterProcess {

        // make use of coverage processor and describe the parameters
        //  .....
          return (GridCoverage2d) PROCESSOR.doOperation(param);
        }

2. Create a HueRotateOperation.java at org.geotools.coverage.processing.operation looking something like:
            public class HueRotateOperation extends Operation2D {
           // create the operation to be invoked by HueRotateProcess by way of a constructing "HueRotate" operation
          // with parameter descriptors
        }

3.  Add org.geotools.process.raster.HueRotateProcess to RasterProcess META-INF library org.geotools.process.raster.RasterProcess


_Take a couple paragraphs to describe the change, motivations and link out to any design documents. It is especially important to highlight any customer requirements or deadlines._

    // As a Java Library most proposals will include a code example

_We expect proposals to be used to bounce ideas off the community before you have secured budget for the work. This is your chance to ask for a sanity check, confirm the technical approach and see if you forgot anything (such as documentation or QA requirements). Please present this proposal requirement to your management or customer as a way to reduce risk._

References:

* http://docs.geoserver.org/stable/en/user/styling/sld/extensions/rendering-transform.html
* http://crawlingrobotfortress.blogspot.ca/2013/06/optimizing-hue-rotation-operator.html
* [geotools-devel email discussion](http://osgeo-org.1560.x6.nabble.com/Hue-Rotate-for-Rasters-td5327660.html)
* [GeoTools change proposal](http://docs.geotools.org/latest/developer/procedures/proposal.html)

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

1. Update implementation
2. Verify with test case
3. Remove deprecated code
4. Documentation changes
   * API change make a note [upgrading page](http://docs.geotools.org/latest/userguide/welcome/upgrade.html).
   * Update the user guide with code example
# Example
    <?xml version="1.0" encoding="ISO-8859-1"?>
    <StyledLayerDescriptor version="1.0.0"
      xsi:schemaLocation="http://www.opengis.net/sld StyledLayerDescriptor.xsd"
      xmlns="http://www.opengis.net/sld"
      xmlns:ogc="http://www.opengis.net/ogc"
      xmlns:xlink="http://www.w3.org/1999/xlink"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <NamedLayer>
        <Name>hue_rotate</Name>
        <UserStyle>
          <Title>Hue Rotate</Title>
          <Abstract>Rotates hue of each pixel from raster</Abstract>
          <FeatureTypeStyle>
          <Transformation>
            <ogc:Function name="ras:HueRotate">
              <ogc:Function name="property">
                <ogc:Literal>data</ogc:Literal>
              <ogc:Function name="property">
                <ogc:Literal>hue</ogc:Literal>
                <ogc:Literal>30</ogc:Literal>
              </ogc:Function>
            </ogc:Function>
            <ogc:Function name="parameter">
                 <ogc:Literal>outputBBOX</ogc:Literal>
                 <ogc:Function name="env">
                   <ogc:Literal>wms_bbox</ogc:Literal>
                 </ogc:Function>
               </ogc:Function>
               <ogc:Function name="parameter">
                 <ogc:Literal>outputWidth</ogc:Literal>
                 <ogc:Function name="env">
                   <ogc:Literal>wms_width</ogc:Literal>
                 </ogc:Function>
               </ogc:Function>
               <ogc:Function name="parameter">
                 <ogc:Literal>outputHeight</ogc:Literal>
                 <ogc:Function name="env">
                   <ogc:Literal>wms_height</ogc:Literal>
                 </ogc:Function>
               </ogc:Function>
             </ogc:Function>
          </Transformation>
          <Rule>
            <RasterSymbolizer>
              <Opacity>1.0</Opacity>
            </RasterSymbolizer>
          </Rule>
          </FeatureTypeStyle>
        </UserStyle>
      </NamedLayer>
    </StyledLayerDescriptor>

# API Change

Before:

    import org.geotools.filter.Filter;
    public void exampleMethod( DataStore store, Filter filter){
        FeatureCollection collection = store.getFeatures( filter )
         ...   
    }

After:

    import org.opengis.filter.Filter;
    public void exampleMethod( Source source, Filter filter){
        Collection collection = source.content( filter )
        ...   
    }