WIP
* Contact: [etj (Emanuele Tajariol)](https://github.com/etj)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5766>
* TLDR: Add a WMTS CoverageReader to allow Cascading WMTS layers in GeoServer
* Branch: <https://github.com/etj/geotools/tree/wmts/>

# Description

_Take a couple paragraphs to describe the change, motivations and link out to any design documents. It is especially important to highlight any customer requirements or deadlines._
This proposal aims to create a ``CoverageReader`` for remote WMTS layers, in the same way the [WMSCoverageReader](https://github.com/geotools/geotools/blob/master/modules/extension/wms/src/main/java/org/geotools/map/WMSCoverageReader.java) works on remote WMS layers.





```Java
// As a Java Library most proposals will include a code example
```

_We expect proposals to be used to bounce ideas off the community before you have secured budget for the work. This is your chance to ask for a sanity check, confirm the technical approach and see if you forgot anything (such as documentation or QA requirements). Please present this proposal requirement to your management or customer as a way to reduce risk._

References:

* [OGC WMTS specification documents](http://www.opengeospatial.org/standards/wmts)
* design docs
* [geotools-devel email discussion -- not there yet](http://osgeo-org.1560.x6.nabble.com/)
* [GeoTools change proposal](http://docs.geotools.org/latest/developer/procedures/proposal.html)


# Implementation

The changes for this proposal are split on several modules:

* [ogc/net.opengis.wmtsv1|https://github.com/etj/geotools/tree/wmts_proposal_00/modules/ogc/net.opengis.wmtsv1]


* [extension/xsd/xsd-wmts|https://github.com/etj/geotools/tree/wmts_proposal_00/modules/extension/xsd/xsd-wmts]:  emf modeling
* [unsupported/wmts|https://github.com/etj/geotools/tree/wmts_proposal_00/modules/unsupported/wmts]

: Logic for handling the WMTS GetCapabilities; WMTS client

Modified modules:
* [extension/xsd/xsd-core|https://github.com/etj/geotools/tree/wmts_proposal_00/modules/extension/xsd/xsd-core]: Upgrade version of org.eclipse.emf
* [unsupported/tile-client|https://github.com/etj/geotools/tree/wmts_proposal_00/modules/unsupported/tile-client]: minor compat changes 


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

No API change needed for this proposal.

# Other required changes

Since the WMTS cascading in GeoServer needs to be integrated into core modules, the related GT modules should not be ``unsupported``.

Existing unsupported modules that needs to be moved are:
- unsupported/tile-client