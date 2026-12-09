# Scenery — description format

Status: draft specification 0.1.0. Parts marked **DRAFT** have no settled content yet.

## 1. Scope and common rules

A scenery is a folder in a data pack. Its entry point is `scenery.xml`, which is an **index**: it holds the scenery's metadata and points to the files with the rest of the data. A loader reads a scenery by following the files of the index.

The data falls into two groups:

- **world-wide data**: vehicles and trainsets. A loader always reads them whole;
- **sector data**: terrain, biomes, elements (models, roads, platforms, waters) and the railway (tracks, traction with its power supply). A loader reads them sector by sector, on the world's grid of sectors; the railway's pieces of neighbouring sectors join where their ends meet.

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
| `<vehicles file>` | Vehicles and trainsets. May occur many times. Inline: `<vehicle>` and `<trainset>` nodes. **DRAFT** | Optional |
| `<sectors>` | Every sector of the scenery: the list of which sectors it has. | Required |
| `<sector id file>` | A sector of the world's grid (`id`) and its file. Inline: the sector file's content. | — |

A file named by `<vehicles>` has a root of the same name and holds the same nodes as the inline form.

## 3. A sector's file

```xml
<?xml version="1.0" encoding="utf-8"?>
<sector id="PL92-E0521-N0231">
  <models file="sectors/PL92-E0521-N0231.glb"/>
  <models file="sectors/PL92-E0521-N0231.fences.glb" asset="maszyna:ogrodzenia/plot1.t3d"/>
  <terrain .../>
  <biome .../>
  <model id="osm:way/153639100" position="512.0 244.7 -40.5" rotation="0 15 0">
    <param name="height" value="12.5"/>
    <param name="roof_shape" value="gabled"/>
  </model>
  <model id="osm:node/7" asset="base:nature/tree1" position="..."/>
  <model id="osm:way/42" removed="true"/>
  <road id="osm:way/77" width="7.0">
    <param name="clearance" value="6.5"/>
  </road>
</sector>
```

| Element | Meaning |
|---|---|
| `<models file>` | A models file of the sector (6), bound to it: the models generated in it. At least one. |
| `<models file asset>` | A placements file of the sector (6.1): models of a line or an area (fences, a square's benches), `asset` the most of them stand. |
| `<terrain>` | The sector's terrain: its heightmap file and its painting. **DRAFT** |
| `<biome>` | The sector's biome: its texture file and the texture's channel. **DRAFT** |
| `<model>` | An instance of a model (4.2). |
| `<road>`, `<platform>`, `<water>` | The sector's elements built from their parameters (4.3). |
| `<tracks>`, `<roads>`, `<rivers>`, `<tractions>` | The sector's railway (4.4). |

An element lying in several sectors, such as a road, a lake or a building cut by a sector's edge, appears in the file of each of those sectors with the same attributes. Each sector is then built without reading its neighbours.

A sector's file binds its **models file**, `sectors/<id>.glb` by default (6): the models it lists are the sector's generated models, and the file's `<model>` elements of them hold only what was changed. A tool finds a sector's models by its file alone.

## 4. A sector's elements

### 4.1. Common attributes

| Attribute | Meaning | Requirement |
|---|---|---|
| `id` | The element's source: `osm:way/<id>`, `osm:node/<id>`, `osm:relation/<id>`, `bdot10k:<id>`, or an id the instance is given. | Required |
| `removed` | `true`: the element is not in the scenery. Default `false`. | Optional |

### 4.2. `<model>`

A model is any asset placed in the scenery: a building, a tree, a lamp, a bench. A data pack's assets carry no kind; what a model is follows from its asset or from its source data. An asset is either a model or a prefab (a script that expands into several models when the scenery is built); `<model>` is written the same way for both.

| Attribute | Meaning | Requirement |
|---|---|---|
| `asset` | The asset: `<pack>:<path>` - the data pack's id and the asset's path in it (`base:nature/tree1`, `0234-1233-122-122:platform/bin`), or a model of MaSzyna's by its path, `maszyna:<path>`. Without it the model is generated from its source data and its mesh is in the sector's models file (6). | Optional |
| `painting` | The asset's painting: a MaSzyna model's skins, `|` between them. | Optional |
| `position` | Where the model stands, `x y z` in metres, in the world's frame: its origin (a generated model's: the middle of its footprint on its ground). Default: where it was generated. | Optional |
| `rotation` | Its rotation about its origin, `x y z` in degrees. Default `0 0 0`. | Optional |
| `visible` | `false`: hidden, kept in the scenery. **DRAFT** | Optional |

