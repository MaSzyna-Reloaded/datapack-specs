# Scenery — description format

Status: draft specification 0.1.0. Parts marked **DRAFT** have no settled content yet.

## 1. Scope and common rules

A scenery is a folder in a data pack. Its entry point is `scenery.xml`, which is an **index**: it holds the scenery's metadata and points to the files with the rest of the data. A loader reads a scenery by following the files of the index.

The data falls into two groups:

- **world-wide data**: tracks, traction (with its power supply), vehicles and trainsets. A loader always reads them whole;
- **sector data**: terrain, biomes and elements (buildings, roads, platforms, props, waters). A loader reads them sector by sector, on the world's grid of sectors.

A sector's elements describe changes to the source data the scenery was built from (OSM, BDOT10k and others). An element is addressed by its source. A field an element does not give takes its value from the source data.

Every file is a UTF-8 XML document. Paths in `file` attributes are relative to the scenery's folder. The `file` attribute is optional: instead of a file, the tags may be written directly inside the element that declares it (inline).

Attribute values are text:

| Type | Written as | Example |
|---|---|---|
| Boolean | `true` / `false` | `bridge="true"` |
| Number | decimal point | `height="12.5"` |
| Colour | `#rrggbb` | `colour="#d2b48c"` |
| Enumeration | the value's name | `direction="FORWARD"` |
| Vector | three numbers separated by spaces | `position="12.0 0.0 -40.5"` |

## 2. `scenery.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<scenery format="1">
  <meta>...</meta>
  <tracks file="tracks.xml"/>
  <tractions file="traction.xml"/>
  <vehicles file="vehicles.xml"/>
  <sectors>
    <sector id="PL92-E0521-N0231" file="sectors/PL92-E0521-N0231.xml"/>
  </sectors>
</scenery>
```

| Element | Meaning | Requirement |
|---|---|---|
| `<scenery format="1">` | The root, the format's version. | Required |
| `<meta>` | Metadata: title, authors, tags `<tag k="..." v="..."/>`. | Required |
| `<tracks file>` | The world's tracks. May occur many times. Inline: `<track>` nodes. **DRAFT** | Optional |
| `<tractions file>` | The world's traction and its power supply. May occur many times. Inline: `<traction>` and `<power_source>` nodes. **DRAFT** | Optional |
| `<vehicles file>` | Vehicles and trainsets. May occur many times. Inline: `<vehicle>` and `<trainset>` nodes. **DRAFT** | Optional |
| `<sectors>` | The sectors that have data of their own. | Optional |
| `<sector id file>` | A sector of the world's grid (`id`) and its file. Inline: the sector file's content. | — |

A file named by `<tracks>`, `<tractions>` or `<vehicles>` has a root of the same name and holds the same nodes as the inline form.

## 3. A sector's file

```xml
<?xml version="1.0" encoding="utf-8"?>
<sector id="PL92-E0521-N0231">
  <terrain .../>
  <biome .../>
  <building id="osm:way/153639100" height="12.5" roof_shape="gabled"/>
  <road id="osm:way/42" removed="true"/>
  <road id="osm:way/77" width="7.0">
    <param name="clearance" value="6.5"/>
  </road>
  <prop id="osm:node/7" position="12.0 0.0 -40.5" rotation="0 90 0"/>
</sector>
```

| Element | Meaning |
|---|---|
| `<terrain>` | The sector's terrain: its heightmap file and its painting. **DRAFT** |
| `<biome>` | The sector's biome: its texture file and the texture's channel. **DRAFT** |
| `<building>`, `<road>`, `<platform>`, `<prop>`, `<water>` | The sector's elements (4). |

An element lying in several sectors, such as a road or a lake cut by a sector's edge, appears in the file of each of those sectors with the same attributes. Each sector is then built without reading its neighbours.

## 4. A sector's elements

### 4.1. Common attributes

| Attribute | Meaning | Requirement |
|---|---|---|
| `id` | The element's source: `osm:way/<id>`, `osm:node/<id>`, `osm:relation/<id>`, `bdot10k:<id>`. | Required |
| `removed` | `true`: the element is not in the scenery. Default `false`. | Optional |
| `position` | Position `x y z` in metres, in the world's frame. **DRAFT** | Optional |
| `rotation` | Rotation `x y z` in degrees. **DRAFT** | Optional |

### 4.2. A kind's parameters

The element's other attributes are the common parameters of its kind. Their names and values come from OSM's vocabulary. An attribute the element does not give takes its value from the source data.

| Kind | What it covers | Attributes |
|---|---|---|
| `building` | buildings, building parts (`building:part`), LoD2 models | `building`, `colour`, `material`, `facade_material`, `height`, `levels`, `roof_levels`, `min_height`, `min_level`, `roof_height`, `roof_shape`, `roof_direction`, `roof_orientation`, `wikidata` |
| `road` | roads, paths, junctions, roundabouts, stopping places, parking spaces, squares | `highway`, `surface`, `width`, `lanes`, `lanes_forward`, `lanes_backward`, `maxspeed`, `direction` (`BOTH`, `FORWARD`, `BACKWARD`, `ALTERNATING`), `sidewalk` and `parking` (`NONE`, `BOTH`, `LEFT`, `RIGHT`), `parking_orientation`, `footway`, `designated`, `segregated`, `bridge`, `bridge_structure`, `tunnel` (`NONE`, `YES`, `BUILDING_PASSAGE`, `CULVERT`), `layer` |
| `platform` | platforms, platform roofs, stations, signal boxes | platforms: `width`, `height`, `sheltered`; roofs: `height`, `min_height`, `min_level`; stations and signal boxes: `name`, `ref` |
| `prop` | point objects, fences and walls, power lines, tree rows | points: OSM keys (`barrier`, `natural`, `power`, `highway`, `railway`, `amenity`, `leisure`, `man_made`...), `direction`, `height`; fences: `barrier`, `fence_type`, `height`; lines: `power` (`LINE`, `MINOR_LINE`) |
| `water` | water areas | `landuse`, `natural`, `water`, `surface` |

### 4.3. `<param>`

A parameter outside the kind's schema is written as `<param name="..." value="..."/>` inside the element.

| Parameter | Element | Meaning |
|---|---|---|
| `clearance` | `road` on a bridge | The clearance under the deck over every road and track the bridge crosses [m]. |
| `pier_spacing` | `road` on a bridge | The spacing of the bridge's piers [m]. |
| `shoreline_seed` | `water` | The seed of the shoreline's shape. |

## 5. Writing

A tool writing a scenery behaves deterministically:

- the first change of an element in a sector creates the sector's file (`sectors/<id>.xml` by default) and adds a `<sector>` to `scenery.xml`;
- an existing sector keeps the file the index names;
- a sector left with nothing to write loses its file and its entry in the index;
- an element is written in the file of every sector holding a piece of it;
- an element's attributes after `id` are written in alphabetical order;
- a file whose content has not changed is not written again.
