* Contact: [jodygarnett](https://github.com/jodygarnett
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-1234>
* TLDR: Build with Java 9
* Branch: n/a

# Description

Update GeoTools to build with both Java 8 and Java 9. 

The following issues are known:

* [x] The key regression for Java 9 was a change to ServiceRegistry which was used as GeoTools plugin system. This has been addressed by [FactoryRegistry Refactoring for Java 9 Compatibility](FactoryRegistry-Refactoring-for-Java-9-Compatibility).
* [ ] imageio-ext use of JAXB
* [ ] imageio repackage
* [ ] cross module javadoc
* [ ] SLDTransformTest differences in XML generation and CDATA

The first release of Java 9 made available on October 17th, Oracle has changed the Java roadmap aiming for a shorter release cycle with a release every six months.

References:

* [Update javax.media artifacts for Java 9 compatibility](https://github.com/geosolutions-it/jai-ext/issues/161)
* http://www.oracle.com/technetwork/java/eol-135779.html
* https://wiki.openjdk.java.net/display/quality/Quality+Outreach
* https://github.com/jai-imageio/jai-imageio-core/issues/24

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