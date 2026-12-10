# STAC vs. THREDDS Catalogs: A Comparison for Adding STAC Support to Hyrax

*Prepared 2026-12-09. Covers STAC 1.1.0 (core) and STAC API 1.0.0, both adopted as OGC
Community Standards in 2025 (OGC 25-004 and 25-005), and the THREDDS Client
Catalog spec (InvCatalog 1.0.x namespace) as implemented by TDS and by Hyrax's OLFS.*

---

## 1. Summary

THREDDS and STAC solve the same basic problem: they publish a browsable,
machine-readable hierarchy of datasets with enough metadata for a client to find
and fetch the data. They differ in ways that matter a lot for Hyrax:

| # | Difference | Why it matters for Hyrax |
|---|------------|--------------------------|
| 1 | **STAC Items require spatial and temporal metadata** (`geometry`/`bbox`, `datetime` or `start_datetime`/`end_datetime`). A THREDDS `dataset` needs only a name. | Hyrax's catalogs are built from the BES `showNode` response, which has only name, size, last-modified time and `isData`. **STAC needs per-granule metadata that Hyrax doesn't collect today.** This is the largest new cost. |
| 2 | **JSON/GeoJSON, one document per object** vs. **XML, many datasets nested in one document**. | The current XSLT pipeline (`node_catalog.xsl`) can't be reused as-is. STAC needs a Java object model and a JSON serializer. |
| 3 | **Services vs. assets.** THREDDS lists *services* (OPeNDAP, HTTPServer, WCS…) once and has each dataset point to them. STAC gives each Item a set of *assets*: direct `href`s with a media type and roles. STAC core has no service concept. | DAP is a service, not a file. Hyrax needs a convention for exposing DAP2/DAP4 endpoints, DMR, DMR++ and format conversions (nc4, GeoTIFF, CovJSON) as assets and links. A small "OPeNDAP" STAC extension may be worth proposing. |
| 4 | **No metadata inheritance in STAC.** Items must stand alone. | Hyrax's `InheritedMetadataManager` behavior has to be denormalized into each Item, or moved to Collection-level `summaries`/`item_assets`. |
| 5 | **Static catalogs vs. STAC API.** STAC has a static form (linked JSON files) and a dynamic API built on OGC API – Features that adds paging and search. THREDDS has neither paging nor search. | A static-style STAC tree is a close analog to today's THREDDS support. Cross-collection `/search` needs a spatial/temporal index, which Hyrax doesn't have. Plan this in phases. |
| 6 | **Ecosystem gravity.** STAC is now the main catalog standard in cloud-native geospatial work (pystac, pystac-client, STAC Browser, odc-stac/stackstac, CMR-STAC at NASA). THREDDS is mostly used by TDS, Hyrax and a few Python/Java clients. | STAC support gives Hyrax holdings to a much larger set of clients. STAC's validators and test tooling also make conformance easy to check. |

**Recommendation:** Build it in three phases:

1. Dynamic, read-only STAC Catalog/Collection/Item JSON generated from the BES
   tree, alongside the existing `catalog.xml`.
2. The browse-only parts of STAC API (landing page, `/collections`,
   `/collections/{id}/items` with paging).
3. Cross-collection `/search`, only if there's a real need, and preferably
   handed off to an external index (pgSTAC + stac-fastapi or similar) that
   Hyrax feeds.

Settle early how per-granule spatial and temporal extents will be obtained and
cached (Section 4.2). That decision drives the rest of the design.

---

## 2. Background

### 2.1 THREDDS catalogs

- Developed by Unidata for the THREDDS Data Server (TDS). XML, with namespace
  `http://www.unidata.ucar.edu/namespaces/thredds/InvCatalog/v1.0`.
- Core elements:
  - `catalog`: root element.
  - `service`: name, `serviceType`, base URL. Can be `Compound`.
  - `dataset`: can be nested and can be a container.
  - `access`: `serviceName` + `urlPath`.
  - `catalogRef`: an XLink to another catalog.
  - `metadata`: can be `inherited="true"`.
  - Server-side configuration elements (`datasetScan`, `featureCollection`, `filter`, `namer`, …) are used by the server and are not part of the client catalog.
- The *ThreddsMetadata* group is all optional: `geospatialCoverage`,
  `timeCoverage`, `variables`, `dataType`, `dataFormat`, `dataSize`, `date`,
  `creator`, `publisher`, `documentation`, `keyword`, `authority`, …
- No search API. Discovery is by walking the catalog tree. Server-side
  "metadata services" like ncISO are separate.
- **In Hyrax:**
  - `BESThreddsDispatchHandler` answers any `…/catalog.xml` request. It calls
    `BesApi.getBesNode()` (cached by `NodeCache`) and transforms the BES
    `showNode` XML with `resources/hyrax/xsl/node_catalog.xsl`.
  - It merges in inherited metadata and services from `InheritedMetadataManager`.
  - Static, hand-written THREDDS catalogs are served by
    `opendap.threddsHandler.*` (`StaticCatalogDispatch`, `Catalog`,
    `CatalogManager`, `DatasetScan`, …), configured via `ThreddsService` in
    `olfs.xml`.
  - Each data item gets two services: `dap` (OPeNDAP) and, when
    `AllowDirectDataSourceAccess` is set, `file` (HTTPServer).

### 2.2 STAC (SpatioTemporal Asset Catalog)

- Community spec, now also an OGC Community Standard. JSON; Items are GeoJSON
  Features.
