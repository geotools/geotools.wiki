* Contact: [etj (Emanuele Tajariol)](https://github.com/etj)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5766>
* TLDR: Add a WMTS CoverageReader to allow Cascading WMTS layers in GeoServer
* Pull request: <https://github.com/geotools/geotools/pull/1651>
* Branch: [squashed](https://github.com/etj/geotools/tree/GEOT-5766-wmts), [not squashed](https://github.com/etj/geotools/tree/wmts/)

# Description

This proposal aims to create a ``CoverageReader`` for remote WMTS layers, in the same way the [WMSCoverageReader](https://github.com/geotools/geotools/blob/master/modules/extension/wms/src/main/java/org/geotools/map/WMSCoverageReader.java) works on remote WMS layers.

When data are requested to the CoverageReader, the logic shall:
- find the TileMatrixSet which does not need reprojection for the current request (if possible)
- locate the proper tiles at the right zoomlevel
- request the tiles to the remote WMTS, 
- mosaic the tiles


References:

* [OGC WMTS specification documents](http://www.opengeospatial.org/standards/wmts)
* design docs
* [geotools-devel email discussion](http://osgeo-org.1560.x6.nabble.com/JIRA-GEOT-5766-Create-a-CoverageReader-for-remote-WMTS-tp5326189p5326285.html)
* [GeoTools change proposal](http://docs.geotools.org/latest/developer/procedures/proposal.html)


# Implementation

*A note about the authors: Implementation has initially been done by Ian Turton, and then continued by Emanuele Tajariol*

The changes for this proposal are split on several modules:

* [ogc/net.opengis.wmtsv1](https://github.com/etj/geotools/tree/wmts_proposal_00/modules/ogc/net.opengis.wmtsv1): new module; contains the XML schema as defined in the [XML GT documentation](http://docs.geotools.org/stable/userguide/library/xml/internal/index.html); includes the schema for GML311;
* [extension/xsd/xsd-wmts](https://github.com/etj/geotools/tree/wmts_proposal_00/modules/extension/xsd/xsd-wmts): new module; contains the XML bindings as defined in the [XML GT documentation](http://docs.geotools.org/stable/userguide/library/xml/internal/index.html);
* [unsupported/wmts](https://github.com/etj/geotools/tree/wmts_proposal_00/modules/unsupported/wmts): new module; contains
   * a human-friendly [WMTSCapabilities model](https://github.com/etj/geotools/tree/wmts/modules/unsupported/wmts/src/main/java/org/geotools/data/wmts/model)
   * logic for tiles handling
   * WMTS client (extends the TileService in the [tile-client](https://github.com/etj/geotools/tree/wmts_proposal_00/modules/unsupported/tile-client) module), 
   * the CoverageReader.

No major changes have be made on the other modules, except for some compatibility issues:
* [extension/xsd/xsd-core](https://github.com/etj/geotools/tree/wmts_proposal_00/modules/extension/xsd/xsd-core): EMF dependency version has been bumped up (note that the artifactId has changed as well);
* [unsupported/tile-client](https://github.com/etj/geotools/tree/wmts_proposal_00/modules/unsupported/tile-client): minor changes (`private` methods made `protected` to allow inheritance)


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

1. Implement missing functionalities (to be discussed)
1. Cleanup code [*IN PROGRESS*]
2. Verify with test case [*IN PROGRESS*]
3. Check requirements for `tile-client` graduation (needs another ticket?)
4. Documentation changes
   * Update the user guide with code example

# API Change

No API change needed for this proposal.

# Other required changes

Since the WMTS cascading in GeoServer needs to be integrated into core modules, the dependant GT modules should not be `unsupported`.

Existing unsupported modules that needs to be moved are:
- unsupported/tile-client

Note that the `wmts` module in the forked repo is under `unsupported/` and should be moved out of there as well.