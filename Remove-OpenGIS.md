* Contact: [jodygarnett](https://github.com/jodygarnett)
* Tracker: [GEOT-7287](https://osgeo-org.atlassian.net/browse/GEOT-7287), OSGeo [todo#142](https://git.osgeo.org/gitea/osgeo/todo/issues/142)
* TLDR: Remove "GeoAPI" org.opengis interfaces

# Description

This proposal is to refactor the geotools library to remove the dependencies on org.opengis interfaces.

Our original GeoAPI project was not successful as an outreach activity to other teams (indeed we got one meeting on geometry with degree project and that was about it). While we donated GeoTools interfaces as a starting point  - the activity has not attracted interest (funding or volunteers) to upgrade to the latest **org.opengis** and maintain this relationship.

Having a clean break will allow GeoTools to exist in the same classloader as apache projects that make use of a newer version of these interfaces. It also would allow wrapper(s) to be created if anyone wants to bridge between systems.

Approach:

1. Introduce an **org.geotools.api** packages as a drop-in replacement for **org.opengis** packages where there is no clear GeoTools interface in place. 
   
   This approach is recommended for **org.opengis.metadata** where no clear GeoTools interfaces exist.

2. Pull methods down into existing GeoTools interface and extends relationship.

   This approach is good for interfaces like **org.opengis.style.StyleFactory** that can be folded into
   **org.geotools.style.StyleFactory**.

3. Produce linux or ant script to migrate client code (to be provided with update instructions).
   
   Recommend code-sprint working on this script, when it is able to do the "automatic" conversion of GeoWebCache and GeoServer it is ready.

4. Stretch goal: Remove interfaces that have no implementations, such as **org.opengis.geometry** interfaces.

5. Stretch goal: Consistent handling of mutable vs immutable data structures. This addresses a design change that was introduced to take part in the GeoAPI project.
   
   To prevent having two API disruptions for our community of [downstream projects](https://mvnrepository.com/artifact/org.geotools/gt-main/usages?sort=newest) this topic should be addressed in conjunction with the removal of ``org.opengis`` package use.

The key differences observed between GeoAPI interfaces and GeoTools interfaces:

- GeoTools interfaces are often read-write (with set methods or direct list access), where org.opengis interfaces are read-only.

  This is an important distinction, having immutable interfaces avoids requirement to copies when sharing a data structure between threads. The filter and style classes have a lot of workarounds with ``clone()`` and ``cast()`` methods to bridge this difference.

- GeoTools interfaces often have extra helper methods to make the data structure easier to use (and thus may not be minimal).
  
  Use of interface default methods for extra helper methods can provide ease-of-use comforts while avoiding
  requiring boiler-plate code in each implementation.
  
  ```java
  public Object accept(StyleVisitor visitor, Object data) {
    return visitor.visit(this, data);
  }
  ```

References:

* [[https://github.com/geotools/geotools/wiki/Resolve-GeoAPI-3.0.0-Incompatibilities]] (withdrawn proposal)
* [[Naming-policy-for-GeoAPI-implementation-classes]] (withdrawn proposal)
* [[Update-Style-Interfaces-to-use-GeoAPI-Filter]] (withdrawn proposal)
* [[Upgrading-styles-with-GeoAPI-Interfaces]] (withdrawn proposal)
* [[Refactor-OpenGIS]]
* [immutable naming conventions](https://programming.guide/immutable-setters-naming-conventions.html)
* [GeoAPI 3.0](https://www.ogc.org/standard/geoapi/)

# Assigned to Release

Pending resources, GeoTools ``30.x``.

# Status

Choose one of:

* [x] Under Discussion
* [x] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime: +1
* Ian Turton: +1
* Jody Garnett: +1 
* Nuno Oliveira: +0
* Simone Giannecchini: +1
* Torben Barsballe: +1

# Tasks

The following outlines the technical tasks required for the change; however this activity requires resources (funding and people) to proceed. 

0. ✅ Request funding from OSGeo and Sponsors for a breaking change effecting downstream projects.
   
   Presented as an [cross-project OSGeo initiative](https://wiki.osgeo.org/wiki/OSGeo_Budget_2023#OSGeo_Initiatives) with target of $20,000. See OSGeo [todo#142] for background.
   
   This activity is not worth starting without both communication and resources to support downstream projects.

1. IDE refactor responsible for updating library and test cases; resulting in stand-alone commit:

2. Make a decision on a package by package basis

   * 👍🏻 Interface refactor to org.geotools.api package.
   
     This can be used if there is not a good existing geotools package, or if we need to define concepts in the same module to avoid split-package across module boundaries.

   * 👍🏻 Method pulldown to existing GeoTools interface.

     This is preferred to restore the original GeoTools naming convention of *Interface*, *Interface*Factory, *Interface*Impl, or Default*Interface* alongside each other in the same package.

   * 👎🏻  Interface refactor to existing GeoTools package.
   
     If there is not an existing GeoTools interface, refactor org.opengis interface to operate alongside it's implementation.
     *This approach is not working as it results in too much interaction between modules forcing split-packages*

3. Ant script to update client projects (concurrent with steps 1-3 above).
   
   Test against geotools doc examples, geowebcache, and geoserver.

Communication (using issues to communicate with affected projects):

* GeoTools: https://osgeo-org.atlassian.net/browse/GEOT-7287
* GeoTools branch: https://github.com/geotools/geotools/blob/remove-opengis/
* GeoWebCache: https://github.com/GeoWebCache/geowebcache/issues/1151
* mapfish-print-v2: https://github.com/mapfish/mapfish-print-v2/issues/11
* GeoFence: https://github.com/geoserver/geofence/issues/246
* GeoServer: https://osgeo-org.atlassian.net/browse/GEOS-11070
* GeoNode: https://github.com/GeoNode/geoserver-geonode-ext/issues/173 / https://github.com/GeoNode/geoserver-geonode-ext/issues/172
* GeoMesa: https://geomesa.atlassian.net/browse/GEOMESA-3285
* GeoNetwork: https://github.com/geonetwork/core-geonetwork/issues/7215
* GeoWave: https://github.com/locationtech/geowave/issues/1914
* GeoTrellis: https://github.com/locationtech/geotrellis/issues/3515
* 52North SOS: https://github.com/52North/SOS/issues/1565

# API Change

## Method pulldown to existing GeoTools interface

Where an existing GeoTools interface extends an org.opengis interface the methods can be pulled back down into GeoTools. Client code can then use the GeoTools interface directly (if they were not already doing so).
 
Before:

````Java
import org.opengis.style.StyleFactory;

public void exampleMethod( DataStore store, Filter filter){
    StyleFactory sf = CommonFactoryFinder.getStyleFactory();
}
````

After:

````Java
import org.geotools.styling.StyleFactory;

public void exampleMethod( DataStore store, Filter filter){
    StyleFactory sf = CommonFactoryFinder.getStyleFactory();
}
````

Upgrade:

```xml
    <replace dir="${update}">
      <include name="**/*.java"/> <!-- source-code -->
      <include name="**/*.rst"/> <!-- documentation -->
      <include name="**/*.txt"/> <!-- documentation -->
      <include name="**/*.md"/> <!-- documentation -->
      <include name="**/*.html"/> <!-- package.html -->
      <replacefilter token="org.opengis.style.StyleFactory" value="org.geotools.styling.StyleFactory"/>
    </replace>
```

## Interface refactor to existing GeoTools package

For **org.opengis** interfaces with no GeoTools equivalent - remove or refactor to existing **org.geotools** package along side their implementation. Care should be taken to preserve GeoTools naming conventions.

* org.opengis.coverage.grid can move to org.geotools.coverage.grid

   * Format! → just move it!
   * GridCoordinate → just move it
   * GridCoverage → just move it
   * GridCoverageReader → move it
   * GridCoverageWriter → move it
   * GridEnvelope → safe to move
   * GridGeometry → safe
   * GridNotEditableException → remove
   * InvalidRangeException → remove

### BEFORE
```java
package org.opengis.filter.sort;

public interface SortBy {
  PropertyName getPropertyName();
  SortOrder getSortOrder();
}
```

### AFTER
```java
package org.geotools.filter;

public interface SortBy {
  PropertyName getPropertyName();
  SortOrder getSortOrder();
}
```

### Upgrade
```xml
    <replacefilter token="org.opengis.filter.sort.SortBy" value="org.geotools.filter.SortBy"/>
```

## Interface refactor to org.geotools.api package

For **org.opengis** interfaces with no GeoTools equivalent and no suitable GeoTools package - either remove or refactor to **org.opengis.api**.

### BEFORE

```java
package org.opengis.annotation;

...

@Documented
@Target(METHOD)
@Retention(SOURCE)
public @interface Association {
    /**
     * Association name.
     *
     * @return The association name.
     */
    String value();
}
```

### AFTER

```java
package org.geotools.api.annotation;

...

@Documented
@Target(METHOD)
@Retention(SOURCE)
public @interface Association {
    /**
     * Association name.
     *
     * @return The association name.
     */
    String value();
}
```

### Upgrade
```xml
    <replacefilter token="org.opengis.coverage.grid" value="org.geotools.coverage.grid"/>
```

## Consistent handling of mutable vs immutable data structures

One side effect of pulling down **org.opengis.style** and **org.opengis.filter** interfaces is that they are documented as being immutable, while the GeoTools equivalent classes are mutable with set methods.

This proposal takes a strong stance that the mutable objects are acting as builders for the immutable data structure shared between threads. The builders should be freely editable, with their own visitors for changing in place.

If my thinking is correct we can use the copy on write approach, so that the immutable object under construction is available to be shared at any time. It may even be possible to automate a bit of this with a dynamic proxy.

### BEFORE

The org.opengis interfaces follow java bean naming conventions with ``get`` methods, but are documented as being immutable:

```java
package org.opengis.style;

public interface Fill {
  GraphicFill getGraphicFill();
  Expression getColor();
  Expression getOpacity();
  Object accept(StyleVisitor visitor, Object extraData);
}
```

The org.geotools.styling interfaces follow java bean naming conventions with ``get`` and ``set`` methods, and are documented as being mutable:

```java
package org.geotools.styling;

public interface Fill extends org.opengis.style.Fill {
  static final Fill DEFAULT;
  static final Fill NULL;

  Graphic getGraphicFill();
  void setGraphicFill(org.opengis.style.Graphic graphicFill);

  void accept(org.geotools.styling.StyleVisitor visitor);

  abstract class ConstantFill implements Fill;
}
```

Implementation ``set`` methods use ``cast`` convention to convert to mutable implementations (creating copy if required). Type narrowing on ``get`` methods to document that mutable implementations are being returned. These classes occasionally have **Constant**Interface where the set methods throw an UnsupportedOperationException.

```java
package org.geotools.styling;

public class FillImpl implements Fill, Cloneable {
  protected FillImpl();
  FillImpl(FilterFactory factory);
  setFilterFactory(FilterFactory factory);

  public Expression getColor();
  public void setColor(Expression rgb);
  public void setColor(String rgb);

  public Expression getOpacity();
  public void setOpacity(Expression opacity);
  public void setOpacity(String opacity);

  public org.geotools.styling.Graphic getGraphicFill();
  public void setGraphicFill(org.opengis.style.Graphic graphicFill);

  public Object accept(StyleVisitor visitor, Object data);
  public void accept(org.geotools.styling.StyleVisitor visitor);

  public int hashCode();
  public boolean equals(Object oth);

  public Object clone();
  static FillImpl cast(org.opengis.style.Fill fill)
}
```

### AFTER copy on write

Following java bean naming conventions, with only ``get`` methods:

```java
package org.geotools.styling;

public interface Fill {
  Expression getColor();
  Expression getOpacity();
  GraphicFill getGraphicFill();
  default Object accept(StyleVisitor visitor, Object extraData) {
    return visitor.visit(this)
  }
}
```

The default Fill data object implementation:
```java
package org.geotools.styling;

public class FillImpl implements Fill {
  private Expression color;
  private Expression opacity;
  private GraphicFill fill;
  DefaultFill(Expression color, Expression opacity, GraphicFill fill){ ... }
  Expression getColor(){ return color; }
  Expression getOpacity(){ return opacity; }
  GraphicFill getGraphicFill(){ return fill; }
  int hashcode(){..}
  boolean equals(Object other){..}
}
```

Following java bean naming conventions ``get/set`` for a mutable builder, with lazy copy-on-write creation:

```java
package org.geotools.styling;

public class FillBuilder {

  Fill obj;
  GraphicFillBuilder graphicFill;

  FillImpl(){...}
  FillImpl(FillBuilder copy){...}
  FillImpl(org.geotools.style.Fill copy){...}
  StyleFactory getStyleFactory(){...}
  void setStyleFactory(StyleFactory factory){...}
  void init(Fill fill){...}
  
  Expression getColor(){
    return obj.getColor();
  }
  void setColor(Expression color){
     if (getColor() != color){
       this.obj = getStyleFactory().fill( color, getOpacity(), getGraphicFill() );
     }
  }
  Expression getOpacity(){
    return obj.getOpacity();
  }
  void setOpacity(Expression opacity){
    if (getOpacity() != opacity) {
      this.obj = getStyleFactory().fill( getColor(), opacity, getGraphicFill() );
    }
  }
  GraphicFillBuilder getGraphicFill(){
     return this.graphicFill != null ? this.graphicFill.build() : this.object.getGraphicFill();
  }
  void setGraphicFill(GraphicFill graphicFill){
     if (getGraphicFill() != graphicFill) {
       this.graphicFill = new GraphicFillBuilder(graphicFill);
       this.graphicFill.setStyleBuilder(getStyleBuilder);
     }
  }

  void accept(org.geotools.styling.StyleBuilderVisitor visitor) {
    visitor.visit(this);
  }

  public int hashCode(){..}
  public boolean equals(Object other){..}

  Fill build(){
      GraphicFill fill = getGraphicFill();
      if( obj.getGraphicFill() != fill ){
         this.obj = getStyleFactory().fill( getColor(), getOpacity(), fill );
      }
      return this.obj;
  }
}
```

### ALTERNATIVE: fluent api with immutable naming conventions

Following immutable naming conventions, with default methods for any boiler-plate code:

```java
package org.geotools.styling;

public interface Fill {
  GraphicFill graphicFill();
  Fill graphicFill(GraphicFill graphicFill);
  Expression color();
  Fill color(Expression color);
  Expression opacity();
  Fill opacity(Expression opacity);
  default Object accept(StyleVisitor visitor, Object extraData) {
    return visitor.visit(this)
  }
}
```

Implementation:

```java
package org.geotools.styling;

public class FillImpl implements Fill {
   StyleFactory factory;
   Expression color;
   Expression opacity;   
   public FillImpl(StyleFactory factory){
      this.factory = factory;
   }
   public Expression color(){
    return color;
  }
  Fill color(Expression color){
    return factory.fill(color,this.opacity,this.graphicFill);
  }
  Expression opacity(){
    return this.opacity;
  }
  Fill opacity(Expression opacity){
    return factory.fill(this.color,opacity,this.graphicFill);
  }
 Graphic graphicFill(){
    return this.graphicFill;
  }
  Fill graphicFill(Graphic graphicFill){
    return factory.fill(this.color,this.opacity,graphicFill);
  }  
  default void accept(org.geotools.styling.StyleVisitor visitor) {
    visitor.visit(this);
  }
}
```

To help with migration a builder can be created following ``get/set`` naming conventions, with ``build()`` being called before use:

```java
package org.geotools.styling;

public class FillBuilder extends Buildable<Fill> {
  StyleFactory factory;
  Expression color;
  Expression opacity;
  GraphicBuilder graphicFill;
  public FillBuilder(StyleFactory factory){
    this.factory = factory;
  }
  public FillBuilder init(Fill fill){
     this.color = fill.color();
     this.opacity = opacity();
     this.graphic graphicFill = new GraphicBuilder().init(fill.graphicFill);
  }
  public StyleFactory getStyleFactory(){
    return this.factory;
  }
  public FilterFactory getFilterFactory(){
    return this.factory. getFilterFactory();
  }
  public Expression color(){
    return getColor();
  }
  public Fill color(Expression color){
    setColor(color);
    return build();
  }
  public Expression getColor();
  public void setColor(Color color);
  public void setColor(String rgb) {
     setColor( getFilterFactory().literal(rgb) );
  }

  public Expression opacity(){
    return getColor();
  }
  public Fill opacity(Expression opacity){
    setOpacity(opacity);
    return build();
  }
  public Expression setOpacity();
  public void setOpacity(Expression opacity);
  public void setOpacity(float opacity) {
     setOpacity( getFilterFactory().literal(opacity) );
  }

  public Graphic graphicFill(){
    return getGraphic();
  }
  public Fill graphicFill(Graphic graphicFill){
    setGraphicFill(graphicFill);
    return build();
  }
  Graphic getGraphicFill(){
    return this.graphicFill.build();
  }
  setGraphicFill(Graphic graphicFill){
    this.graphicFill.init(graphicFill);
  }
  public void accept(StyleBuilderVisitor visitor) {
    visitor.visit(this);
  }
  public Fill build() {
    return factory.fill(color,opacity,graphicFill.build());
  }
}
```