- **Core (static) spec** has three object types, each a separate JSON document:
  - **Catalog:** `id`, `description`, `links`. A navigational grouping.
  - **Collection:** a Catalog plus `license`, `extent` (spatial bbox[es] +
    temporal interval[s]), `providers`, `keywords`, `summaries`, `item_assets`,
    and Collection-level `assets`.
  - **Item:** a GeoJSON Feature with `id`, `geometry`, `bbox`, `properties`
    (must include `datetime`, or `null` plus `start_datetime`/`end_datetime`),
    `links`, `assets`, `collection`.
- **Links** carry the hierarchy: `self`, `root`, `parent`, `child`, `item`,
  `collection`, plus IANA relations (`license`, `describedby`, `alternate`, …).
- **Assets** are the data and metadata files themselves: `href`, `type` (media
  type), `roles` (`data`, `metadata`, `thumbnail`, `overview`, …), `title`, and
  any fields from extensions.
- **Extensions** are versioned separately and declared by schema URL in
  `stac_extensions`. The most relevant ones for Hyrax:
  - **datacube**: `cube:dimensions` and `cube:variables`. A natural fit for
    NetCDF/HDF/DMR content.
  - **projection**
  - **file**: size and checksum.
  - **timestamps**
  - **scientific**: DOI and citation.
  - **authentication**
  - **xarray-assets**
  - **version**
  - **processing**
- STAC 1.1.0 changes:
  - A common `bands` field replaces `eo:bands` and `raster:bands`.
  - `item_assets` moved into core.
  - Links can carry `method`, `headers` and `body`.
- **STAC API 1.0.0** is built on OGC API – Features. Conformance classes:
  - *Core*: the landing page is a Catalog.
  - *Collections* and *Features*: `/collections`, `/collections/{id}/items`
    with paging.
  - *Item Search*: `/search` with `bbox`, `datetime`, `intersects`, `ids`,
    `collections`, `limit`.
  - API extensions: Filter (CQL2), Sort, Fields, Query, Transaction,
    Aggregation, Free-text, and others.

---

## 3. Concept mapping

| Concept | THREDDS | STAC | Notes for Hyrax |
|---|---|---|---|
| Container | `catalog` / nested `dataset` / `catalogRef` | `Catalog` or `Collection` | A BES node (directory) maps to a Catalog. A directory of homogeneous granules (one product) is better as a Collection. Hyrax will need a rule or configuration to decide which. |
| Leaf | `dataset` with `access` | `Item` | One BES data item (`isData='true'`) maps to one Item. |
| Data access | `service` + `access@urlPath` | `assets[*].href` (+ `type`, `roles`) | Expand each service into one asset per useful Hyrax response (Section 5). |
| Service definition | `service` (OPeNDAP, HTTPServer, WCS, WMS…) | None in core. Approximated with assets, links, or an extension | This is the biggest conceptual gap. See Section 4.4. |
| Hierarchy encoding | Nesting in one XML doc, plus `catalogRef` across docs | `links` with `rel` = child/item/parent/root/self, one doc per object | More HTTP requests per traversal. Matters for latency and caching. |
| Spatial coverage | `geospatialCoverage` (optional) | Item `geometry`/`bbox` **required** (geometry may be `null`, but then `bbox` must be absent); Collection `extent.spatial` **required** | See Section 4.2. |
| Temporal coverage | `timeCoverage` (optional) | Item `datetime` **required** (or the start/end pair); Collection `extent.temporal` **required** | Can't use file mtime: STAC `datetime` is the acquisition/nominal time of the data. |
| Modification time | `date type="modified"` | `updated` (common metadata) | Map directly from `showNode@lastModified`, including the time-zone normalization `node_catalog.xsl` already does. |
| Size | `dataSize` | `file:size` on the asset | Direct. |
| Variables | `variables` | `cube:variables` (datacube extension) | Derived from the DMR. |
| Format | `dataFormat` | Asset `type` (media type) | Hyrax already has media types in `opendap.http.mediaTypes.*`. |
| Inheritance | `metadata inherited="true"` | None. Collection `summaries`, `item_assets`; Items self-contained | Denormalize. |
| Licensing / provenance | `rights`, `publisher`, `creator` (optional) | Collection `license` **required**, `providers` | Needs new configuration. Hyrax has no license field today. |
| Identity | `ID`, `urlPath` | `id` (unique within its Collection), `self` href | Use a path-derived id. Consider stable ids that survive URL changes. |
| Search | None | STAC API `/search` | Needs an index (Section 4.6). |
| Paging | None (whole directory in one doc) | API: `next`/`prev` links. Static: none | Large directories (10⁴–10⁶ files) are a problem for both. STAC API paging is the fix. |
| Media type | `application/xml` / `text/xml` | `application/json`; Items `application/geo+json` | |
| Browser UI | Hyrax `contents.html`, TDS HTML | STAC Browser (Vue SPA) can point at any STAC root | STAC Browser could be shipped or linked from Hyrax at no cost. |

---

## 4. Differences that drive implementation effort

### 4.1 Encoding and pipeline: XML/XSLT → JSON

Today the THREDDS path is entirely XML: BES `showNode` (XML) → JDOM →
`node_catalog.xsl` (XSLT 2.0, Saxon) → THREDDS XML. Inherited metadata is spliced
in with JDOM.

XSLT 3.0 can emit JSON, but STAC output has properties that make Java a better
choice:

