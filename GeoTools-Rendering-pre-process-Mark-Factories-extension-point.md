* Contact: [Fernando](https://github.com/fernandor777)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-6948>
* TLDR: Rendering mark factory ordering and filtering due to performance issues.
* Branch: pending

# Description

## Motivation
We found on some deployments GeoServer WKT evaluation starts with SVG instead GeoTools core ones.

### Tomcat 8+ class loading order changed
From https://www.xspdf.com/resolution/50039947.html
```Order of loading jar files from lib directory, Like many of the issues that trouble new Tomcat users, this problem is usually quite easy WEB-INF/classes and WEB-INF/lib, respectively and in that order. In previous versions of Tomcat, the classloader hierarchy worked a little differently. A classloader for Apache Tomcat 8 which loads the jars of WEB-INF lib in alphabetical order. Prior to version 8, Apache Tomcat loaded the jars of the WEB-INF lib directory in alphabetical order. Starting with version 8, the order is not predictable anymore and can lead to erratic behaviors, especially when deploying applications in a clustered environment.```
                                                                                    
Due to tomcat 8+ random class loading order, on some environments we have for every feature the SVGMarkFactory is tried to execute before the Geotools core ones:
```SVGMarkFactory.getShape(Graphics2D, Expression, Feature)```
    
Take into account the issue randomly happens by tomcat installation/deployment basis.  That's why sometimes it happens after a redeployment.

### The SVG check is slow.
We did a performance improvement before for URL converter code, but anyway SVG WKT parsing check and exception handling is expensive for lots of features in the rendering phase.
We don't have, currently, a way to handle the factories order or execution allow rules in GeoServer.  That's why we are proposing this configuration enhacement.

References:


# Assigned to Release

GeoTools 25.3, 26.0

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
* Jody Garnett:
* Nuno Oliveira:
* Simone Giannecchini:
* Torben Barsballe:

# Tasks

## GeoTools Rendering extension point.

Create a Geotools extension point to process, order and filter MarkFactory extension [in the code line where the Mark Factories are loaded](https://github.com/geotools/geotools/blob/2c0f22f0a5a13885aa1d85faa6f715ea87f3c90e/modules/library/render/src/main/java/org/geotools/renderer/style/SLDStyleFactory.java#L1362).

The extension point on Geotools side will use the Java Service Provider Interface and will load registered implementation of the ```MarkFactoriesProcessor``` interface and execute them in the ```priority()``` order.

The MarkFactoriesProcessor interface will be coded in this example:
```java
public interface MarkFactoriesProcessor {

    Iterator<MarkFactory> processFactories(Iterator<MarkFactory> factories);

    int priority();

}
```

## Application side usage
Applications will be able to implement and register this new extension interface to pre-process ordering and filtering the Mark Factories to allow better rendering performance.