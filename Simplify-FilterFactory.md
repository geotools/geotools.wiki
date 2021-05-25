* Contact: [jodygarnett](https://github.com/jodygarnett
* Tracker: https://osgeo-org.atlassian.net/browse/GEOT-3056
* TLDR: Combine FilterFactory and FilterFactory2
* Branch: pending

# Description

Update FilterFactory interface with methods from FilterFactory2.

Default methods for methods that are not supported may be a useful approach. 

Formally this is the difference between:

* FilterFactory - strictly limited to the data structure defined by Filter specifications
* FilterFactory2 - allows for extensions unique to the GeoTools project

References:

* [[Support-for-three-dimensional-envelopes-and-bounding-box-filters]]
* [[Support Multi-Valued Attributes in Filter Comparison Operators]]
* [[Temporal-Filters]] - proposal extending FilterFactory rather than introducing FilterFactory3
* [[FilterFactory-cleanup]] - Pull up methods from FilterFactory2

# Status

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime:
* Ian Turton:
* Jody Garnett: +1
* Nuno Oliveira:
* Simone Giannecchini:
* Torben Barsballe:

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