Every other value of a model is a `<param>` (5): a generated model's are its source data's (OSM's vocabulary), a prefab's are its script's parameters. A parameter the model does not give takes its value from the source data or the asset.

| Source data | A generated model's parameters |
|---|---|
| buildings, building parts (`building:part`), LoD2 models | `building`, `colour`, `material`, `facade_material`, `height`, `levels`, `roof_levels`, `min_height`, `min_level`, `roof_height`, `roof_shape`, `roof_direction`, `roof_orientation`, `wikidata` |
| point objects | OSM keys (`barrier`, `natural`, `power`, `highway`, `railway`, `amenity`, `leisure`, `man_made`...), `direction`, `height` |
| fences and walls | `barrier`, `fence_type`, `height` |
| power lines | `power` (`LINE`, `MINOR_LINE`) |

Changing a model's `position`, `rotation` or `removed` changes no mesh: a tool shows the instance anew. Changing a parameter of a generated model builds its mesh again.

### 4.3. A built element's parameters

A `<road>`, `<platform>` or `<water>` element's other attributes are the common parameters of its kind. Their names and values come from OSM's vocabulary. An attribute the element does not give takes its value from the source data.

| Kind | What it covers | Attributes |
|---|---|---|
| `road` | roads, paths, junctions, roundabouts, stopping places, parking spaces, squares | `highway`, `surface`, `width`, `lanes`, `lanes_forward`, `lanes_backward`, `maxspeed`, `direction` (`BOTH`, `FORWARD`, `BACKWARD`, `ALTERNATING`), `sidewalk` and `parking` (`NONE`, `BOTH`, `LEFT`, `RIGHT`), `parking_orientation`, `footway`, `designated`, `segregated`, `bridge`, `bridge_structure`, `tunnel` (`NONE`, `YES`, `BUILDING_PASSAGE`, `CULVERT`), `layer` |
| `platform` | platforms, platform roofs, stations, signal boxes | platforms: `width`, `height`, `sheltered`; roofs: `height`, `min_height`, `min_level`; stations and signal boxes: `name`, `ref` |
| `water` | water areas | `landuse`, `natural`, `water`, `surface` |

### 4.4. The railway

A sector's file holds the tracks, traction spans and power sources whose middle lies in the sector, in the world's frame, in a container for each graph the tracks join in: `<tracks>` (rails), `<roads>`, `<rivers>`, and `<tractions>`. An element's tag is its kind; its attributes are the core's (libreloaded's `TrackData`, `TractionData`, `PowerSourceData`) stored properties that differ from their defaults; `id` is always written.

```xml
<tracks>
  <track id="PL92-E0521-N0231.rail.osm:way/77#0:3">
    <curve p1="-805.278 218.268 1027.403" c1="-2.254 0 11.107" c2="2.438 0 -11.068" p2="-812.354 218.489 1060.658"/>
  </track>
  <switch id="sw500004719">
    <curve p1="-1133.623 219.094 2020.902" p2="-1120.719 218.62 1989.446"/>
    <curve p1="-1133.623 219.094 2020.902" c1="4.302 0 -10.487" c2="-3.499 0 10.781" p2="-1121.917 218.622 1988.99"/>
  </switch>
</tracks>
<tractions>
  <traction id="..." power_supply_name="PL92-E0521-N0231.catenary.power" contact_p1="..." contact_p2="..."/>
  <power_source id="PL92-E0521-N0231.catenary.power" position="..."/>
</tractions>
```

| Element | Meaning |
|---|---|
| `<tracks>` | The rail graph: `<track>` (a plain track), `<switch>`, `<turn>`, `<table>`. |
| `<roads>` | The road graph: `<road>`, `<crossing>` (where roads cross). |
| `<rivers>` | The water graph: `<river>`, `<tributary>`. |
| a track's `<curve>` | A cubic Bezier: its ends `p1`, `p2`, its handles `c1`, `c2` relative to them, `roll1`, `roll2`, `radius`. The first is the main line, the next its branches in order (a switch: the diverging one); which side a switch turns to is its curves' geometry. |
| `<traction id>` | A traction span: its contact and support wires' ends, its wires, the power source it is fed by (`power_supply_name`, a `<power_source>`'s `id`), the span beside it (`parallel`). |
| `<power_source id>` | A power source: where it stands, its voltage, current and fuses. |

Tracks join where their ends meet (within 2 cm), within their graph alone; a track cut by a sector's edge ends at the edge in each sector. The generating tool builds a sector's railway from the source data; the game's data of the sector is built from the file.

## 5. `<param>`

A model's value other than its own attributes (4.2), and a built element's parameter outside its kind's schema, is written as `<param name="..." value="..."/>` inside the element.

| Parameter | Element | Meaning |
|---|---|---|
| `clearance` | `road` on a bridge | The clearance under the deck over every road and track the bridge crosses [m]. |
| `pier_spacing` | `road` on a bridge | The spacing of the bridge's piers [m]. |
| `shoreline_seed` | `water` | The seed of the shoreline's shape. |

## 6. A sector's models file

`sectors/<id>.glb` holds the meshes of the models generated in the sector from the source data (those without `asset`), in glTF 2.0:

- a node for each model, at its frame in the sector's own coordinates (from the sector's corner) - its origin and its turn: a building's footprint's middle on its ground, turned so the footprint's axis is its +Z - holding its mesh in that frame; the node's `extras` have `source`, the model's `id`; a model's `position` and `rotation`, when not given, are its node's;
- a building with parts is one model, its parts in its mesh, under the building's `id`;
- a mesh's primitive for each page of the scenery's atlas it is laid on; the material's `extras` have `page`, the page's path - the file embeds no texture;
- a model cut by a sector's edge has its piece in the models file of each of its sectors, under the same `id`;
- a sector of no generated model has a file of the root node alone.