- conditional required fields
- arrays of links
- extension-dependent properties
- a schema that clients validate strictly

**Recommended:** Write a small Java model (Catalog/Collection/Item/Link/Asset)
serialized with Jackson or Gson, filled from the same `showNode` `Document`.
The existing XSL holds non-trivial path-building logic (`bes:path_concat`,
`besPrefix` handling). Port that logic carefully, and pull it into a shared
utility so the THREDDS and STAC outputs can't disagree about URLs.

### 4.2 Required spatiotemporal metadata (the critical gap)

A valid STAC Item needs a `datetime` (or start/end) and, in practice, a
`bbox`/`geometry`. A Collection needs `extent`. Hyrax's catalog source data has
neither, and a THREDDS catalog never needed them.

Where Hyrax could get them:

1. **From the data, via the BES**:
   - Read the DMR (or DMR++) and pull CF/ACDD attributes: `geospatial_lat_min/max`,
     `geospatial_lon_min/max`, `time_coverage_start/end`.
   - Failing that, read the coordinate variables: lat/lon min/max, and the time
     axis decoded with its CF `units`.
   - This costs one metadata request per granule. Over a directory of 10,000
     files, it can't run inline on every catalog request.
   - If DMR++ files are present (common in NGAP/cloud deployments), it's a cheap
     read with no data file I/O.
   - A new BES command or function that returns a compact "spatiotemporal
     summary" for a granule would keep the OLFS side simple. It would also be
     useful to the JSON-LD and site-map features.
2. **From configuration**: Collection-level extents and properties set in
   `olfs.xml` or a sidecar file, like THREDDS inherited metadata. This works
   well for Collections. For Items it only covers the "every granule is global"
   case.
3. **From file names**: Many archives encode time in names, much as THREDDS
   `Namer`/`timeCoverage` regexes do. A configurable regex → `datetime` rule is
   cheap and reliable for well-organized archives.
4. **From an external catalog**: In NGAP, CMR already holds this metadata and
   CMR-STAC already exposes it (Section 4.10).
5. **Degenerate fallback**: `geometry: null` (omit `bbox`) is valid. `datetime`
   is required, but `null` is allowed when `start_datetime`/`end_datetime` are
   given. Using file mtime as `datetime` is technically valid but semantically
   wrong; avoid it except as a flagged last resort.

**Caching is mandatory.** Today `NodeCache` caches `showNode` responses
(`maxEntries`, `refreshInterval`). STAC needs a parallel per-granule cache of
extracted metadata, keyed by path + `lastModified`, and probably persistent
(disk or Redis) so a restart doesn't trigger a full re-scan. Collection
`extent` and `summaries` are aggregates over all Items. Compute them
incrementally or on a schedule, not per request.

### 4.3 Document granularity and hierarchy

- A THREDDS catalog for a directory is **one** document: every file is a nested
  `dataset`, and only subdirectories are `catalogRef`s.
- In STAC, the directory's Catalog/Collection contains **links** to separate
  Item documents. A client walking 1,000 files makes 1,000+ requests unless it
  uses the API's `/items` endpoint, which returns a FeatureCollection page of
  full Items.
- So the `/items` (OGC API – Features) endpoint is worth implementing early,
  even without search. It turns a directory listing into a paged
  FeatureCollection, the closest STAC analog to today's single `catalog.xml`.
- Every object needs `self`, `root` and `parent` links, so generation code needs
  the public base URL. Hyrax already deals with proxies (`ReqInfo` handles
  `X-Forwarded-Proto/Port`), and NGAP deployments sit behind load balancers.
  Wrong `self` and `root` links are the most common STAC validation failure.
  Static catalogs should use relative links where possible. STAC API responses
  should use absolute ones.

### 4.4 Services vs. assets: how to expose DAP

THREDDS separates *what* (dataset) from *how* (service). Hyrax currently
advertises `OPeNDAP` and `HTTPServer` services. STAC core assumes an asset is a
fetchable file.

Hyrax will want to offer several assets per granule:

| Asset key (suggested) | href | type | roles |
|---|---|---|---|
| `data` (only if `AllowDirectDataSourceAccess`) | original file URL (`.file` or raw) | e.g. `application/x-netcdf`, `application/x-hdf5` | `["data"]` |
| `dap4` | DAP4 dataset URL (the `.dap` response) | `application/vnd.opendap.dap4.data` | `["data"]` |
| `dmr` | `…/granule.dmr` | `application/vnd.opendap.dap4.dataset-metadata+xml` | `["metadata"]` |
| `dmrpp` (if present) | `…/granule.dmrpp` | `application/vnd.opendap.dap4.dmrpp+xml` | `["metadata", "index"]` (role not standardized) |
| `netcdf4` | `…/granule.dap.nc4` | `application/x-netcdf;version=4` (pick one consistently) | `["data"]` |
| `html` | `…/granule.dmr.html` (Data Request Form) | `text/html` | link `rel: "alternate"` rather than asset |

Issues to decide:

- **Constraint expressions and subsetting.** A DAP URL is a service endpoint
  that takes `dap4.ce`. STAC can't describe that parameter space. Options:
  - Treat the bare DAP endpoint as the asset and document the CE convention.
  - Add a `rel: "service"`-style link.
  - **Propose a small community extension** (e.g., `opendap:` prefix) giving
    the DAP protocol version, the CE parameter name, and the response
    suffixes. That would let pystac/xarray tooling open Hyrax assets directly.
    No such extension exists today, so OPeNDAP is well placed to define it.
