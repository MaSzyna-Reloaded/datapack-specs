# Scenery — description format

Status: draft specification 0.1.0. Parts marked **DRAFT** have no settled content yet. Schema: [scenery.xsd](scenery.xsd) (XML Schema 1.0) - the index `<scenery>` and a sector's file `<sector>` -, its types shared with the object's description in [common.xsd](common.xsd). Check a file: `xmllint --noout --schema scenery.xsd <file>`.

## 1. Scope and common rules

A scenery is a folder in a data pack. Its entry point is `scenery.xml`, which is an **index**: it holds the scenery's metadata and points to the files with the rest of the data. A loader reads a scenery by following the files of the index.

The data falls into two groups:

- **world-wide data**: vehicles and trainsets. A loader always reads them whole;
- **sector data**: terrain, biomes, elements (models, roads, platforms, waters) and the railway (tracks, traction with its power supply). A loader reads them sector by sector, on the world's grid of sectors; the railway's pieces of neighbouring sectors join where their ends meet.

A sector's elements describe changes to the source data the scenery was built from (OSM and others). An element is addressed by its source. A field an element does not give takes its value from the source data.

A material a mesh is drawn with is named by a URI, `<scheme>://<path>`, as an asset is (4.2); that it names a material is known from where the name stands (a mesh's surface, a `page`), so the path has no extension. The scheme is a data pack's id or an engine's: a pack's material is the material file of the path in the pack, `.tres` or `.res` (`common_facades://<texture>`; a page of the scenery's buildings atlas, `<pack>://walls_3`; the game's base pack `reloaded`: `reloaded://water/lake`, `reloaded://water/river`, the pages' bases `reloaded://buildings/walls`, `roofs`, `railings`); `maszyna://<texture>` is a material of MaSzyna's (`maszyna://beton001`). A name of no scheme, or of a scheme no provider has, names no material.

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
  <railways>
    <railway id="201" name="Linia kolejowa nr 201" operator="PKP Polskie Linie Kolejowe S.A."/>
  </railways>
  <places>
    <place id="2000001" place="town" name="Kartuzy" position="512.0 0.0 -40.5" lat="54.3370" lon="18.1965" population="14000"/>
  </places>
  <vehicles file="vehicles.xml"/>
  <terrain>
    <far file="far/0520_0230.glb" sectors="0521_0231"/>
  </terrain>
  <stamps>
    <stamp id="stamp#1" corners="..." image="assets/decals/graffiti1.png" outline="..."/>
  </stamps>
  <sectors>
    <sector id="0521_0231" file="sectors/0521_0231.xml"/>
  </sectors>
</scenery>
```

| Element | Meaning | Requirement |
|---|---|---|
| `<scenery format="1">` | The root, the format's version. | Required |
| `<meta>` | The metadata of the object's description ([ASSET_FORMAT_EN.md](ASSET_FORMAT_EN.md) 5.1): `title`, `license`, `started`, `modified`, `<excerpt>`, `<description markup>`, `<authors>` (a sibling of `<meta>`, `<author name email roles/>` repeated), `<period>` repeated (with `preset`, the era preset the scenery is built with) and `<tag k v/>` repeated. | Required |
| `<railways>` | The railway lines the sectors' tracks name (a track's `railway` attribute, 4.4): `<railway id name operator/>`. A line's definition, not its reach: a scenery of a piece of a line holds it whole. | Optional |
| `<places>` | The places of the world (OSM's `place=*`: settlements, suburbs, quarters): `<place id place name position lat lon population wikidata/>`, `place` the OSM value (`city`, `town`, `village`, `suburb`...). A place's definition, as a railway's: a scenery of a piece of a place holds it whole. | Optional |
| `<vehicles file>` | Vehicles and trainsets. May occur many times. Inline: `<vehicle>` and `<trainset>` nodes. **DRAFT** | Optional |
| `<terrain>` | The terrain outside the sectors: the far terrain of the blocks of sectors (6.4). | Optional |
| `<far file sectors>` | The far terrain of one block of sectors: its file `far/<name>.glb` (6.4) and the ids of the sectors the block holds, separated by spaces - explicitly, as a sector's id may be any text without a space. One `<far>` per block. | Optional, many |
| `<stamps>` | The stamps of the scenery's decals (4.8): a `<stamp>` each. | Optional |
| `<maps>` | The maps an editing tool lays over the scenery (2.1): a `<map>` each, then the labels it shows over them (`<labels>`). | Optional |
| `<sectors>` | Every sector of the scenery: the list of which sectors it has. | Required, unless the scenery has no sector yet |
| `<sector id file>` | A sector of the world's grid (`id`) and its file. Inline: the sector file's content. | — |

A file named by `<vehicles>` has a root of the same name and holds the same nodes as the inline form.

### 2.1. Maps

A scenery's maps stand in `<maps>`: a slippy map's tiles (`{z}/{x}/{y}`), which an editing tool lays over the scenery to lay it out by. As the references (4.9), they are the tool's aid: a game never reads them and an export leaves them out. A map is built-in - of the tool's registry, named by its `id` (`osm`: OpenStreetMap) - or the user's own, given by its `url`. The tool shows the built-in ones first, in its registry's order, then the own ones, in the file's order; a later map is drawn over an earlier one. A scenery of no `<maps>` (and a built-in map of no `<map>` of its own) has the built-in maps with their defaults.

| Attribute | Meaning | Requirement |
|---|---|---|
| `id` | A built-in map: its id in the tool's registry (`osm`). Without it the map is the user's own. | Optional |
| `name` | An own map's name, which the tool shows. | Optional |
| `url` | An own map's tiles' address, `{z}`, `{x}` and `{y}` a tile's zoom and numbers: `https://tile.example.org/{z}/{x}/{y}.png`. | Required of an own map |
| `min_zoom`, `max_zoom` | The zooms an own map's server has. Default `0` and `19`. | Optional |
| `credit` | An own map's tiles' credit (the server's attribution), shown with them. | Optional |
| `layer` | The layer the map is shown at: `terrain` - laid on the terrain, under everything else; `map` - over everything, see-through. Default `terrain`. | Optional |
| `opacity` | The map's opacity, 0 to 1. Default `0.5`. | Optional |
| `visible` | `false`: not shown, kept in the scenery. Default `true`. | Optional |

A built-in map whose attributes are all their defaults is not written; neither is a `<maps>` of no map and no `<labels>`.

The tool also writes over the scenery the names of what its sources describe (OSM's `name` and alike), as labels: of the named buildings (their name, brand or operator), of the points of interest (shops, amenities, offices..., those inside a building too), of the streets and the railway lines, of the settlements and their districts. `<labels>`, after the maps, says which of these kinds it shows - each `false`: not shown - and whether it shows them at all. As the maps, the labels are the tool's aid alone.

| Attribute | Meaning | Requirement |
|---|---|---|
| `buildings` | The named buildings' labels. Default `true`. | Optional |
| `lines` | The streets' and the railway lines' labels. Default `true`. | Optional |
| `places` | The settlements' and districts' labels. Default `true`. | Optional |
| `pois` | The points of interest's labels. Default `true`. | Optional |
| `visible` | `false`: no label shown, the kinds kept. Default `true`. | Optional |

A `<labels>` whose attributes are all their defaults is not written.

## 3. A sector's file

```xml
<?xml version="1.0" encoding="utf-8"?>
<sector id="0521_0231">
  <models file="sectors/0521_0231.glb">
    <model id="osm:way/153639100" position="512.0 244.7 -40.5" rotation="0 15 0">
      <param name="height" value="12.5"/>
      <param name="roof_shape" value="gabled"/>
    </model>
    <model id="osm:way/42" removed="true"/>
  </models>
  <models file="sectors/0521_0231.fences.glb" asset="maszyna://models/ogrodzenia/plot1"/>
  <models>
    <model id="osm:node/7" asset="maszyna://models/drzewa/drzewo1" position="..."/>
    <model id="osm:node/9" asset="maszyna://models/elektryczne/latarnie/lampa1" position="...">
      <channel name="light_mode.00" value="daylight"/>
    </model>
  </models>
  <roads file="sectors/0521_0231.roads.glb">
    <road id="0521_0231.road.osm:way/77#0:0" lanes_forward="1" lanes_backward="1" width="7.0" centre_line="dashed" side_left="sidewalk" side_left_width="2.0" side_right="shoulder" speed_limit="50">
      <curve p1="512.0 244.7 -40.5" c1="10.0 0 2.0" c2="-10.0 0 -1.5" p2="560.0 245.1 -30.0"/>
    </road>
    <junction id="osm:node/1015" position="560.0 245.1 -30.0">
      <arm direction="-0.98 -0.2" width="7.0" side_left="shoulder" side_right="sidewalk" side_right_width="2.0"/>
      <arm direction="0.98 0.2" width="7.0" side_left="shoulder" side_right="sidewalk" side_right_width="2.0"/>
      <arm direction="0.2 -0.98" width="5.5" side_left="shoulder" side_right="shoulder"/>
    </junction>
  </roads>
  <platforms>...</platforms>
  <waters>...</waters>
  <tracks>...</tracks>
  <traction>...</traction>
  <terrain>
    <heightmap file="sectors/0521_0231.heightmap.exr" height_scale="1"/>
    <sculpting file="sectors/0521_0231.sculpting.exr"/>
    <painting file="sectors/0521_0231.painting.png"/>
    <repainting file="sectors/0521_0231.repainting.png"/>
  </terrain>
  <decals>...</decals>
  <references>
    <reference id="reference#1" position="-512.0 201.3 3584.0" size="1024 1024" uri="ortho://PL92-E0437-N0702"/>
  </references>
</sector>
```

| Element | Meaning |
|---|---|
| `<models file>` | A models file of the sector (6), bound to it: the models generated in it. Its `<model>` children are the changes of those models (4.2). At least one. |
| `<models file asset>` | A placements file of the sector (6.1): models of a line or an area (fences, a square's benches), `asset` the most of them stand. |
| `<models>` | The sector's models of an asset (4.2): a `<model asset>` each. |
| `<roads file>` | The sector's roads and junctions (4.5); `file` - their mesh, baked of them (6.2). |
| `<platforms>`, `<waters>` | The sector's elements built from their parameters: `<platform>`, `<water>` each (4.3). |
| `<tracks>`, `<traction>` | The sector's railway (4.4). |
| `<terrain>` | The sector's terrain: its heightmap, the hand changes added to it and its painting (4.6). |
| `<biomes>` | The sector's biome masks: one `<biome>` per biome painted on its ground (4.7). |
| `<decals>` | The sector's decals (4.8). |
| `<references>` | The sector's references (4.9), the last of its file: pictures on planes an editing tool shows to lay the scenery out by, never exported. |

Each kind of element stands in its container, in the order above; a container of no elements is left out.

An element lying in several sectors, such as a road, a lake or a building cut by a sector's edge, appears in the file of each of those sectors with the same attributes. Each sector is then built without reading its neighbours.

A sector's file binds its **models file**, `sectors/<id>.glb` by default (6): the models it lists are the sector's generated models, and the `<model>` elements inside its `<models file>` hold only what was changed of them. A tool finds a sector's models by its file alone.

## 4. A sector's elements

### 4.1. Common attributes

| Attribute | Meaning | Requirement |
|---|---|---|
| `id` | The element's source: `osm:way/<id>`, `osm:node/<id>`, `osm:relation/<id>`, or an id the instance is given. | Required |
| `removed` | `true`: the element is not in the scenery. Default `false`. | Optional |

### 4.2. `<model>`

A model is any asset placed in the scenery: a building, a tree, a lamp, a bench. A data pack's assets carry no kind; what a model is follows from its asset or from its source data. An asset is either a model or a prefab (a script that expands into several models when the scenery is built); `<model>` is written the same way for both.

| Attribute | Meaning | Requirement |
|---|---|---|
| `asset` | The asset: `<pack>://<path>` - the data pack's id and the asset's path in it (`base://nature/tree1`, `0234-1233-122-122://platform/bin`), or a model of MaSzyna's by its path, `maszyna://<path>` (`maszyna://models/drzewa/drzewo1`). Without it the model is generated from its source data and its mesh is in the sector's models file (6). | Optional |
| `painting` | The asset's painting: a MaSzyna model's skins, `|` between them. | Optional |
| `position` | Where the model stands, `x y z` in metres, in the world's frame: its origin (a generated model's: the middle of its footprint on its ground). Default: where it was generated. | Optional |
| `rotation` | Its rotation about its origin, `x y z` in degrees. Default `0 0 0`. | Optional |
| `visible` | `false`: hidden, kept in the scenery. **DRAFT** | Optional |

A generated model's `<model>` stands in the `<models file>` of the models file its mesh is in, a model of an asset in `<models>` of no `file`.

Every other value of a model is a `<param>` (5): a generated model's are its source data's (OSM's vocabulary), a prefab's are its script's parameters. A parameter the model does not give takes its value from the source data or the asset.

A model of an asset may set its channels (MODEL_FORMAT 4.9) as `<channel name="..." value="..."/>` inside it: the value the instance's channel `name` starts with, as text. So a lamp lights at dusk by its light group's channel, `<channel name="light_mode.00" value="daylight"/>` (MODEL_FORMAT 4.6). A channel the model does not give keeps the asset's own value.

| Source data | A generated model's parameters |
|---|---|
| buildings, building parts (`building:part`) | `building`, `colour`, `material`, `facade_material`, `height`, `levels`, `roof_levels`, `min_height`, `min_level`, `roof_height`, `roof_shape`, `roof_direction`, `roof_orientation`, `wikidata`, `wikipedia`, `name`, `amenity`, `shop`, `tourism`, `historic`, `religion`, `brand`, `operator`, `addr_street`, `addr_housenumber` |
| point objects | OSM keys (`barrier`, `natural`, `power`, `highway`, `railway`, `amenity`, `leisure`, `man_made`...), `direction`, `height` |
| fences and walls | `barrier`, `fence_type`, `height` |
| power lines | `power` (`LINE`, `MINOR_LINE`) |

A reference `<scheme>://<path>` names a file by its scheme: a data pack's id, `maszyna` (a model of MaSzyna's), or `scenery` - a file of the scenery's own folder, its path relative to the folder (`scenery://assets/biomes/bush.glb`). A reference's picture (4.9) has two schemes of its own besides `scenery`: `http`/`https` and `ortho`. There is no `file://`: a scenery names nothing outside its folder.

Changing a model's `position`, `rotation` or `removed` changes no mesh: a tool shows the instance anew. Changing a parameter of a generated model builds its mesh again.

### 4.3. A built element's parameters

A `<platform>` or `<water>` element (in `<platforms>`, `<waters>`) has the common attributes (4.1); its other attributes are the common parameters of its kind. Their names and values come from OSM's vocabulary. An attribute the element does not give takes its value from the source data.

| Kind | What it covers | Attributes |
|---|---|---|
| `platform` | platforms, platform roofs, stations, signal boxes | platforms: `width`, `height`, `sheltered`; roofs: `height`, `min_height`, `min_level`; stations and signal boxes: `name`, `ref` |
| `water` | water areas | `landuse`, `natural`, `water`, `surface` |

### 4.4. The railway

A sector's file holds the tracks, traction spans and power sources whose middle lies in the sector, in the world's frame: the rail graph's tracks in `<tracks>`, each with the railway line it is of, the catenary in `<traction>` - in sections. The sector's roads are in `<roads>` (4.5). An element's tag is its kind; its attributes are the core's (libreloaded's `TrackData`, `TractionData`, `PowerSourceData`) stored properties that differ from their defaults; `id` is always written.

```xml
<tracks>
  <track id="0521_0231.rail.osm:way/77#0:3" railway="201" sources="osm:way/77,osm:way/78" speed_limit="100" structure="bridge">
    <curve p1="-805.278 218.268 1027.403" c1="-2.254 0 11.107" c2="2.438 0 -11.068" p2="-812.354 218.489 1060.658"/>
  </track>
  <switch id="sw500004719" railway="201">
    <curve p1="-1133.623 219.094 2020.902" p2="-1120.719 218.62 1989.446"/>
    <curve p1="-1133.623 219.094 2020.902" c1="4.302 0 -10.487" c2="-3.499 0 10.781" p2="-1121.917 218.622 1988.99"/>
  </switch>
</tracks>
<traction>
  <section>
    <power_source id="0521_0231.catenary.power" position="..."/>
    <span id="0521_0231.catenary.span#0" contact_p1="..." contact_p2="..."/>
  </section>
</traction>
```

| Element | Meaning |
|---|---|
| `<tracks>` | The sector's tracks: `<track>` (a plain track), `<switch>`, `<turn>`, `<table>`. |
| a track's attributes | `id`; `railway` - its railway line, the `id` of the index's `<railway>` (2): its number (`ref` of OSM's `route=railway`), else its name; a track of several lines is the lowest number's; `sources` - the ways a track of several runs along (comma separated); `speed_limit` [km/h] (OSM's `maxspeed`), `width` (the gauge [m]), `structure` (`none`, `bridge`, `tunnel`), `bed` (`crushed_stone`, `gravel`, `dirt`, `slab`, `embedded`), `sleeper_kind` (`concrete`, `wood`, `steel`), `friction`, `joint_spacing`, `formation_height`... - an enumeration by its name. Whether a line is electrified is not a track's: it builds the `<traction>`. |
| a track's `<curve>` | A cubic Bezier: its ends `p1`, `p2`, its handles `c1`, `c2` relative to them, `roll1`, `roll2`, `radius`. The first is the main line, the next its branches in order (a switch: the diverging one); which side a switch turns to is its curves' geometry. |
| `<section id name>` | A section of the catenary: a power source and the spans it feeds; `id` and `name` optional. The spans of no power source are in a section of no `<power_source>`. |
| `<power_source id>` | The section's power source: where it stands, its voltage, current and fuses. At most one a section. |
| `<span id>` | A span between two masts: its contact and support wires' ends, its wires, the span beside it (`parallel`). Fed by its section's power source. |

Tracks join where their ends meet (within 2 cm), within their graph alone - a road's never with a rail's; a track cut by a sector's edge ends at the edge in each sector. The generating tool builds a sector's railway from the source data; the game's data of the sector is built from the file.

### 4.5. Roads

A sector's roads and their junctions stand in `<roads>`, written out whole, in the world's frame. A generating tool translates the source data into them; an editing tool changes them here. Their mesh is baked of them (6.2) - nobody edits it. An embankment or a cutting under a road is the terrain's, not the road's: a road's mesh ends at the outer edge of its sides; two carriageways parted by a green strip are two roads.

| Element | Meaning |
|---|---|
| `<road id>` | A piece of a road: its axis - one `<curve>` as a track's (4.4) - and its cross-section. `id` as a track's: `<sector>.road.<source>#<part>:<n>`. |
| a road's attributes | `width` - the carriageway's width at the axis's start [m], `width_end` - at its end, where it changes (smoothly, the edges unbroken); `lanes_forward`, `lanes_backward` - the lanes along and against the axis (right-hand traffic: looking along the axis, those along it on the right); `surface` (`asphalt`, `concrete`, `paving`, `gravel`, `dirt`), `centre_line` - the line between the directions (`none`, `dashed`, `solid`, `double`), `median` - what parts the directions: `none` (the centre line alone), `painted` (a painted median, closed to traffic), `island` (an island on a kerb), `median_width` - its width [m]; `side_left`, `side_right` - the road's sides looking along its axis: `none`, `shoulder` (a shoulder with the edge line, the slope past it), `sidewalk` (a sidewalk raised on a kerb), `side_left_width`, `side_right_width` - their widths [m]; `speed_limit` [km/h], `structure` (`none`, `bridge`, `tunnel`), `friction`; `sources` - the source ways it runs along, of more than one (comma separated). |
| `<junction id position>` | A junction: its centre (`position`) and its arms; `id` - its node's source (`osm:node/<id>`). Written out whole in the file of every sector it reaches. |
| `<arm direction width side_left side_right>` | An arm of a junction: the way a road leaves the junction (`x z`, seen from above), its carriageway's width [m] and its sides there, looking out of the junction (as a road's, with their widths). The road whose end lies at the junction's centre and leaves that way is the arm's. |

A junction's surface is its arms' ends joined by rounded corners; the roads are drawn up to its edge, and the corners' sides join the arms' sides: shoulders with their edge lines, sidewalks with their kerbs. The lines on the carriageway are not written: the mesh draws them of the road's cross-section - dashed between the lanes of one direction, `centre_line` between the directions, edge lines along shoulders (along the corners at a junction), the dashes counted along the whole road.

### 4.6. Terrain

A sector's terrain stands in `<terrain>`: its heightmap, the hand changes added to it and its painting. The files are in the world's frame (6.3).

| Element | Meaning |
|---|---|
| `<heightmap file height_scale>` | The sector's heightmap. The terrain's height above sea level [m] is the heightmap's value × `height_scale`. `height_scale` - a decimal number, default `1`. |
| `<sculpting file>` | Optional. Hand changes added to a built terrain: heights in metres added to the heightmap (after `height_scale`), kept when it is built again. The drawn terrain = heightmap × `height_scale` + sculpting. |
| `<painting file>` | The built terrain's painting: the textures and flags of each pixel (6.3). |
| `<repainting file>` | Optional. The hand's painting added over `<painting>`: the pixels painted by hand; kept when it is built again (6.3). |

### 4.7. Biomes

A sector's biome masks stand in `<biomes>`: one `<biome>` for each biome painted on the sector's ground. A biome with no mask in a sector grows nothing there; a sector with no `<biomes>` grows no biome.

| Element | Meaning |
|---|---|
| `<biome id file>` | The mask of the scenery's biome `id`, a biome defined outside this format (the scenery's build data): its PNG (6.5). |

### 4.8. Decals and stamps

A **decal** is a stamp (a picture, such as graffiti) put on the surface of a building, a barrier, a bridge or a tunnel. It is placed as a box in the world's frame: the picture is projected through the box along its depth. A decal is not bound to the model it was stamped on; it stays where it was put.

A **stamp** is the picture of a decal, an image of the scenery's folder, usually `assets/decals/`. The index (`<stamps>` in `scenery.xml`) holds the stamps of the scenery; a decal names its stamp by `id`.

| Element | Attribute | Meaning | Requirement |
|---|---|---|---|
| `<stamp>` | `id` | The stamp's name, unique in the scenery (`stamp#<n>`). | Required |
| | `image` | The image's file, relative to the scenery's folder. | Required |
| | `corners` | The four corners of the photograph's rectangle, `x0 y0 x1 y1 ...` in the image's pixels, for the perspective. | Optional |
| | `name` | The name a tool shows. | Optional |
| | `outline` | The stamp's outline, the polygon `x0 y0 x1 y1 ...` in the image's pixels. | Optional |
| | `background` | The points picked on the image's background, `x0 y0 x1 y1 ...` in its pixels: the background taken out. | Optional |
| | `selection` | What a point of the background takes out: `area` - the pixels like it joined to it, `colour` - the pixels like it over the whole image. Written with `background`. | Optional |
| | `tolerance` | How far a pixel's colour may be from a point's to be taken out with it, 0 (the same colour) to 1 (black and white). Written with `background`. | Optional |
| | `feather` | The outer share of the tolerance the cut fades over, 0 to 1. Written with `background`. | Optional |
| | `alpha_cut` | The image's transparency under which a pixel is not drawn, 0 to 1. Default `0.5`. | Optional |
| `<decal>` | `id` | The decal's name, unique in the scenery (`decal#<n>`). | Required |
| | `name` | The name a tool shows. | Optional |
| | `stamp` | The stamp's `id`. | Required |
| | `position` | Its centre, `x y z` in metres, in the world's frame. | Required |
| | `rotation` | Its rotation, `x y z` in degrees. Default `0 0 0`. | Optional |
| | `size` | The size of its box in metres: `x` and `z` across the surface, `y` its depth. | Required |
| | `colour` | The tint `#rrggbb`. Default `#ffffff`. | Optional |
| | `opacity` | The opacity, 0 to 1. Default `1`. | Optional |
| | `normal_fade` | How much the decal fades where the surface turns away from it, 0 to 1. Default `0`. | Optional |
| | `range` | The distance [m] within which the decal is drawn. Default `150`. | Optional |

A decal lies in the sector whose file holds it; a decal moved into another sector moves to that sector's file. The stamps' images are lossless (PNG); a stamp has no normal map.

### 4.9. References

A sector's references stand in `<references>`, the last of its file: pictures laid on planes, which an editing tool shows to lay the scenery out by - an orthophotomap under the terrain, a photograph of a station standing beside it, a drawing of a track layout. They are the tool's aid: a game never reads them and an export leaves them out; they change no build of the sector. A reference is in the file of the sector its `position` lies in; moved into another sector, it moves to that sector's file. A sector may have many.

| Attribute | Meaning | Requirement |
|---|---|---|
| `id` | `reference#<n>`, unique in the scenery. | Required |
| `name` | The name the tool shows; without it, the `id`. | Optional |
| `uri` | The picture (below). | Required |
| `position` | The plane's middle, `x y z` in metres, in the world's frame. | Required |
| `rotation` | The plane's rotation about its middle, `x y z` in degrees. Default `0 0 0`. | Optional |
| `size` | `width height` in metres: the plane's size along its own X and Z. | Required |
| `opacity` | How opaque the picture is drawn over the scenery, 0 to 1. Default `0.5`. | Optional |
| `visible` | `false`: not shown, kept in the scenery. Default `true`. | Optional |

With no rotation a reference lies flat, north up, as the terrain's images (6.3): the picture's top towards +Z (north), its right towards -X (east - the world's X grows west). `rotation="-90 0 0"` stands it up, read from the south.

| `uri` | The picture |
|---|---|
| `scenery://<path>` | A picture file of the scenery's folder (PNG, JPEG, WebP), its path relative to the folder: `scenery://references/station.jpg`. A path leading out of the folder (`..`) is refused; a file outside the folder is copied into it first. |
| `http://...`, `https://...` | A picture on the web (PNG, JPEG, WebP). The tool downloads it into its own cache, never into the scenery's folder. |
| `ortho://<square>` | The orthophotomap of a square of the grid, by the square's id: `ortho://PL92-E0437-N0702` - the Polish Geoportal's, of a square of the PUWG 1992 grid, 1024 px over its 1024 m (1 px = 1 m). The tool downloads it into its own cache. |

An importing tool may add an `ortho://` reference of each square it imports: lying flat at the square's lowest ground, `size` the square's, its middle the square's.

## 5. `<param>`

A model's value other than its own attributes (4.2), and a built element's parameter outside its kind's schema, is written as `<param name="..." value="..."/>` inside the element.

| Parameter | Element | Meaning |
|---|---|---|
| `shoreline_seed` | `water` | The seed of the shoreline's shape. |
| `light_mode` | a generated building (`model`) | When its windows light: `daylight` or `hours`, as a light layer's `light_mode` (MODEL_FORMAT 4.6). Default: the generating tool's rule of the building. |
| `light_threshold` | a generated building (`model`) | The ambient light level below which its windows light (MODEL_FORMAT 4.6); `0` never. Default: the generating tool's rule. |
| `light_hours` | a generated building (`model`) | The hours its windows light within, `from to` - two numbers, the range may pass midnight (MODEL_FORMAT 4.6). Default: the generating tool's rule. |

## 6. A sector's models file

`sectors/<id>.glb` holds the meshes of the models generated in the sector from the source data (those without `asset`), in glTF 2.0:

- a node for each model, at its frame in the sector's own coordinates (from the sector's corner) - its origin and its turn: a building's footprint's middle on its ground, turned so the footprint's axis is its +Z - holding its mesh in that frame; the node's `extras` have `source`, the model's `id`; a model's `position` and `rotation`, when not given, are its node's;
- a building with parts is one model, its parts in its mesh, under the building's `id`; its node's `extras` have its windows' rule too: `light_mode`, `light_threshold`, `light_hours` and their light, `light_color` - linear, white of its intensity (MODEL_FORMAT 4.6) - all its lit windows together, its `<param>`s (5) in their place, and `light_window_colours`, its lit windows' colours: an object of a colour's name - `warm` (a home's bulbs), `neutral_white`, `cold_white`, `red`, `tv_blue` (a television's) - to its share of the windows, 0 or more (the shares need not add up to 1, each is a share of their sum; a colour left out has 0; each window's colour picked of the shares by the generating tool; of none, or of no share above 0, every window `warm`), e.g. `{"warm": 0.6, "neutral_white": 0.25, "cold_white": 0.13, "red": 0.01, "tv_blue": 0.01}`; a model of none is never lit;
- a mesh's primitive for each page of the scenery's atlas it is laid on; the material's `extras` have `page`, the page's material's name (1: `<pack>://<page>`) - the file embeds no texture;
- a model cut by a sector's edge has its piece in the models file of each of its sectors, under the same `id`;
- a sector of no generated model has a file of the root node alone.

A page of the buildings' atlas is a material file of the atlas' pack, a copy of the base pack's of its part with its textures; it has its colour, its ORM, a walls page its normal map and its light mask - grey to white where a window lights, of the window's intensity, the model format's light layer (MODEL_FORMAT 4.6) of the page: a building's walls light there while its rule says, in its light - each window of one of its colours (`light_window_colours`) -, the rest never.

A tool draws a model as its mesh placed by its `position` and `rotation`; a game takes the scenery's export, in which the models are baked into the sectors' data.

A model the source data stands as an asset (a lamp, a tree, a pole, a bench, a platform's canopy) is a `<model asset>` of its own in the sector's `<models>` of no `file`, written out whole: the generating tool adds the ones a sector's file does not have and keeps the ones it has as they are. Its `id` is its element's; an element of several such models gives the next ones `#1`, `#2`...

### 6.1. A sector's placements file

The models of a line or an area - a fence's spans, a square's planters - stand in a placements file of their kind, `sectors/<id>.<kind>.glb`, bound by `<models file asset>`: a glTF node each, of no mesh, at the model's place and turn in the sector's own coordinates; its `extras` have `source`, its `asset` (the reference of 4.2) when it is not the file's, its `painting`, its `range` - a number, the distance [m] from the camera within which the model is drawn; without it the model has no limit of its own - and its `channels` - an object: a channel's name -> the value the instance's channel starts with, as text, as a model's `<channel>` (4.2), e.g. `{"light_mode.lamp": "daylight"}`; without it the channels keep the asset's own values. The file is generated whole with its element; it holds no change of its own.

### 6.2. A sector's roads file

`sectors/<id>.roads.glb`, bound by `<roads file>`, is the mesh of the sector's roads and junctions baked of its `<roads>` (4.5): carriageways, shoulders, junctions' surfaces, lines. A glTF node for each 128 m square of the sector holding any of them, in its own coordinates; a primitive for each page of the scenery's roads' atlas, the material's `extras` have `page`, the page's material's name (1) - the file embeds no texture. The file is baked whole at every change of the sector's roads; it holds no change of its own.

### 6.3. A sector's terrain files

A sector's terrain files lie in the scenery's folder, bound by `<terrain>` (4.6):

- `sectors/<id>.heightmap.exr` and `sectors/<id>.sculpting.exr`: OpenEXR, scanline, one 32-bit float channel named `Y`, ZIP compression (lossless);
- `sectors/<id>.painting.png`: PNG RGBA8. R - the base texture's id, G - the overlay's id, B - the blend, A - the flags: bit 0 a hole, bit 1 navigation, bit 2 autoshader. The texture ids are those of the scenery's terrain atlas.
- `sectors/<id>.repainting.png` (optional): PNG RGBA8; R = 255 where the hand painted nothing. The drawn painting is `painting`, its pixels whose R is not 255 taking R, G and B from `repainting`; the flags (A) are always `painting`'s - `repainting`'s A is unused (0).

All images have north up and east to the right; pixel (0,0) is the north-west corner. 1 px = 1 m, and a side of the image is the sector's size: 1024 px.

### 6.4. Far terrain

`far/<name>.glb`, bound by `<far file>` (2), is the mesh of a block of sectors' terrain seen from afar: a simplified height mesh in the world's frame (6.3), in metres. The ground's colour and normals are in two maps embedded in the file - the glTF's textures are in it, not in separate files. The block's sectors are listed by `sectors`. The file is derived whole from the terrain of those sectors and holds no changes of its own.

### 6.5. A sector's biome masks

`sectors/<id>.biome.<biome id>.png`, bound by `<biome id file>` (4.7), is one biome's mask: PNG 8-bit grayscale, a side in pixels equal to the sector's size in metres (1024 px for a 1024 m sector), a pixel every 1 m over the sector's square, north up and east to the right as the terrain's images are, on the same grid as the painting (6.3). Each pixel is the biome's density, 0 to 255: the chance that an instance of the biome grows on the pixel, 0 growing nothing. A biome has one channel of its own per pixel, so trees, grass and flowers are painted independently on the same ground.

A biome mask of no density (all of whose pixels are 0) is not written: its file and its `<biome>` element vanish.

## 7. Writing

A tool writing a scenery behaves deterministically:

- every sector of the scenery has its `<sector>` in `scenery.xml` and its file (`sectors/<id>.xml` by default), which binds its models file (`<models file>`) - of no change, its binding alone;
- an existing sector keeps the file the index names;
- a sector the scenery no longer has loses its files and its entry in the index;
- a file of the sectors' folder that neither the index nor a sector's file names, and a named file that is missing, are errors a tool reports;
- an element is written in the file of every sector holding a piece of it;
- an element's attributes after `id` are written in alphabetical order;
- a file the tool writes is valid against [scenery.xsd](scenery.xsd);
- a file whose content has not changed is not written again;
- a sculpting holding only zeros is not written: its file and its `<sculpting>` vanish;
- a repainting with no painted pixel is not written: its file and its `<repainting>` vanish;
- a biome mask of no density (all of whose pixels are 0) is not written: its file and its `<biome>` element vanish;
- a biome removed from the scenery's definitions loses its masks and its elements in every sector;
- a reference (4.9) and a map (2.1) are never exported.

## 8. Examples

- [examples/scenery.xml](examples/scenery.xml) — an index: a scenery's meta (title, licence, excerpt, description, periods, tags), an author, a railway line, a place, a block's far terrain, stamps (one with its background taken out), maps and labels, and a sector.
- [examples/sector.xml](examples/sector.xml) — a sector's file: its models file and a placements file, generated models' changes (a building's windows lit by the hours), models of an asset (their channels, a prefab's parameters, a painting), roads and a junction, platforms, a lake, tracks of a railway line and of none, the catenary in sections, the terrain, biome masks, decals and references.