A tool draws a model as its mesh placed by its `position` and `rotation`; a game takes the scenery's export, in which the models are baked into the sectors' data.

A model the source data stands as an asset (a lamp, a tree, a pole, a bench, a platform's canopy) is a `<model asset>` of its own, written out whole: the generating tool adds the ones a sector's file does not have and keeps the ones it has as they are. Its `id` is its element's; an element of several such models gives the next ones `#1`, `#2`...

### 6.1. A sector's placements file

The models of a line or an area - a fence's spans, a square's planters - stand in a placements file of their kind, `sectors/<id>.<kind>.glb`, bound by `<models file asset>`: a glTF node each, of no mesh, at the model's place and turn in the sector's own coordinates; its `extras` have `source`, its `asset` when it is not the file's, its `painting`. The file is generated whole with its element; it holds no change of its own.

## 7. Writing

A tool writing a scenery behaves deterministically:

- every sector of the scenery has its `<sector>` in `scenery.xml` and its file (`sectors/<id>.xml` by default), which binds its models file (`<models file>`) - of no change, its binding alone;
- an existing sector keeps the file the index names;
- a sector the scenery no longer has loses its files and its entry in the index;
- a file of the sectors' folder that neither the index nor a sector's file names, and a named file that is missing, are errors a tool reports;
- an element is written in the file of every sector holding a piece of it;
- an element's attributes after `id` are written in alphabetical order;
- a file whose content has not changed is not written again.