- **Asset keys should be stable across a Collection**, and declared in the
  Collection's `item_assets` so clients know what to expect.
- **Client expectations.** Most STAC tooling (odc-stac, stackstac, GDAL) expects
  COG/Zarr/NetCDF files. For xarray users the most useful asset is a URL that
  `xarray.open_dataset(..., engine="netcdf4"/"pydap")` accepts. The
  `xarray-assets` extension (`xarray:open_kwargs`) can say how to open the DAP
  endpoint.
- **Media types.** Reuse the strings in `src/opendap/http/mediaTypes/*`. Be
  aware that STAC clients key behavior on `type`, and the vendor DAP types will
  be unknown to them.

### 4.5 Metadata inheritance

THREDDS `metadata inherited="true"` lets a parent supply metadata to all of
its children. Hyrax uses this through `InheritedMetadataManager` to inject
metadata and services into dynamically generated catalogs.

STAC has no inheritance. Each Item must be complete. The Collection can carry:

- `summaries`: value ranges and sets across Items
- `item_assets`: asset templates
- `providers`, `license`, `keywords`

Implementation consequences:

- Configuration that today attaches metadata to a THREDDS catalog subtree
  should map to "Collection definitions" that apply to a BES path prefix.
- Any field a client needs at Item level (e.g. `proj:code`, platform) has to be
  copied into every Item.

### 4.6 Search and indexing

- THREDDS: none. TDS points users to external tools.
- STAC static: none. Clients crawl.
- STAC API `/search`: spatial/temporal/property filtering across Collections.
  This needs an index. Hyrax has none. The BES catalog is a file-system walk.

Options, in order of effort:

1. **No search.** Static-style JSON plus the `/collections/{id}/items` paging
   endpoint (OGC API – Features *Core* + *Collections*, not *Item Search*). This
   conforms if only those conformance classes are declared. Filtering within a
   collection on `bbox`/`datetime` is part of OGC API – Features Part 1. It can
   be done with a linear scan backed by the metadata cache in Section 4.2.
   That's acceptable for modest collections.
2. **Feed an external STAC API.** Hyrax emits Items, and a separate service
   (pgSTAC + stac-fastapi, stac-server/OpenSearch, or CMR) indexes them. This is
   how the TDS ecosystem handles it via TDS2STAC. It keeps Hyrax stateless and
   puts search where it's already solved. Hyrax would need either an export
   tool (walk the tree and write Item JSON) or Transaction-extension POSTs.
3. **Embedded index** inside OLFS or the BES: SQLite/SpatiaLite, PostGIS, or
   Lucene. Most self-contained, but this is new infrastructure Hyrax doesn't
   have.

### 4.7 Scale and paging

THREDDS catalogs for big directories are just big documents, and Hyrax already
streams them. A STAC static Catalog with 100k `item` links is valid but
unpleasant. STAC API paging fixes this:

- Returns `next` links (token- or offset-based).
- BES `showNode` returns the entire directory, so paging in OLFS means slicing a
  cached listing.
- A token based on name plus `lastModified` stays stable under concurrent
  changes better than an offset does.

Consider a configurable threshold above which a directory is exposed only via
`/items` paging, not inline `item` links.

### 4.8 Granule-per-file vs. datacube

STAC was designed around scenes (one image = one Item). Much Hyrax-served data
is model output or L3/L4 gridded time series, where:

- **One file = one time step:** Item-per-file works well. Each Item has a
  `datetime` and global or regional bbox.
