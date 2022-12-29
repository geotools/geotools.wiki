* Contact: [jodygarnett](https://github.com/jodygarnett
* Tracker: [GEOT-7287](https://osgeo-org.atlassian.net/browse/GEOT-7287)
* TLDR: Remove "GeoAPI" org.opengis interfaces

# Description

This proposal is to refactor the geotools library to remove the dependencies on org.opengis interfaces.

Our original GeoAPI project was not successful as an outreach activity to other teams (indeed we got one meeting on geometry with degree project and that was about it). While we donated GeoTools interfaces as a starting point  - the activity has not attracted interest (funding or volunteers) to upgrade to the latest **org.opengis** and maintain this relationship.

Having a clean break will allow GeoTools to exist in the same classloader as apache projects that make use of a newer version of these interfaces. It also would allow wrapper(s) to be created if anyone wants to bridge between systems.

Approach:

1. Introduce an **org.geotools.api** packages as a drop-in replacement for **org.opengis** packages where there is no clear GeoTools interface in place. 
   
   This approach is recommended for **org.opengis.geometry** where no clear GeoTools interfaces exist.

2. Pull methods down into existing GeoTools interface and extends relationship.

   This approach is good for interfaces like **org.opengis.style.StyleFactory** that can be folded into
   **org.geotools.style.StyleFactory**.

3. Produce linux or ant script to migrate client code (to be provided with update instructions).
   
   Recommend code-sprint working on this script, when it is able to do the "automatic" conversion of GeoWebCache and GeoServer it is ready.

References:

* [[https://github.com/geotools/geotools/wiki/Resolve-GeoAPI-3.0.0-Incompatibilities]] (withdrawn proposal)
* [[Naming-policy-for-GeoAPI-implementation-classes]] (withdrawn proposal)
* [[Update-Style-Interfaces-to-use-GeoAPI-Filter]] (withdrawn proposal)
* [[Upgrading-styles-with-GeoAPI-Interfaces]] (withdrawn proposal)
* [[Refactor-OpenGIS]]

# Assigned to Release

_The version of GeoTools that will include this change._

GeoTools 29.x.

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

The following outlines the technical tasks required for the change; however this activity requires resources (funding and people) to proceed. 

1. TBD

# API Change

Before:

````Java
import org.opengis.style.StyleFactory;

public void exampleMethod( DataStore store, Filter filter){
    StyleFactory sf = CommonFactoryFinder.getStyleFactory();
}
````

After:

````Java
import org.geotools.StyleFactory;

public void exampleMethod( DataStore store, Filter filter){
    StyleFactory sf = CommonFactoryFinder.getStyleFactory();
}
````