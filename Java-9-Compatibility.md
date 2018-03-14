* Contact: [Torben Barsballe](https://github.com/tbarsballe)
* Tracker: TBD
* TLDR: Make changes to GeoTools, with the ultimate goal of supporting the Java 11 / 18.9 LTS being released September 2018
* Branch(es):
  * https://github.com/tbarsballe/geotools/tree/java9-compat-1.0
  * Future branches TBD

# Description

Java 9 was released Sep 2017, and contains substantial changes to the inner workings of Java. EOL  for Java 9is Mar 2018. As of yet, GeoTools does not build or run on Java 9

The next Java LTS release is Java 11 / 18.9, in Sep 2018.

GeoTools should be updated so that it is in a place where supporting Java 9, 10, and eventually 11 is viable. This will be a multi-step process, some of which has already been completed. This proposal is intended to track the support process as a whole; in some cases secondary proposals may be required for individual steps.

One of the major changes introduced by java 9 was the jigsaw module system (for a primer on the module system, read [The State of the Module System](http://openjdk.java.net/projects/jigsaw/spec/sotms)).

The following issues are known:

* [x] **Java 9 ServiceRegistry restrictions**

    A key regression for Java 9 was a change to ServiceRegistry which was used as GeoTools plugin system. This has been addressed by [FactoryRegistry Refactoring for Java 9 Compatibility](FactoryRegistry-Refactoring-for-Java-9-Compatibility).

* [x]  **Java 9 GeoTools use of JAXB and Activation**: We have documented the runtime parameters needed to activate this dormant JRE modules

* [x] **SLDTransformTest differences in XML generation and CDATA**:

    Java 9 introduces some changes to XML pretty-printing. The new output is technically more accurate, but introduces a number of test failures in GeoTools.

    https://github.com/geotools/geotools/pull/1790
    https://github.com/geotools/geotools/pull/1798

* [x] **CRS/Envelope precision issue**:

    Java 9 increased the precision of certain mathematical operations. This causes some tests that to exact comparisons of double values to fail due to rounding errors which are no longer present.

    https://osgeo-org.atlassian.net/browse/GEOT-5899

* [ ] **Java Jigsaw Module System dependency audit**:
  
  Each dependency does one of the following:
    
  - Dependency includes module-info.java definition describing public packages
  - MANIFEST.INF property defining the name to be used by automatic module system, "org.apache.commons.lang3"
  - If nothing is provided the automatic module system will use the jar name, "apache-commons-lang-3.2.1"
  
  It is our hope that to use "automatic module" for unmaintained dependencies that still work in Java 9.

* [ ] **Java Jigsaw Module System repackage**: The first step to using jigsaw is to repackage our library so no two modules export the same package. This should involve refectory our jars, and will require a proposal for any API drift.

    - Add MANIFEST.INF property defining name to be used by automatic module system
    
    This breakdown of modules, will require shuffling into new jars:
    
    - gt-util: org.geotools.util - for 1/2 of referencing jar
    - gt-opengis: org.geotools.opengis - 
    - gt-api: org.geotools.api - referring api, metadata, opengis, api
    - gt-coverage: org.geotools.coverage
    - gt-main: org.geotools.main - focuses on implementations and base classes from main, data, xml
    - gt-data: org.geotools.data - data, jdbc
    - gt-render: org.geotools.render
    - gt-cql can move to extension
       
    At this point GeoTools could be used with jigsaw, but still require command line parameters to activate JRE components.

* [ ] **Java Jigsaw Module System** 
  
  * Add module-info.java definitions to our library

  At this point GeoTools can be used with jigsaw out of the box, the module-info.java files activate JRE components preventing the need for workarounds in client applications.

* [ ]  **Java 18.9 GeoTools use of JAXB and Activation**:

    JAXB and Activation are Java EE modules, and as of Java 9 are not exported by default. They are required by GeoTools (mostly for imageio).
    All Java EE will eventually be dropped from Java and be managed by the Eclipse Foundation. When this occurs, we will need to include them as standalone dependencies.

* [ ] **imageio-ext use of JAXB**

    https://github.com/geosolutions-it/jai-ext/issues/161

* [ ] **imageio repackage**
  
  More information needed.

* [ ] **cross module javadoc**

  This is no longer required as multiple jars will not be publishing into the same package.


## References:

* [Update javax.media artifacts for Java 9 compatibility](https://github.com/geosolutions-it/jai-ext/issues/161)
* http://www.oracle.com/technetwork/java/eol-135779.html
* https://wiki.openjdk.java.net/display/quality/Quality+Outreach
* https://github.com/jai-imageio/jai-imageio-core/issues/24
* [The State of the Module System](http://openjdk.java.net/projects/jigsaw/spec/sotms)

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

1. TBD

# API Change

None planned