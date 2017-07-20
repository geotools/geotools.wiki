* Contact: [whoami](https://github.com/whoami
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-1234>
* TLDR: one line description
* Branch: <https://github.com/geotools/geotools/tree/matrix>

# Description
In this discussion I believe there are two feasible approaches and was looking for any additional input in deciding the best way to move forward with the proposal.

1.  Create a new rendering transformation option.  This approach would be considered a raster-to-raster transformation and would require creating and executing a new process and operation/function and extending its use to the <Transformation> SLD.

2.  Create a new normalization process for colors similar to the Contrast Enhancement normalization, extending the RasterSymbolizer elements.  I feel that this option could be implemented in a couple of different ways as well.
    a. Extend the algorithm vendor option to include HueRotate and Saturation algorithms for Normalize within Contrast Enhancement.
    b. Create a new SLD element "ColorEnhancement" to follow in a similar fashion as Contrast Enhancement and the Normalize, but specifically altering the colorspace.

_Take a couple paragraphs to describe the change, motivations and link out to any design documents. It is especially important to highlight any customer requirements or deadlines._

    // As a Java Library most proposals will include a code example

_We expect proposals to be used to bounce ideas off the community before you have secured budget for the work. This is your chance to ask for a sanity check, confirm the technical approach and see if you forgot anything (such as documentation or QA requirements). Please present this proposal requirement to your management or customer as a way to reduce risk._

References:

* OGC documents
* design docs
* [geotools-devel email discussion](http://osgeo-org.1560.x6.nabble.com/Replacing-Vecmath-td5185578.html)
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