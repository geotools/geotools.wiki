# Task: Removal of deprecated WFS and replace with WFS-NG

See also: http://osgeo-org.1560.x6.nabble.com/wfs-ng-vs-wfs-datastore-fight-td5261786.html

## Outstanding issues with WFS-NG that prevent the removal of the deprecated WFS module

* Backwards compatibility checks?

* Naming compatibility issue (GEOT-4883)

  Proposal 1 (Andrea)
   "contribute a little utility wrapping store based on the GeoServer one that does the same thing as RetypingDataStore, but centralized in one place, and optional, only for those that actually need to do GML encoding. A DataUtilities.makeGmlCompatible(DataStore) -> DataStore of sorts."

   Proposal 2 (Mark Prins)
   adding a hint or connection param "use_wfs_legacy_naming"
   making WFSDataStore#createTypeNames() work with the hint while cooking up the names

* count() not using resultType=hits  (GEOT-5222)
   (old WFS did)

* proper exception reporting (GEOT-5134)

## Other (non-blocking issues) WFS-NG

 * GEOT-4914 (Very Minor)
 * GEOT-5246 (Complex Features - unsupported by old WFS module anyway) 
 * GEOT-5132 - encoding spatial filters (WFS 2.0- unsupported by old WFS module anyway)