- **One file = whole time series**, or an **NcML aggregation**: the logical
  dataset spans files. Model it as a Collection with a Collection-level asset
  (the aggregation's DAP URL) and `cube:dimensions`/`cube:variables`, or as
  one Item with `start_datetime`/`end_datetime`.

Hyrax's NcML aggregations and DMR++ "joinExisting" aggregations are virtual
datasets with no file in the BES tree. They need an explicit mapping rule. The
datacube extension maps cleanly from a DMR: dimensions → `cube:dimensions`,
variables → `cube:variables`, with units and descriptions from attributes.

### 4.9 Authentication

THREDDS has no auth model in the catalog. TDS and Hyrax handle auth at the
HTTP layer. STAC can *describe* auth requirements with the authentication
extension (`auth:schemes`, `auth:refs` on assets and links), e.g. OAuth2/OIDC
for Earthdata Login. Hyrax in NGAP should describe EDL in the catalog. Catalog
documents themselves should usually be public even when assets aren't. Check
that OLFS's auth filters can be set up that way for the new endpoints.

### 4.10 NASA / NGAP context

- NASA's CMR already publishes all Earthdata collections and granules through
  **CMR-STAC**, and CMR granule records already include OPeNDAP `RelatedUrls`
  for Hyrax-in-the-cloud services.
- For NGAP deployments, Hyrax may not need to *be* the STAC catalog. Making
  sure CMR-STAC Items carry well-typed Hyrax/DAP assets or links could give more
  value, and the DAP-extension proposal in Section 4.4 would help there too.
- Hyrax-generated STAC matters most for **non-NASA, file-system-backed
  deployments**, where no external catalog exists. Those are the deployments
  where THREDDS catalogs are used today.

### 4.11 URL design and coexistence

Today `…/catalog.xml` → THREDDS, `…/contents.html` → HTML (DirectoryDispatchHandler).
Options:

- **Path-parallel:** `…/catalog.json` (Catalog/Collection) and
  `…/<granule>.stac.json` or `…/<granule>.item.json` (Item). Fits the existing
  `DispatchHandler` pattern: a new `BESStacDispatchHandler`, registered
  alongside `BESThreddsDispatchHandler` in `DispatchServlet` (~line 287), using
  the same `requestCanBeHandled` suffix test. Simple, cacheable, mirrors static
  STAC conventions.
- **API prefix:** `/opendap/stac/` landing page, `/stac/collections`,
  `/stac/collections/{id}/items`, `/stac/search`. Required for STAC API
  conformance. Collection ids then need a mapping from BES paths (path
  separators in ids are allowed but awkward in URLs; URL-encode them or use a
  configured id).

Both can coexist: the static-style per-node documents for crawlers and
STAC Browser, and the API prefix for paging and search.

### 4.12 Validation, tooling and testing

STAC has strong conformance tooling, which THREDDS lacks:

- `stac-validator` / `pystac.validate()`: JSON Schema per object and per
  extension.
- `stac-api-validator`: API conformance classes.
- STAC Browser: visual check, and a candidate replacement or companion for
  `contents.html`.
- pystac-client, odc-stac, intake/xpystac: real-client smoke tests.

Add these to the regression tests, e.g. by running `stac-validator` against a
test Hyrax. The current THREDDS output has had compatibility bugs with
netCDF-Java; see the timezone "BUG PATCH" comment in `node_catalog.xsl`. With
STAC, schema validation in CI catches that class of problem early.

### 4.13 Spec stability

- STAC core 1.1.0 and API 1.0.0 are stable and OGC-adopted. STAC uses SemVer,
  so breaking changes would require 2.0.
- **Extensions version on their own.** Pin the schema URLs you emit in
  `stac_extensions` and treat bumping them as a deliberate change.
- The THREDDS client-catalog format has been effectively frozen for years.
  Maintaining both outputs is low-risk on the THREDDS side.

---

## 5. Example: a Hyrax granule as a STAC Item

Illustrative. Values like bbox and datetime would come from the metadata step
in Section 4.2.

```json
{
  "type": "Feature",
  "stac_version": "1.1.0",
  "stac_extensions": [
    "https://stac-extensions.github.io/datacube/v2.2.0/schema.json",
    "https://stac-extensions.github.io/file/v2.1.0/schema.json"
  ],
  "id": "data/sst/2026/sst_20260101.nc",
  "collection": "data-sst",
  "geometry": { "type": "Polygon",
    "coordinates": [[[-180,-90],[180,-90],[180,90],[-180,90],[-180,-90]]] },
  "bbox": [-180, -90, 180, 90],
  "properties": {
    "datetime": "2026-01-01T00:00:00Z",
    "updated": "2026-01-02T03:14:07Z",
    "cube:dimensions": {
      "time": { "type": "temporal", "extent": ["2026-01-01T00:00:00Z","2026-01-01T00:00:00Z"] },
      "lat":  { "type": "spatial", "axis": "y", "extent": [-90, 90] },
      "lon":  { "type": "spatial", "axis": "x", "extent": [-180, 180] }
    },
    "cube:variables": {
      "sst": { "type": "data", "dimensions": ["time","lat","lon"], "unit": "K" }
    }
  },
  "links": [
    { "rel": "self",       "href": "https://host/opendap/data/sst/2026/sst_20260101.nc.stac.json" },
    { "rel": "parent",     "href": "https://host/opendap/data/sst/2026/catalog.json" },
    { "rel": "collection", "href": "https://host/opendap/data/sst/collection.json" },
    { "rel": "root",       "href": "https://host/opendap/catalog.json" },
    { "rel": "alternate",  "href": "https://host/opendap/data/sst/2026/sst_20260101.nc.dmr.html", "type": "text/html" }
  ],
  "assets": {
    "dap4":    { "href": "https://host/opendap/data/sst/2026/sst_20260101.nc",
                 "type": "application/vnd.opendap.dap4.data", "roles": ["data"],
                 "title": "OPeNDAP DAP4 endpoint (supports dap4.ce subsetting)" },
    "dmr":     { "href": "https://host/opendap/data/sst/2026/sst_20260101.nc.dmr",
                 "type": "application/vnd.opendap.dap4.dataset-metadata+xml", "roles": ["metadata"] },
    "netcdf4": { "href": "https://host/opendap/data/sst/2026/sst_20260101.nc.dap.nc4",
                 "type": "application/x-netcdf", "roles": ["data"] },
    "data":    { "href": "https://host/opendap/data/sst/2026/sst_20260101.nc.file",
                 "type": "application/x-netcdf", "roles": ["data"], "file:size": 48213337 }
  }
}
```

The same granule in today's THREDDS output (from `node_catalog.xsl`) is:

```xml
<thredds:dataset name="sst_20260101.nc" ID="/opendap/data/sst/2026/sst_20260101.nc">
  <thredds:dataSize units="bytes">48213337</thredds:dataSize>
  <thredds:date type="modified">2026-01-02T03:14:07Z</thredds:date>
  <thredds:access serviceName="dap" urlPath="/data/sst/2026/sst_20260101.nc"/>
</thredds:dataset>
```

That shows the gap. Only `id`, `updated`, `file:size` and the asset URLs can be
built from what Hyrax has today.

---

## 6. Where the work lands in OLFS (and BES)

| Area | Existing code | STAC work |
|---|---|---|
| Request dispatch | `DispatchServlet` registers `BESThreddsDispatchHandler`; `requestCanBeHandled` matches `catalog.xml` | New `BESStacDispatchHandler` (static-style docs) and a `StacApiServlet` or handler (API prefix). Gated by the same `noDynamicNavigation` switch. |
| Directory listing | `BesApi.getBesNode()` + `NodeCache` | Reuse as is. Add slicing for paging. |
| Transformation | `node_catalog.xsl` (XSLT → XML) | Java model + Jackson. Move the URL/path logic into a shared helper. |
| Per-granule metadata | None (only `showNode` attributes) | **New:** BES-side summary command (DMR/DMR++ → bbox, time range, variables), OLFS metadata cache, filename-regex rules. |
| Inherited metadata | `InheritedMetadataManager`, static THREDDS catalogs | "Collection definition" configuration: path prefix → id, title, license, providers, extents, `item_assets`, Item defaults. |
| Media types | `opendap.http.mediaTypes.*` | Reuse for asset `type`. Add `application/geo+json` and `application/json` responders. |
| Public URLs | `ReqInfo` (X-Forwarded-*), `getServiceLocalId()` | Absolute `self`/`root` link generation; needs a configured public base URL for NGAP. |
| Configuration | `olfs.xml` `ThreddsService` | New `StacService` element: enable, id/Collection rules, cache settings, paging limits, extension choices. |
| Discovery | SiteMap, JSON-LD in `contents.html`, `robots.txt` | Link to the STAC root from the landing page and `contents.html` (`rel="alternate"`). Optionally point STAC Browser at it. |
| Tests | Existing regression tests | `stac-validator` / `stac-api-validator` runs against a test server. |

---

## 7. Suggested phased plan

1. **Phase 0: Decisions** (see open questions below). Pick the Catalog vs.
   Collection rule, the asset set, and the per-granule metadata strategy.
2. **Phase 1: Static-style dynamic STAC.**
   - `catalog.json` per BES node and an Item per data granule, with links and
     assets.
   - Metadata from configuration + filename rules + optional DMR extraction,
     cached.
   - Validate with `stac-validator`; browse with STAC Browser.
3. **Phase 2: STAC API browse.**
   - Landing page, `/conformance`, `/collections`, `/collections/{id}`,
     `/collections/{id}/items` with paging.
   - Simple `bbox`/`datetime` filtering over the cache.
4. **Phase 3: Search (only if needed).**
   - Either an export/ingest path into an external STAC API (pgSTAC +
     stac-fastapi), or an embedded index.
   - Add CQL2 Filter if users ask for it.
5. **In parallel: propose an OPeNDAP/DAP STAC extension** and work with the
   CMR-STAC team so NASA's catalog advertises Hyrax endpoints the same way.

---

## 8. Open questions

1. Which BES nodes become Collections and which become plain Catalogs? Should it
   be automatic (homogeneous leaves), configured, or both? (A proposed design is
   in Section 8.1. It is not yet decided.)
2. Is per-granule DMR extraction affordable for the deployments you care about?
   Should the BES grow a dedicated "STAC summary" command? (A proposed design is
   in Section 8.2. It is not yet decided.)
3. Which asset should be the "primary" `data` asset: the DAP4 endpoint or the
   source file? This depends on whether `AllowDirectDataSourceAccess` is
   commonly enabled.
4. How should NcML/DMR++ aggregations and other virtual datasets appear?
5. Is search a requirement, or is browse-plus-paging enough for Hyrax's users?
6. For NGAP, should Hyrax emit STAC at all, or focus on enriching CMR-STAC?
7. Should STAC eventually replace the HTML `contents.html` navigation, using
   STAC Browser as the UI?

### 8.1 Proposed design for question 1: Collections, Catalogs and nested trees

*Status: proposal for discussion. Question 1 stays open.*

**Goal:** A directory of homogeneous data files should be a Collection. That
should also work for trees that hold only directories for several levels before
the data files appear, such as `/<year>/<month>/<file>`. In those trees, the
path below the Collection root should identify the file.

#### Nested trees in STAC

STAC supports this layout. A Collection can contain child Catalogs, which can
contain more Catalogs, down to the Items. The STAC best-practices docs suggest
sub-catalogs for date-partitioned archives. For example:

```
/data/sst/              ← Collection "sst-daily"
  2026/                 ← Catalog (child of the Collection)
    01/                 ← Catalog
      sst_20260101.nc   ← Item
```

- **`/data/sst/`** becomes the Collection. It holds the extent, license,
  `item_assets` and `summaries`.
- **The year and month directories** become plain Catalogs, used only for
  navigation through `child` links.
- **Each Item** has `"collection": "sst-daily"` and a `collection` link that
  points up past the Catalogs to `/data/sst/`. Its `parent` link points to the
  month Catalog. STAC lets these two differ.
- **The STAC API endpoint `/collections/sst-daily/items`** flattens the whole
  subtree into one paged list, so API clients never see the year and month
  levels. Static crawlers and STAC Browser walk the tree instead. Building that
  list means walking every directory under the Collection root with `showNode`,
  so the flattened listing needs the same caching as Section 4.2.

#### Item ids

The Item id is the file's path relative to the Collection root, e.g.
`2026/01/sst_20260101.nc`. That makes `/<year>/<month>/<file>` the file's
identity, and ids stay unique even when file names repeat across months. STAC
only requires ids to be unique within a Collection.

- Slashes in ids are legal but have to be percent-encoded in API URLs:
  `/collections/sst-daily/items/2026%2F01%2Fsst_20260101.nc`. That's ugly but
  standard, and pystac-client handles it.
- Static-style URLs (`…/2026/01/sst_20260101.nc.stac.json`) follow the BES
  path, so they stay readable.

#### The path can supply the time

This layout also helps with the required `datetime` (Section 4.2). A path
pattern can supply the time without opening the file:

```
(?<year>\d{4})/(?<month>\d{2})/sst_(?<ymd>\d{8})\.nc  →  datetime = ymd
```

If the file name has no date, the year and month groups can still give
`start_datetime`/`end_datetime` for the whole month.

#### Why automatic detection isn't enough

`showNode` lists one directory at a time. When Hyrax looks at `/data/sst/`, it
sees only directories (`2025/`, `2026/`). It can't tell that they lead to
homogeneous files without walking the whole subtree. A cheap automatic rule
therefore only works at the leaf level: "a directory whose children are all
data files with the same suffix is a Collection."

On the tree above, that rule makes every month directory its own Collection,
which means hundreds of tiny Collections for one product. Nested trees
therefore need explicit configuration that can override the automatic rule.

#### Override configuration

Configuration is keyed by BES path prefix, inside the proposed `StacService`
element in `olfs.xml` (Section 6). It works like `InheritedMetadataManager` does
for THREDDS today. A sketch:

```xml
<StacService enabled="true">
  <!-- Fallback rule for anything the config doesn't name: "leaf" or "off" -->
  <AutoCollections mode="leaf"/>

  <Collection path="/data/sst" id="sst-daily">
    <title>Daily SST</title>
    <license>CC-BY-4.0</license>
    <provider name="..." roles="producer,host"/>
    <!-- Which files are Items; path is relative to the Collection root -->
    <itemPattern>(?&lt;year&gt;\d{4})/(?&lt;month&gt;\d{2})/sst_(?&lt;ymd&gt;\d{8})\.nc</itemPattern>
    <datetime group="ymd" format="yyyyMMdd"/>
    <!-- Optional; otherwise computed from the Items and cached -->
    <spatialExtent bbox="-180,-90,180,90"/>
  </Collection>

  <Catalog path="/data/misc"/>      <!-- force a plain Catalog: no auto-promotion -->
  <Exclude path="/data/scratch"/>   <!-- leave this subtree out of STAC -->
</StacService>
```

Resolution rules:

1. **An explicit rule wins.** For any node, the nearest ancestor with a
   `Collection`, `Catalog` or `Exclude` rule decides what it is.
2. **Below a configured Collection, automatic detection is off.** Subdirectories
   become Catalogs and matching files become Items of that Collection. That
   stops the per-month Collections described above.
3. **Files that don't match `itemPattern`** (READMEs, stray files) are left out
   of the Collection, or listed as Collection-level assets.
4. **Outside any configured subtree**, the `AutoCollections` mode applies. Plain
   directories with mixed or no data become Catalogs.
5. **Nested `Collection` rules are allowed.** STAC permits a Collection inside a
   Collection. Each Item belongs to its nearest Collection.

#### Possible additions

- **A sidecar file** (e.g. `stac-collection.json` in the data directory) as an
  alternative to `olfs.xml`. Data managers could then define Collections without
  touching server config. The cost is a BES round trip to read the file, and it
  has to be hidden from normal listings.
- **A "suggest" tool:** a one-time offline walk of the BES tree that finds
  subtrees with homogeneous leaves and writes out draft `<Collection>` entries.
  That gives most of the benefit of automatic detection without paying for
  subtree walks on each request.

#### Still to decide

- What counts as "homogeneous": same file suffix, same BES handler, or something
  else. `showNode` may not give enough to tell.
- Whether `itemPattern` is required for a configured Collection, or defaults to
  "every data file in the subtree."
- Whether to support the sidecar file, `olfs.xml` rules, or both.
- How a Collection id is chosen when automatic detection creates one (e.g. from
  the BES path).

### 8.2 Proposed design for question 2: per-granule metadata extraction

*Status: proposal for discussion. Question 2 stays open.*

**Summary:** Extracting metadata from each granule's DMR is affordable only as a
background job with a cache. It's too slow to do while serving a catalog
request. A dedicated BES summary command is the better long-term interface. The
OLFS can prototype the same idea first by parsing DMRs.

#### What extraction costs

A DMR request means the BES opens the file with its format handler and builds
the full metadata response. Rough costs per granule (estimates, not
measurements):

| Source | Typical cost |
|---|---|
| NetCDF-4 / HDF5 on local disk, modest variable count | tens to a few hundred ms |
| Large HDF5 / HDF-EOS with hundreds of variables | can reach seconds |
| DMR++ (no data-file I/O, just read the sidecar) | ~tens of ms |
| BES metadata store hit (cached DMR) | a few ms |

At 100 ms per granule, a 10,000-file directory takes about 17 minutes serially.
A million granules takes more than a day. So:

- **Doing it inline on a catalog request isn't possible** for any directory with
  more than a handful of files.
- **A one-time harvest is affordable.** After that, a granule is only re-read
  when its `lastModified` changes. Most archives add files at the edges and
  rarely change old ones, so steady-state cost is small.
- The real question for each deployment is how long the first harvest takes and
  where it runs, not the cost per request.

#### Why the DMR alone isn't the right interface

1. **Too much data for what's needed.** A STAC Item needs about a dozen values:
   bbox, time range, and maybe variable names, dimensions and units. A DMR can
   be megabytes for a granule with many variables. Sending it over PPT and
   parsing it in Java just to read a few attributes is wasteful at harvest
   scale.
2. **The attributes are often missing.** ACDD attributes (`geospatial_lat_min`,
   `time_coverage_start`, …) are common but not universal. When they're
   missing, the fallback is reading coordinate variables, which is a *data*
   request, not a metadata one. Then the time axis has to be decoded with its CF
   `units` and calendar. That logic belongs next to the data, in C++, where the
   handlers already know the format.
3. **Some formats need format-specific knowledge.** For HDF4/HDF-EOS swaths, the
   handler knows the geolocation fields. A generic DMR parser in the OLFS
   doesn't.

There is a precedent for the attribute-only approach:
`resources/hyrax/nciso/xsl/ddx2iso.xsl` already pulls ACDD geospatial and time
attributes out of the DDX for ncISO. That approach works when the attributes
exist and has no fallback when they don't.

#### A proposed BES command

A new BES response (something like `get stac_summary` or `show
spatiotemporal`) would return a compact XML or JSON document per granule:

- **bbox** (and optionally a simple polygon), CRS if known
- **time range** as ISO 8601 start/end, already decoded from CF units
- **variables**: name, dimensions, units, long_name (for `cube:variables`)
- **dimensions**: name, size, extent (for `cube:dimensions`)
- **provenance for each value**: `acdd`, `coords`, `handler`, or `none`, so the
  OLFS and an administrator can tell good values from missing ones

Design points:

- **Fallback order in the BES:** ACDD attributes first, then 1-D coordinate
  variables, then a handler-specific hook, then "none". Handlers can override
  the generic code where they know more.
- **Batch form:** a version that takes a directory and returns summaries for all
  its data children. That cuts harvest round trips by orders of magnitude.
- **Reuse the BES metadata store** so repeated harvests hit the cache.
- **Produce it when DMR++ is built:** `build_dmrpp` already reads every granule
  once. It could compute the summary at the same time and store it in or beside
  the DMR++. In cloud deployments, the harvest would then be nearly free.
- **Other users:** the JSON-LD on Data Request Form pages and the site map could
  use the same summary. That spreads the cost of building it.

#### Where the harvest runs (OLFS side)

- **Lazy fill:** a catalog request for an Item with no cached summary uses the
  file-name rules from Section 8.1 for `datetime` and leaves `geometry` null. It
  also queues a background fetch. Later requests get the full Item. The response
  is always valid STAC, just less complete at first.
- **Background crawler:** walk the tree on a schedule, the same way site map
  generation does, and keep the cache warm.
- **Offline tool:** a command-line harvest that admins run once on a large
  archive before turning STAC on.

#### Proposed two-step plan

1. **Prototype in the OLFS (no BES release needed):** fetch the DMR and pull ACDD
   attributes, using the `ddx2iso.xsl` logic as a guide. Add the persistent
   cache and lazy fill. This measures real harvest times on real archives and
   shows how often the attributes are missing.
2. **Add the BES command** if the prototype shows missing attributes or harvest
   cost is a real problem. Some archives probably will.

#### Still to decide

The decision depends on which deployments matter most. For each one, find out:

- granule count
- whether DMR++ files exist
- whether ACDD attributes are reliably present

For example:

- An NGAP deployment with DMR++ everywhere is cheap to harvest, but it may lean
  on CMR-STAC anyway (open question 6).
- A large on-premises archive of HDF-EOS swaths is the expensive case, and it's
  where the BES command pays off.

Also open:

- Whether the lazy-fill Item (null geometry) is acceptable to clients, or
  whether Items should be withheld until their summary exists.
- Where the persistent cache lives (local disk, Redis, or alongside the BES
  metadata store).

---

## 9. References

- STAC specification (core 1.1.0): <https://github.com/radiantearth/stac-spec>
- STAC API specification (1.0.0): <https://github.com/radiantearth/stac-api-spec>
- STAC 1.1.0 release notes: <https://cloudnativegeo.org/blog/2024/09/stac-1.1.0-released/>
- OGC STAC Community Standard 25-004: <https://docs.ogc.org/cs/25-004/25-004.html>;
  STAC API 25-005: <https://docs.ogc.org/cs/25-005/25-005.html>;
  overview: <https://www.ogc.org/standards/stac/>
- "Expanding STAC" (Development Seed, Nov 2025, on OGC adoption): <https://developmentseed.org/blog/2025-11-19-expanding-stac>
- STAC extensions index: <https://stac-extensions.github.io/>
- THREDDS Client Catalog specification: <https://docs.unidata.ucar.edu/tds/current/userguide/client_side_catalog_specification.html>
- TDS2STAC (KIT; harvests TDS catalogs into STAC): <https://tds2stac.readthedocs.io/>, <https://pypi.org/project/tds2stac/>
- NASA CMR-STAC: <https://cmr.earthdata.nasa.gov/stac>
- Hyrax source referenced: `src/opendap/bes/BESThreddsDispatchHandler.java`,
  `resources/hyrax/xsl/node_catalog.xsl`, `src/opendap/coreServlet/DispatchServlet.java`,
  `src/opendap/threddsHandler/`, `src/opendap/bes/BesApi.java`,
  `src/opendap/http/mediaTypes/`, `json-ld.md`
