---
title: 'Reference'
---

## Glossary

[Bounding box (bbox)]{#bounding-box}
:   The smallest axis-aligned rectangle that encloses a spatial feature or dataset,
    typically defined by `(minx, miny, maxx, maxy)` coordinates in a given [CRS](#coordinate-reference-system).

[Chunk]{#chunk}
:   A sub-array partition of a larger multi-dimensional array (such as a [Dask](#dask) array)
    that serves as the unit of out-of-core reading and parallel computation.

[Cloud Optimized GeoTIFF (COG)]{#cloud-optimized-geotiff}
:   A regular [GeoTIFF](#geotiff) file with an internal tiled layout and lower-resolution
    [overviews](#overview), allowing HTTP range requests to read only the required spatial
    blocks without downloading the entire file.

[Coordinate Reference System (CRS)]{#coordinate-reference-system}
:   A framework that relates coordinates in a geospatial dataset to real-world locations on
    Earth, combining a [datum](#datum), a coordinate system, and (for projected data) a
    [map projection](#map-projection). Also known as a Spatial Reference System (SRS).

[Dask]{#dask}
:   A Python library for parallel and out-of-core computing that divides large arrays into
    [chunks](#chunk) and evaluates operations lazily across multiple threads or workers.

[Data cube]{#data-cube}
:   A multi-dimensional array representation of gridded geospatial observations aligned along
    regular spatial (`x`, `y`) and temporal (`time`) axes, often built from tiled satellite
    imagery with tools such as `odc-stac` and `xarray`.

[Datum]{#datum}
:   A mathematical model of the shape and size of the Earth (an ellipsoid) and its position
    relative to the Earth's surface, used as the reference frame for coordinates (for example,
    WGS 84).

[EPSG code]{#epsg-code}
:   A standardized numeric identifier maintained by the International Association of Oil & Gas
    Producers (formerly the European Petroleum Survey Group) for referencing a specific
    [CRS](#coordinate-reference-system) (for example, `EPSG:4326` for WGS 84 geographic
    coordinates).

[Extent]{#extent}
:   The geographic area covered by a geospatial dataset, bounded by its minimum and maximum
    coordinate values along each spatial axis.

[GeoPackage]{#geopackage}
:   An open, standards-based, single-file format (`.gpkg`, built on SQLite) developed by the
    Open Geospatial Consortium (OGC) for storing [vector](#vector-data) geometries, attributes,
    and [CRS](#coordinate-reference-system) metadata.

[GeoTIFF]{#geotiff}
:   A TIFF raster image file embedded with georeferencing metadata (such as [CRS](#coordinate-reference-system),
    [extent](#extent), and [resolution](#resolution)) so that each pixel corresponds to a
    geographic location.

[Lazy loading]{#lazy-loading}
:   Deferring the reading and computation of array values until the result is explicitly needed
    (for example, when plotting or calling `.compute()`), reducing memory use on large rasters.

[Map projection]{#map-projection}
:   A mathematical transformation that converts curved geographic coordinates (latitude and
    longitude) on a 3D ellipsoid onto a flat 2D surface, inevitably trading off distortion in
    area, shape, distance, or direction.

[Mosaicking]{#mosaicking}
:   Combining multiple adjacent or overlapping [raster](#raster-data) tiles into a single
    continuous spatial grid covering a larger area of interest.

[NoData value]{#nodata-value}
:   A designated sentinel value (or `NaN` in floating-point rasters) representing missing,
    masked, or unmeasured pixels in a [raster](#raster-data) dataset.

[Normalized Difference Vegetation Index (NDVI)]{#ndvi}
:   A spectral index calculated from near-infrared (NIR) and red reflectance as
    `(NIR - Red) / (NIR + Red)` to quantify live green vegetation density.

[Normalized Difference Water Index (NDWI)]{#ndwi}
:   A spectral index calculated from green and near-infrared (NIR) reflectance (McFeeters,
    1996) as `(Green - NIR) / (Green + NIR)` to highlight open surface water features.

[Overview]{#overview}
:   A precomputed, downsampled (lower-[resolution](#resolution)) copy of a [raster](#raster-data)
    stored inside a [GeoTIFF](#geotiff) or [COG](#cloud-optimized-geotiff) to accelerate
    zoomed-out visualization and coarse-resolution queries.

[Raster data]{#raster-data}
:   Geospatial data represented as a regular grid of pixels (cells), where each pixel holds one
    or more numeric values (bands) associated with a specific geographic location, [extent](#extent),
    and [resolution](#resolution).

[Reprojection]{#reprojection}
:   Transforming a geospatial dataset from one [CRS](#coordinate-reference-system) to another
    so that multiple spatial layers align in a common coordinate system.

[Resolution]{#resolution}
:   The ground area represented by a single pixel in a [raster](#raster-data) dataset
    (for example, 10 m by 10 m per pixel for Sentinel-2 red, green, blue, and NIR bands).

[Scene Classification Layer (SCL)]{#scene-classification-layer}
:   A categorical band provided with Sentinel-2 Level-2A products that labels each pixel by
    surface or atmospheric class (such as vegetation, water, cloud shadow, or cloud) for
    masking.

[Shapefile]{#shapefile}
:   A widely used legacy multi-file [vector](#vector-data) format requiring several companion
    files (such as `.shp`, `.shx`, `.dbf`, and `.prj`) to store geometry, attributes, and
    [CRS](#coordinate-reference-system) information.

[SpatioTemporal Asset Catalog (STAC)]{#stac}
:   An open specification and API standard for describing and searching spatiotemporal
    geospatial assets—such as satellite imagery collections and [COGs](#cloud-optimized-geotiff)—by
    location, time range, and metadata properties.

[Vector data]{#vector-data}
:   Geospatial data that represents discrete real-world features using geometric primitives
    — points, lines (polylines), and polygons — paired with tabular attribute data.

[Zonal statistics]{#zonal-statistics}
:   Summary statistics (such as mean, minimum, maximum, or pixel count) calculated from
    [raster](#raster-data) pixel values grouped within defined spatial zones (typically
    rasterized [vector](#vector-data) polygons).
