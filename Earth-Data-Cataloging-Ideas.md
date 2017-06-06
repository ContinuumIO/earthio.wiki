This page is a collection of notes from a team meeting on June 5 regarding data cataloging for Earth science data.  

Here data cataloging includes:
 * A system of tracking metadata and URLs for data
 * Downloading files with metadata where possible and keeping track of units and other conversion-related metadata
 * Allowing the operations above to be specified in a declarative yaml syntax
 * Filter operations may be part of the yaml spec mentioned above

The rest of the notes are kind of free form from the meeting. Let me (Peter S) know if you have any questions.

Trying to build standards for getting data:
 * no good standards
 * standards where open geospatial consortium like waterml2 whiich is kind of standard web services but around SOAP and XML - TOO HEAVY no one uses - kills servers being heavy
 * you must build scrapers or plugins - messy
 * ontology problem: what does "temperature" mean - avg, daily, what is dailying meaning - 5 am to 5 am on a time zone?  Several related problems:
   * discoverability - where is it, who has it, how to get it - you must know in advance
   * Once you know where it is, then how to get it to reasonable Python data structure - `ulmo` attempts to do this kind of thing
   * Once data is in a dataframe or other structure, how do you know the units and are you going to transform into a common ontology

Parts:
 * Translators
 * TCEQ - 4000 params in their db.  EPA 20k variables.  Common vocabulary for all of those

Typical analysis:
 * 10 such variables

Quest:
 * Can download 20k variables
 * But only maps 10 of them to ontology - here ontology refers to how scientists talk about data

Quest:
 * Go get the data
 * Save the metadata somewhat so we can know units, provenance, with enough info for further processing

Quest:
 * Built for internal project

Quest:
 * API reference notes:
   * get_settings, update_settings -> where to save on your desktop the data
   * everything now is "download first" logic (not opendap or remote access at this point, but okay to add that)
 * 10 Python files in the /api folder:
   * Features.py -> no one likes the name but was only name they agreed on.  Features is a unique identifier that is possibly assoc. with a place, such as a lake, road network or other spatial entity generally.  Feature has a geometry type or a null geometr
   * 3 types of features:
     * Geo-discrete - geo data at a polygon, line or point
     * Geo-seamless - geo data from a request with bounding box where server returns data for bounding box
     * Geotypical: not connected to a specific location (null), such as "hot desert" or "jungle"
   * Datasets: a dataset has to be at a feature ^^
   * Parameters.py:  e.g. temperature, salinity, etc at a "feature"
 * Queryability is variable between agencies' web services:
   * USGS is pretty good....others not as much...E.g. NOAA data service where you don't know your actual parameters until you download a file that may have it
 * get_features is a func that scrapes service for metadata that may help related to ^^
 * So that later, after calliing get_features, you don't have to scape metadata again

```
quest.api.get_services()
```

 * returns identifiers of dif't services, e.g. `svc://nasa:srtm-3-arc-second`
 * see the services package: *_service.py
 * base class: base.py - abc methods
   * Some stuff to clean every service + some stuff you have to write specific to a service
   * See the nasa.py
```
quest.api.get_providers()
```
 * returns list of
```
  ['nasa', 'ncdc', ....]
```
 * expand=True -> gives meta about each provider (by way of register function and ge et services func for that provider, then short name and other meta)
 * If adding new service:
   * Override the base.py abc class, give provider short name and meta, place your new module in services directory

Each item in that ^^ list may have 1 or more services

Call `quest.api.get_features` on one of those services as an arg:

 * Downloads all features' metadata (logging is messed up)
 * One-time thing as described above
 * Merging into geo dataframe - geopandas - just for bbox searches
 * Getting rid of geopandas -> move to xarray
 * Keywords: `as_dataframe=True` and filters= something bbox relatd

Components of base class meta for a new service:
 * Services
 * Filters
 * IO
 * Implement a download function so you know how to get it: `_download`
 * Implement a `_get_features`
 * Other funcs as well likely need to be written

Every time something common in services:
 * Move that common stuff to `base.py` base abc class

WebServicesBase is the base class
 * `_get_features` -> returns a dataframe of expected columns
  * Those must-have columns are at the top of `base.py`
  * The `.index` of that dataframe is the spatial object identifier
 * `_get_services` -> lists services where one can be passed to _get_features
  * Should check to see if metadata is old, but that check may or may not be in place
 * `_get_parameters` -> should list available parameters for each feature but can be static list.
 * `.download` -> can take some query params specific to a service, such as start/end date for USGS
   * Colleague is looking at `param` for download options

They have some less experienced plugin writers:
 * Geo conversions were tricky for some, so it makes shapely geometries automatically

`quest.api.get_collections`:
 * Returns local folders mapped to collections

We want balance between:
 * Maintain metadata with quest
 * But the collection folder makes sense in standalone way

We have a download function in api/datasets.py that will download all things by bypassing much of the logic described above (functional simple instead of clas)

`datasets.py`: `stage_for_download()` -> staging to return empty dataset handles

Pseudo code of current usage:
```
features = get_features()
quest.api.add_feature([features.loc[service_name], 'mytest')
```
```
quest.api.apply_filter_options('ts-resample')
```
The above code returns a dict of properties of a filter

```
quest.api.apply_filter_options('ts-resample', dataset=d,
                               options={'method': 'sum', 'period': 'weekly'})
```
 * The code above returns `{'datasets': 'identifer...', features: [list of some of them]}`
 * `file_path` returned has a bug: missing the extension .h5

io subpackage:
 * `raster_gdal`
 * `timeseries_hdf5`


yaml spec:
 * to stick data on server that is single file datasets or sets of files at a location, then we have simple way of making that via yaml
 * high level structure:
  * name
  * metadata
  * services
 * yaml spec can allow your local collections to be served

Open geospatial consortium has an idea like ^^ but OGC spec is too complicated to get off the ground (still on old SOAP and specs attempt to handle everything and don't do well with it)

Dharhas wrote Quest and refactored and Scott is on it too

Quest will continue to live for a while

Do we want to continue the filter logic?
 * Are they too specific for the `earthio`?
 * Some take one arg, some take several specific ones, eg. rain and elevation
 * How to specify what a filter needs in those extra args, e.g. a specific one like elevation model.
 * My comment: See elm's `xarray` passing in `Pipeline` there

Units are major issue:
 * May be in a separate `README` from the real data
 * May be in something like inches * 0.001 for old fortran old style



















