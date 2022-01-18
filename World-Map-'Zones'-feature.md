The World Map can now show "zones" (outlined areas).  This is especially useful for showing guard zones in cities, but it can also be used for other area boundaries that don't normally change during the course of play.

To select which sets of zones are shown on your World Map, right-click on the World Map to show the context menu, and look for `Map Zone Options`.  In that sub-menu you will see an entry called `Reload Map Zones` and an additional entry for each set of zones on your system.

You may have sets of zones in files provided specifically by your shard's launcher maintainer.  These are files with names ending in `.zones.json` located in the `ClassicUO\Data\Client` subdirectory.  These files describe shapes to be drawn on your map appropriate to the facet your character is standing in on the shard you play on.

If you don't have any such files on your system, you will simply see `<none>`. 

The entry labeled `Reload Map Zones` will re-scan your system for `.zones.json` files in case you acquire such files and want to add them while ClassicUO is running.

For shard launcher maintainers and the technically inclined, there is a [tool available for creating these files](https://github.com/rsuperior/guardlines-to-polygons) with some documentation.

