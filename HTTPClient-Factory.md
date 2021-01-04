* Contact: [Roar Brænden](https://github.com/roarbra)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-1234>
* TLDR: Use factory to create HTTPClient instance for url access
* Branch: https://github.com/roarbra/geotools/tree/http-creation

# Description

We have some duplication between modules implementing their own HTTPClient interface (in order to switch between java and http commons implementations for better handling of cookies etc...). As these have been developed in isolation they often use a constructor parameter rather than the system wide factory patterns preferred by the GeoTools architecture.

This proposal combines these http client interfaces into a single api, and uses the factory pattern rather than a constructor parameter.

* TestHttpResponse

```Java
HTTPClient client = CommonFactoryFinder.getHttpClientFactory().getClient();
```

References:

* [geotools-devel email discussion](http://osgeo-org.1560.x6.nabble.com/Replacing-Vecmath-td5185578.html)

# Assigned to Release

GeoTools 25 series.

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

1. Setup gt-http module with HTTPClient interface, with gt-http-commons plugin.
2. Migrate gt-wfs
3. Migrate gt-wms
4. Migrate gt-tile
5. Documentation changes
   * API change make a note [upgrading page](http://docs.geotools.org/latest/userguide/welcome/upgrade.html).
   * Update the user guide with gt-http page and code example

# API Change

WMS Extension (interface is method compatible so just change import):

````Java
import org.geotools.ows.wms.MultithreadedHttpClient;

capabilities.getRequest().getGetCapabilities().getGet(), new SimpleHttpClient(), capabilities);
````

After:

```xml
  <dependency>
    <groupId>org.geotools</groupId>
    <artifactId>gt-http</artifactId>
    <version>${project.version}</version>
  </dependency>
```

````Java
import org.geotools.http.MultithreadedHttpClient;

capabilities.getRequest().getGetCapabilities().getGet(), CommonFactoryFinder.getHttpClientFactory().getClient(), capabilities);
````