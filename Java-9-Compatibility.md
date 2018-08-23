* Contact: [Torben Barsballe](https://github.com/tbarsballe)
* TLDR: Make changes to GeoTools, with the ultimate goal of supporting the Java 11 / 18.9 LTS being released September 2018
* Branch(es):
  * https://github.com/tbarsballe/geotools/tree/java9-compat-1.0
  * Future branches TBD

Roadmap planning:

* Java 9 was released Sep 2017, and contains substantial changes to the inner workings of Java. EOL for Java 9 is Mar 2018.
* Java 18.3 releases in March 2018, EOL Sep 2018
* Java 18.9 is the next Java LTS, in Sep 2018.

GeoTools should be updated so that it is in a place where supporting Java 9, 18.3, and eventually 18.9 is viable. This will be a multi-step process, some of which has already been completed. This page tracks the how we are doing; linking to proposals as required for individual steps.

Risks:

* One of the major changes introduced by java 9 was the jigsaw module system (for a primer on the module system, read [The State of the Module System](http://openjdk.java.net/projects/jigsaw/spec/sotms)).

* JSR-363 Unit of Measure system is being integrated into Java 10.3, conflicting with our old JSR-275 JScience implementation.
  
  [Migrate Units to JSR-363](Migrate-Units-to-JSR-363)

## Known Issues

### Broken Functionality

* [ ] **cross module javadoc**

  This is no longer required as multiple jars will not be publishing into the same package.

### Required for Java 9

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

* [x] [Replace JSR 275 with JSR-363](Replace-JSR-275-Units-Library)
  
  Required for compatibility with Java 18.3.

## Jigsaw Compatibility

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

### Java 11 Only

* [ ] **Java Jigsaw Module System** 
  
  * Add module-info.java definitions to our library and compile with Java 11

  At this point GeoTools can be used with jigsaw out of the box, the module-info.java files activate JRE components preventing the need for workarounds in client applications.

* [ ]  **Java 11 GeoTools use of JAXB and Activation**:

    JAXB and Activation are Java EE modules, and as of Java 9 are not exported by default. They are required by GeoTools (mostly for imageio).
    All Java EE will eventually be dropped from Java and be managed by the Eclipse Foundation. When this occurs, we will need to include them as standalone dependencies.

### ImageIO

* [ ] **imageio-ext use of JAXB**

    https://github.com/geosolutions-it/jai-ext/issues/161

* [ ] **imageio repackage**
  
  More information needed.

## References:

* [The State of the Module System](http://openjdk.java.net/projects/jigsaw/spec/sotms) (Recommended)
* [Update javax.media artifacts for Java 9 compatibility](https://github.com/geosolutions-it/jai-ext/issues/161)
* http://www.oracle.com/technetwork/java/eol-135779.html
* https://wiki.openjdk.java.net/display/quality/Quality+Outreach
* https://github.com/jai-imageio/jai-imageio-core/issues/24