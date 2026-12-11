# Object description — asset.xml and prefab.xml

Status: draft specification, format 1. Schema: [asset.xsd](asset.xsd) (XML Schema 1.0), its types shared with the scenery's description in [common.xsd](common.xsd).

## 1. Scope

An object of the data package - a building, a lamp, a platform, a vehicle - is a folder. The folder holds the object's glTF models, its textures and sounds, and one description, `asset.xml`. A prefab - an object assembled by a script of other objects - is a folder with `prefab.xml` and its Lua script.

`asset.xml` is the only source of an object's meaning, and it describes the object whole: its models, the meaning of their nodes, lights, interactive parts, collisions, levels of detail, emitters, sounds, water drainage, heat sources, the meaning of materials and clips, paintings, photo projections, light layers, channels and metadata; of a vehicle also its variants, physics, cabs, roles, fittings, sound events and liveries.

The glTF gives only geometry: the node hierarchy and names, transforms, meshes, UV, skins and morph targets, PBR materials, textures, animation keyframes and the structure of levels of detail. The description is bound to the glTF by one key: a node by its path from the model's root (e.g. `Lyd1/Exterior/Flap_F_L`), a material and a clip by their names. `semantic_id` is a meaning, never a key of the binding.

The datapack the game reads is built from the glTF and `asset.xml`: the build writes the description's meaning into the glTF of the package in the form of the [model profile](MODEL_FORMAT_EN.md) and the [vehicle profile](DRAFT_VEHICLE_FORMAT_EN.md). The game never reads `asset.xml` or the source glTF.

The names of attributes and elements are the profiles' keys, verbatim: one vocabulary serves the glTF extras and the XML. The meaning of a key, its units and its ranges are those of the profile; this document gives where the key stands in the XML.

## 2. Files

| File | Place | Content |
|---|---|---|
| `asset.xml` | `<object folder>/asset.xml` | The object's description, root `<asset>` |
| `prefab.xml` | `<workspace>/<name>/prefab.xml` | A prefab's description, root `<prefab>` |
| Lua script | beside `prefab.xml` | The prefab's script, named by `prefab.xml` |

A file is XML 1.0 in UTF-8. Paths of the folder's files are relative to the folder and use `/`. Paths of sources (exports of the modelling program) are relative to the sources directory the editors are set to.

### 2.1. Conventions

The description is the profile's JSON data written as XML by these rules:

| Rule | JSON | XML |
|---|---|---|
| R1 | An object with scalar keys | An element; each scalar (text, number, bool) an attribute of the same name; bools `true` / `false` |
| R2 | An array of numbers | One attribute, numbers separated by single spaces: a vector `x y z`, a linear colour `r g b`, a range `min max` |
| R3 | An array of strings with no spaces (ids, epochs, views, variants, roles) | One attribute, space-separated |
| R4 | A nested object | A child element named by the key, e.g. `<light_control source="…"/>` |
| R5 | An array of objects | Repeated child elements of a singular name: `author`, `entry`, `axle` |
| R6 | A map by keys | Repeated elements carrying the key as an attribute: models by `key`, nodes by `path`, materials and clips by `name`, variants by `key`, OSM tags as `<tag k="…" v="…"/>`, light layers by `slot`, painting materials by `material` |
| R7 | An array of 2D points | One attribute, `x y` pairs flattened; 3D points (`coupled_pose`) as `x y z` triples |

Children stand in the order of the schema. Every part not marked as required may be left out; a missing attribute has the profile's default.

### 2.2. Units

| Quantity | Unit |
|---|---|
| Length, position, size | m |
| Angle | rad; attributes ending `_deg`, `rotation` of an added node and a driver's `angle` in degrees |
| Time | s; `update_time` in ms |
| Colour | linear RGB (`r g b`) or RGBA, components 0 to 1 |
| Light intensity | cd (`point`, `spot`), lx (`directional`) |
| Temperature | °C |
| Area | m² (`catchment_m2`) |

## 3. glTF and the description

| Data | Where it is |
|---|---|
| Node hierarchy and names, transforms, meshes, UV, skins, morph targets | glTF |
| PBR materials (factors, textures), textures, images | glTF |
| Animation keyframes | glTF |
| Structure of levels of detail: which nodes are the lower levels of which (`MSFT_lod`); the level nodes are not in the node hierarchy otherwise | glTF |
| Empties placing collision shapes and anchors | glTF (or `<added>`, 7.1) |
| Meaning of nodes, materials and clips | `asset.xml` |
| Lights, light layers, parts, collisions, emitters, sounds, drainage, heat sources | `asset.xml` |
| LOD distances and hysteresis, automatic LOD, levels removed | `asset.xml` |
| Paintings, photo projections, variants, channels, metadata | `asset.xml` |
| A vehicle's physics, cabs, roles, fittings, sound events, liveries | `asset.xml` |

The profiles' extras and extensions in a source glTF are an authoring convention. An editor reads them once, when it imports a model, as the first description of the object:

| In the source glTF | Into |
|---|---|
| `asset.extras`: `forward_axis`, `left_axis`, `up_axis`, `t3d` | `<axes>`, `<t3d>` of the model |
| `asset.extras`: `osm`, `osm_element`, `geo`, `epochs` | `<osm>`, `<geo>`, `<meta epochs>` |
| `node.extras` (but the keys below) | `<node>` |
| `KHR_node_visibility` | `<node visible>` |
| `KHR_lights_punctual` and the light keys of the light's node | `<light>` |
| `interaction` with the node's `rotation_control` / `translation_control` | `<part>` |
| `smoke_source` | `<emitter>` |
| `drip_line`, `water_outlet`, `heat_source` | `<drip_line>`, `<water_outlet>`, `<heat_source>` |
| `OMI_physics_body`, `OMI_physics_shape` and the body node's `semantic_id` | `<collision>` |
| `lod_distances_m`, `lod_hysteresis_m` (in place of `MSFT_screencoverage`) | `<lod>` |
| `material.extras` | `<material>` |
| `animation.extras` | `<animation>` |

After the import the description is the object's meaning. A later export of the glTF changes its geometry only; what its extras say is not read again. Sounds and paintings exist only in the description: the build writes them into the package as `KHR_audio_emitter` and `KHR_materials_variants`.

## 4. Root `<asset>`

```xml
<asset format="1" type="dynamic" class="rail_vehicle">
  <meta/> <osm/> <geo/> <channels/> <models/> <paintings/> <photos/>
  <variants/> <vehicle/> <liveries/> <imports/>
</asset>
```

| Attribute | Value | Requirement |
|---|---|---|
| `format` | Version of this format: `1`. | Required |
| `type` | `static` (placed in the world) or `dynamic` (moving). | Optional; `static` by default |
| `class` | The kind of a dynamic object, a name the game registers, e.g. `rail_vehicle`, `road_vehicle`. | Optional |

`<models>` is required; the other children are optional, in the order above.

## 5. Metadata

### 5.1. `<meta>`

| Attribute | Value |
|---|---|
| `title` | Title. |
| `license` | Licence, an SPDX identifier. |
| `started`, `modified` | When the work started and when the description was last changed, `YYYY-MM-DDThh:mm:ss`. |
| `<excerpt>` | A short description, one line of text. Optional. |
| `<description markup="plaintext|markdown">` | A long description, text of any length, plain or in markdown (default `plaintext`). Optional. |
| `<period epoch year year_start year_end name preset/>` | A railway period of the object, repeated: an epoch `I` … `VI` (profile 4.1), or years - `year`, or from `year_start` to `year_end` (either may be open); `name` names the period. The attribute `preset` names the era preset the scenery is built with (`scenery.xml` only). No `<period>` means every epoch. |

`<authors>` is a sibling of `<meta>` in the root `<asset>` (not inside `<meta>`) and holds `<author name email roles/>` repeated: an author, its e-mail and its roles (`model`, `textures`, `physics`, `sounds`, `photos`, `other`). Title, authors and licence make the package glTF's XMP packet (`KHR_xmp_json_ld`).

`<tag k v/>` repeated, after the authors: the description's own facts of a key and a value each, e.g. `<tag k="region" v="Kaszuby"/>`; a key stands once.

### 5.2. `<osm>` and `<geo>`

`<osm element="way/169274682">` with `<tag k v/>` repeated: the OSM tags describing the object and the OSM element it is (profile 4.2). `<geo lat lng elevation heading/>`: the position and orientation of the model's origin (profile 4.3); `lat` and `lng` are required.

## 6. Channels

`<channels>` defines every channel the object names: the instance's own (`part.<id>.position`, `headlight.front.left.level`), the world's it reads (`weather.rain`, `clock.minute`) and the simulation's (`axle.0.angle`). Everything else refers to a channel only by its name, in a `source` attribute (`light_control source="…"`).

```xml
<channels>
  <channel name="part.door.left.0.position" type="number" default="0" min="0" max="1" title="Left door"/>
  <channel name="axle.0.angle" type="number" default="0" unit="rad"/>
</channels>
```

| Attribute of `<channel>` | Value | Requirement |
|---|---|---|
| `name` | The channel's name, dot-separated segments. | Required, unique |
| `type` | `number`, `integer`, `bool`, `text` or `vec3`. | Required |
| `default` | The value before the channel's first update, of the channel's type. | Optional |
| `min`, `max` | The range of a number. | Optional |
| `unit` | The unit, e.g. `rad`, `m`. | Optional |
| `title` | A name shown to a person. | Optional |

A control of the profile (`light_control`, `rotation_control`, `playback`, `sound_control`, `smoke_source`, `heat`, `heat_source`) of a `source` takes the value before the channel's first update of the channel's `default`, and leaves its own `default` out - but a control whose value before the first update differs from the channel's (window glows lit, the lights of the same channel off) keeps its own `default`. A control's `default` without a `source` is its constant value (e.g. `smoke_source`, `heat`).

## 7. Models

`<models>` holds `<model>` repeated, at least one.

| Attribute of `<model>` | Value | Requirement |
|---|---|---|
| `key` | The model's key in the object: `model` of a one-model object; a vehicle's `exterior`, `low_poly_interior`, `cab_<n>`. | Required, unique |
| `file` | The model's glTF in the folder; none while the model is read of its source (`import`), not yet put into the folder. | Optional |

The model's children, in this order:

| Element | Content |
|---|---|
| `<sources origin>` with `<source kind id sha256 file/>`, in it `<param name value/>` repeated | The model's sources, each of a kind `kind` (once): `gltf` - an export made elsewhere (Blender), `t3d` - a game's T3D/E3D model, `osm` - an OSM building (built of the best there is of it). `id`: a file source's file (`gltf` in the sources directory; `t3d` its path in the game's data, of no extension) or a remote one's identifier (the building's OSM element, `way/123`). `origin`: the kind of the source the model was taken of, refreshed and imported anew of by default (`gltf` of none). An export `gltf` the editor only reads, never writes; a model built of another source it writes as `file` (a glTF in the object's folder). `sha256`: the hash of the glTF the model was taken of. `<param>`: the options the source was imported with, each by its name `name` (a text `value`), to be imported anew with the same; an `osm` source's `model` - what it is built of, `mesh` (a 3D mesh), `lod2` (a LoD2 model) or `osm` (OSM's tags), of none the best there is. The header (`osm_element`, `<t3d>`) never tells a source. |
| `<axes forward_axis left_axis up_axis/>` | The axes the model stands along, `+X` … `-Z` (profile 4.1). |
| `<t3d model skins textures/>` | T3D/E3D origin (profile 4.5): the game's model, the slot names in index order, the scenery node's textures. |
| `<node>`, `<added>` | Nodes' meaning (7.1). |
| `<lod>`, `<auto_lod>`, `<levels_removed>` | Levels of detail (7.2). |
| `<material>` | Materials' meaning (7.3). |
| `<animation>` | Clips' meaning (7.4). |
| `<light>`, `<light_layer>` | Lights and light layers (7.5). |
| `<part>` | Interactive parts (7.6). |
| `<collision>` | Collision shapes (7.7). |
| `<emitter>` | Particle emitters (7.8). |
| `<sound>` | Sounds (7.9). |
| `<drip_line>`, `<water_outlet>`, `<heat_source>` | Water drainage and heat (7.10). |

### 7.1. Nodes

`<node path="…">` gives the meaning of the glTF node at `path`. A value lives in one place: a node's light, part, emitter, sound, collision, drainage, heat source and LOD are their own elements, not attributes of `<node>`.

| Attribute of `<node>` | Value (profile section) |
|---|---|
| `path` | Path from the model's root, node names joined by `/`. Required, unique in the model. |
| `semantic_id` | Function of the node (4.1, vehicle §3). |
| `visible` | Default visibility, `KHR_node_visibility` (4.9); `true` by default. |
| `view_filter` | Views the subtree is drawn in: `external`, `cab`, `passenger`, `reflection`, `shadow`, `editor` (vehicle §10). |
| `variants` | Model variants the node is drawn in (4.5). |
| `visibility_range` | Distances `begin end` [m] the node is drawn within. |
| `replacable_texture` | Replaceable texture slot of the node (4.5). |
| `billboard` | `camera` or `vertical` (vehicle §7). |
| `repeat`, `repeat_pitch`, `repeat_axis`, `repeat_count`, `repeat_fit` | Repeated part (4.15). |
| `wheel_radius` | Rolling radius of the wheels [m]. |
| `gauge` | Track gauge [m]. |
| `mass_kg` | Mass of a moving member [kg]. |
| `joint`, `joint_limit_deg` | Joint kind of a rig member (e.g. `hinge`) and its limits `min max` [°]. |
| `physics_body`, `physics_hint` | Body kind of a simulated member (e.g. `rigid`) and a hint for its rig (e.g. `bone_chain`). |
| `coupled_pose` | A chain's pose when coupled, one `x y z` per member, flattened. |
| `source` | Provenance of the modelled data: drawings, photos, measurements. |
| `light_id`, `light_color`, `light_state`, `light_mode`, `light_threshold`, `light_hours` | A light mesh's membership in a light group and its mode (4.6). |
| `light_ambient` | The light mesh is lit by the light of the surroundings below `light_threshold`, as in the mode `daylight`. |

| Child of `<node>` | Value (profile section) |
|---|---|
| `<visibility_control source equals/>` | Visibility by a channel (4.9). |
| `<rotation_control/>` or `<translation_control/>` | Motion by a channel of a node no one operates: an axle, a step, a mirror, a wiper (4.16). Attributes `source`, `axis`, `scale`, `offset`, `default`, `limits`, `time`, `easing`. |
| `<cab_control kind function stand axis mmd range_deg range_m rest/>` | A cab's control as modelled: its kind (`lever`, `switch`, `wheel`, `valve`, `lamp`…), its function in words, its stand (`A`, `B`), its axis, the legacy animation kind (`rot`, `mov`), its travel `min max` in ° or m and its rest position. |
| `<light_control source default/>`, `<light_blink period ratio/>` | A light group's control and blinking, on a light mesh with `light_id` and no light (4.6, 4.7.1). |
| `<pantograph/>` | Pantograph kinematics (vehicle 9.1); `animation` names a clip, `contact_node` is a node path, `height_to_time` is pairs `height time`. |
| `<ik/>` | Two-bone chain (vehicle 9.2); `root`, `middle`, `tip` are node paths. |
| `<e3d>` | The submodel's own records of the `.e3d` the model was made of, kept for the model to be written as that file again (any elements and attributes, `asset.xsd` `sourceRecords`). |

`<node path="">` (an empty path) is the model's root.

A node carrying a light is described by its `<light>`; the keys a `<light>` does not define (`light_ambient`, `light_state`) may stay on its `<node>`. A node a person operates is a `<part>`, which carries its control; a node moved by a channel only carries its control on `<node>`. Each node's controls are in one place.

`<added name parent position rotation>` adds an empty node: `name` under the node `parent` (the root of none), at `position` [m] and `rotation` (Euler X Y Z [°]) in the parent's frame. It takes every attribute and child of `<node>` but `path`. Its path is `parent/name`; other elements refer to it by that path.

### 7.2. Levels of detail

| Element | Value |
|---|---|
| `<lod node distances_m hysteresis_m/>` | The distances [m] each level of the node's `MSFT_lod` gives way to the next from, and the margin [m] they switch within. `distances_m` has one number per lower level. |
| `<auto_lod enabled mode levels reduction least_triangles first_distance/>` | Levels made of the model's meshes: whether they are made, `nodes` (nodes of lower levels) or `meshes` (each mesh's own levels), how many at most, the share of triangles each takes off the one before, the least mesh given levels [triangles], the distance of the first level [m]. |
| `<levels_removed node names/>` | Levels of the node's `MSFT_lod` taken out, by their nodes' names. |

### 7.3. Materials

`<material name semantic_id replacable_texture>`: the glTF material `name`, its function (4.1) and its replaceable texture slot (4.5). Children:

| Child | Value (profile section) |
|---|---|
| `<weather>` with `<wet porosity roughness>`, `<runoff flow speed density min_slope/>`, `<snow max_slope>` | Response to weather (4.10.2). `flow` is `slope` or the path of a direction texture. |
| `<heat temperature source default>` | Surface temperature (4.11.1). |
| `<display type style size/>` | A display (4.17); `type` and `style` are lists of names, the most particular first; `size` in px. |
| `<e3d_material_file>` | The `.mat` file of the game's the material was made of, kept for it to be written again as it was (`sourceRecords`). |

Attributes of a material made of an `.e3d`: `e3d_material` (its name in the model), `external_texture` (a texture of the game's data it is drawn of, by its path there).

A mask (`<mask file texCoord/>` in `<wet>`, `<snow>`, `<heat>`) is a texture file of the folder, sampled in linear space. The build puts it into the package glTF.

### 7.4. Clips

`<animation name semantic_id>` with `<playback mode source input time default speed/>` (4.9): the glTF clip `name`, its function and how a channel plays it.

### 7.5. Lights and light layers

Every element of a model (light, emitter, sound, drip line, water outlet, heat source) stands either on a node of the glTF or on a node it adds:

| Attribute | Value |
|---|---|
| `node` | Path of the node the element is on. |
| `name`, `parent`, `position`, `rotation` | A node the element adds, as `<added>` (7.1). |

`<light>` is a whole light definition (4.7):

| Attribute | Value | Default |
|---|---|---|
| `type` | `point`, `spot` or `directional`. | `point` |
| `color` | Linear `r g b`. | `1 1 1` |
| `intensity` | cd; lx of `directional`. | `1` |
| `range` | m; none is infinite. | — |
| `inner_cone`, `outer_cone` | Cone angles of a `spot` [rad]. | `0`, `π/4` |
| `light_shape`, `area_size` | `area` and its size `x y` [m] (4.7). | point |
| `light_id`, `light_mode`, `light_threshold`, `light_hours` | Light group and mode (4.6, 4.7.1). | — |
| `light_attenuation`, `light_angle_attenuation`, `light_shadows`, `light_glare` | Falloff, shadows, glare (4.7). | engine |

Children: `<light_control source default/>`, `<light_blink period ratio/>`.

`<light_layer slot>` is a light layer of the model's paintings (4.6): the surfaces of the replaceable texture slot `slot` are lit by each painting's light texture, in the painting's tint (section 8). `light_id`, `light_mode`, `light_threshold`, `light_hours` and the children `<light_control>`, `<light_blink>` put it into a light group and give its mode.

### 7.6. Interactive parts

`<part node>` is a node a person operates (4.14, vehicle §5): `<interaction caption states operation target time/>` (required) and the part's motion, `<rotation_control/>` or `<translation_control/>`. The part's id is its node's `semantic_id` as the profile reads it.

### 7.7. Collisions

`<collision node kind center size motion semantic_id/>` (4.12): a shape in the frame of the node `node`.

| Attribute | Value | Default |
|---|---|---|
| `kind` | `box`, `convex` (the node's mesh's hull) or `mesh` (the node's mesh). | `box` |
| `center`, `size` | A box's centre and full size [m]. | `0 0 0`, — |
| `motion` | The body's motion: `static`, `kinematic` or `dynamic` (`OMI_physics_body`). | `static` |
| `semantic_id` | The body's role, e.g. `vehicle.collision.body`. | — |

### 7.8. Emitters

`<emitter>` with `<smoke_source rate max_particles lifetime speed cone_angle size growth acceleration drag inherit_velocity material source default/>` (4.8).

### 7.9. Sounds

```xml
<sound name="Bell" parent="Station" position="-3.1 3.0 5.8" audio="sounds/bell.ogg">
  <source gain="1.0" loop="true"/>
  <emitter type="positional" gain="0.8">
    <positional distanceModel="inverse" refDistance="2" maxDistance="80" rolloffFactor="1"/>
  </emitter>
  <sound_control source="bell.0.ringing" play="nonzero"/>
</sound>
```

`audio` (required) is the sound file of the folder, OGG Vorbis or WAV. `<source gain loop/>` and `<emitter>` with `<positional coneInnerAngle coneOuterAngle coneOuterGain distanceModel refDistance maxDistance rolloffFactor/>` are those of `KHR_audio_emitter`; `<sound_control source default play/>` is required (4.13).

### 7.10. Water drainage and heat

| Element | Attributes (profile section) |
|---|---|
| `<drip_line>` with `<edge a b outward/>` repeated | `catchment_m2` (required), `material`, `source` (4.10.3). Edges in the node's frame. |
| `<water_outlet>` | `catchment_m2` (required), `diameter`, `speed`, `material`, `source` (4.10.3). |
| `<heat_source>` | `shape` (`sphere`, `box`), `radius`, `size`, `falloff`, `temperature` (required), `source`, `default` (4.11.2). |

## 8. Paintings

A painting is a variant of the model's materials, its own colour set (4.5). The first painting draws the model. Scenery and prefabs name a painting by its `name`.

```xml
<paintings>
  <painting name="photo" source="station/export/skins/photo">
    <material material="Walls" base_color="skins/photo/walls_base_color.png" normal="skins/photo/walls_normal.png" normal_strength="-0.7"/>
    <light layer="walls" tint="0.8627 0.5282 0.098 1" blend="0.3" brightness="0.58"/>
  </painting>
</paintings>
```

| Element / attribute | Value |
|---|---|
| `painting name` | The painting's name. Required, unique. |
| `painting source`, `sha256` | The skin export it was taken of and its SHA-256. |
| `painting index_line` | The line of the game's skins index it was made of. |
| `material material` | The glTF material the textures replace; `base_color`, `orm`, `normal` files of the folder, `normal_strength` the normal map's multiplier. |
| `light layer` | A light layer (7.5) in this painting: `tint` linear RGBA, `blend` 0 to 1 the share of the tint over the coloured places, `brightness` 0 as the colour is, −1 black, above 0 brighter. |

## 9. Photos

The photos a painting was made of and how their parts were projected on the model's faces.

| Element / attribute | Value |
|---|---|
| `photo file` | The photo in the folder. |
| `part points` | A region of the photo: its outline, `x y` pairs [px]. |
| `part corners` | Indices of the outline's four corners among `points`. |
| `part tile` | A part repeated over a face: the tile's width and height [m]. |
| `projections painting` | The projections of the painting named. |
| `projections size` | The size [px] of the painting's textures painted of photos; none the model's textures' size. |
| `base material`, `file` | The colour texture of the painting's material from before its projections (a file of the folder), the photos painted over it; none - the model's colour. With no projection onto the material left, the painting's colour is it again. |
| `projection material`, `slot` | The material and the slot of the face. |
| `projection photo`, `part` | The photo and the index of its part. |
| `projection size` | The face's width and height [m]. |
| `projection outline` | The face's outline in the material's texture, UV pairs 0 to 1. |
| `projection uv` | The texture's quad the part's corners map to, four UV pairs. |

## 10. Variants

An object's variants, e.g. a building's rebuildings or a vehicle's versions. A variant chooses the models the object is made of and the model variant its nodes are drawn in.

```xml
<variants>
  <variant key="bxhpi_1676" variant="bxhpi_1676" title="Bxhpi 1676">
    <models>
      <model ref="exterior"/>
      <model role="cab_1" ref="cab_1"/>
    </models>
  </variant>
</variants>
```

| Element / attribute | Value |
|---|---|
| `variant key` | The variant's key. Required, unique. |
| `variant variant` | The model variant: nodes of no `variants` are drawn, and those whose `variants` name it. |
| `variant title` | A name shown to a person. |
| `model ref`, `role` | A model of the variant by its key, in the role (`exterior`, `low_poly_interior`, `cab_<n>`); the role is `ref` by default. A variant without `<models>` is made of every model. |

## 11. Vehicle

`<vehicle>` is a dynamic object's vehicle part. Children in this order: `<physics>` repeated, `<cabs>`, `<roles>`, `<fittings>`, `<attachments>`, `<coupler_adapter>`, `<locations>`, `<loads>`, `<cab_shake>`, `<destination_sign>`, `<sound_events>`, `<entries>`, `<includes>`, `<variants>`.

| Attribute of `<vehicle>` | Value |
|---|---|
| `physics` | Id of the default physics. |
| `pantograph_factors` | The pantographs' places and heights as the physics backend reads them. |
| `joint_cabs` | The cabs are one model: every cab number draws the same cab model. |

### 11.1. Physics

`<physics id backend file parser/>`: a physics of the vehicle by its `id` - the backend simulating it, its file in the folder and the parser of that file, e.g. `id="maszyna" backend="maszyna_mover" file="lyd1.fiz" parser="maszyna_fiz"`.

### 11.2. Cabs

```xml
<cabs>
  <cab id="cab" model="cab_1">
    <bounds min="-0.7335 0.9156 -2.4413" max="0.7335 0.9156 2.4413"/>
    <driver position="0 2.6156 0" sit_position="0.3864 2.4996 -0.3289" angle="0.5 -10"/>
    <entries>
      <entry label="upperlight_sw" node="Lyd1/Cab/Przelacznik_A_05" animation="rot" offset="-0.0694" scale="0.2" friction="0.1">
        <sound increase="switch_on.wav" decrease="switch_off.wav"/>
      </entry>
    </entries>
  </cab>
</cabs>
```

| Element / attribute | Value |
|---|---|
| `cab id` | The cab's id; a variant gives its cabs' numbers (11.7). Required. |
| `cab model` | The key of the cab's model. |
| `cab light` | The colour of the cab's light as the backend's definition writes it (nine numbers). |
| `bounds min max` | The room the camera moves in, in the cab's frame (front +Z, left +X, up +Y) [m]. |
| `driver position`, `sit_position`, `angle` | Where the driver stands and sits [m], and which way the driver looks [°]. |
| `entry label` | The control's role, a name of the backend. |
| `entry node` | The control's node, a path in the cab's model. |
| `entry animation`, `offset`, `scale`, `friction` | How the node moves: `rot` or `mov`, its offset, scale and friction. |
| `entry end_value`, `end_scale` | The value at which a variable scale reaches `end_scale`. |
| `entry numbers` | Numbers the role takes before its shape, e.g. the wagon and its value. |
| `entry type` | A button's kind, e.g. `impulse`, `toggle`. |
| `entry mmd value` | An entry of the backend not modelled yet: its key and its words. |
| `sound increase decrease` | Sounds of the control moving up and down; `<position value file/>` a sound at a position. |
| `parameters target script update_time` | A screen a script draws: its target, its script, its interval [ms] (0 the default, −1 once); `<value k v/>` the values the script is given. |

### 11.3. Roles

`<roles>` with `<role name node/>` repeated: the nodes of the exterior that move by the vehicle's motion, by role. Roles are names the game registers: `front_bogie`, `rear_bogie`, `wheels`, `wipers`, `pantographs`, `swinging` (a part hanging free on its node's origin). A role of many nodes repeats `<role>`.

### 11.4. Fittings

`<fittings>` with `<fitting/>` repeated: the fittings of the vehicle's ends (end A the front), moved by the state of their end's coupling.

| Attribute | Value |
|---|---|
| `key` | `coupler_a`, `coupler_b`, `hose_a_left`, `hose_a_right`, `hose_b_left`, `hose_b_right`. Required. |
| `kind` | A coupler's kind: `screw`. |
| `coupling_animation` | The exterior's clip played as it couples; without it the fitting moves from pose to pose. |
| `hook`, `link`, `screw`, `shackle` | A screw coupling's nodes: the hook, the link hanging on the hook's pin, the screw, the shackle laid over the neighbour's hook. |
| `hose`, `head` | A brake hose's rig and its head, a node or a bone (`Rig/Skeleton3D:b15`). |

### 11.5. Other data

| Element | Value |
|---|---|
| `<attachments>` with `<attachment model/>` | Models drawn with the body, paths in the game's data. |
| `<coupler_adapter model length height/>` | The adapter handed to a neighbour of another coupler: its model, length [m], height [m]. |
| `<locations bogies traction_motors/>` | Places along the vehicle [m] of its bogies and traction motors, ahead negative. |
| `<loads>` with `<load name model/>` | A model of each load the vehicle carries, by the load's name. |
| `<cab_shake/>` | How the cab's view shakes: `spring_stiffness`, `spring_damping`, `jolt_scale` (`x y z`), `jolt_limit`, `angle_scale` (`x y`), `engine_scale`, `engine_fade_in_rpm`, `engine_fade_in_factor`, `engine_fade_out_rpm`, `engine_fade_out_factor`. |
| `<destination_sign script parameters instancing background/>` | A destination sign drawn by a script: the script, its parameters, how its texture is shared between vehicles, its background. |
| `<entries>` with `<entry key value/>` | Entries of the backend the description does not model yet: the label and its words. |
| `<includes>` with `<include file>` | Files the backend's description includes, with their `<entry key value/>`. |

### 11.6. Sound events

```xml
<sound_event event="horn_low" offset="0.154 2.8038 -1.0572" range="200">
  <sound begin="horn_start.wav" file="horn.wav" end="horn_stop.wav"/>
  <amplitude factor="0.5" offset="0.85"/>
  <frequency factor="0.09" offset="-0.05"/>
</sound_event>
```

| Element / attribute | Value |
|---|---|
| `sound_event event` | The event, a name the backend registers (`engine`, `horn_low`, `wheel_clatter`…). Required, unique. |
| `sound_event offset`, `range` | Where it sounds in the vehicle's frame [m], how far it is heard [m]. |
| `sound begin file end` | The sound's start, its loop and its end. |
| `amplitude`, `frequency` | `factor` and `offset` of the volume and pitch: `factor × input + offset`, the input the event's quantity. |
| `axles` with `<axle place/>` | The axles it sounds at, by their places as the backend numbers them. |

### 11.7. Vehicle variants

`<vehicle><variants>` holds `<variant key>`: the vehicle part of the object's variant of the same `key` (section 10). Its `physics` attribute chooses another default physics. It may give `<physics>`, `<cabs>` and every section of 11.3 to 11.6:

- an element of a list - `physics` by `id`, a role by `name` and `node`, `fitting` by `key`, `attachment` by `model`, `load` by `name`, `sound_event` by `event` - replaces the vehicle's of the same key; `remove="true"` takes it out;
- `<physics extend="true">` lays the variant's file over the vehicle's; the parser merges them, in its format;
- a section of one element (`coupler_adapter`, `locations`, `cab_shake`, `destination_sign`) and `<entries>`, `<includes>` replace the vehicle's whole;
- `<cabs>` gives the variant's cabs: `<cab number ref/>`, the cab's number (0 the machine room, 1 the front cab, 2 the rear) and the id of the cab (11.2).

## 12. Liveries

`<liveries textures>`: a vehicle's liveries, textures of the replaceable slots put on the model from outside. `textures` is the game's skins index the liveries were taken of.

| Element / attribute | Value |
|---|---|
| `livery folder` | The folder of the livery's textures. Required, unique. |
| `livery title`, `description`, `license` | The livery's description. |
| `livery fits` | The keys of the variants it fits. |
| `livery epochs` | The epochs it ran in. |
| `livery source`, `sha256` | The export it was taken of and its SHA-256. |
| `author name email roles` | Its authors. |
| `years from to` | The years it ran in. |
| `meta` with `<tag k v/>` and `<source file title author license url/>` | Free data of the livery and the references it was made of. |
| `texture slot base_color orm normal` | A slot's textures (4.5). |
| `material slot file` | The game's material file the slot was taken of. |

## 13. Imports

`<imports>` with `<import key source model/>`: the model `key` of this description was imported from another object's description `source`, its model `model`. An editor refreshes the model of that description.

## 14. Prefab

A prefab is a folder `<workspace>/<name>/` with `prefab.xml` and its Lua script. The script places the prefab's elements by its parameters; a preset is a named set of parameters and overrides.

```xml
<prefab format="1" script="peron.lua">
  <preset name="120m">
    <parameter name="length" value="120"/>
    <override element="latarnia_peronowa_podwojna#1" hidden="true"/>
    <override element="lawka_dworzec_dwustronna_nr69#1" paintings="ral_6018"/>
  </preset>
</prefab>
```

| Element / attribute | Value | Requirement |
|---|---|---|
| `prefab format` | `1`. | Required |
| `prefab script` | The Lua script beside `prefab.xml`. | Required |
| `preset name` | The preset's name. | Required, unique |
| `parameter name value` | A script's parameter and its value, of the type the script declares: a number, `true` / `false`, a text. | Name unique in the preset |
| `override element` | The key of an element the script places, e.g. `lawka#1`. | Required, unique in the preset |
| `override hidden` | The element is not placed. | Optional |
| `override paintings` | Names of the paintings (section 8) the element is drawn in, space-separated. | Optional |

## 15. Validation

The schema checks the structure, the types, the attribute values and the keys: unique model keys, node paths, material and clip names, channel names, variant keys, painting names and livery folders; a cab's model, a variant's model, an import's model, a vehicle variant and a projection's painting naming one that exists. An editor also checks:

- every `source` names a channel of `<channels>`, of a type the control reads;
- every `node`, `parent` and node path in an attribute names a node of the model or an added one;
- a material and a clip name one of the glTF;
- an element stands either on `node` or on `name`, not both;
- the profile's ranges and rules of each key (MODEL_FORMAT_EN.md §5, DRAFT_VEHICLE_FORMAT_EN.md §15);
- one place per value: no node is both a `<part>` and a `<node>` with a control, a light's keys are on its `<light>`.

## 16. Examples

- [examples/asset_static.xml](examples/asset_static.xml) — a station building made of photos: OSM, geo, materials' weather and heat, a lamp, light layers, a chimney, a bell, drainage, a heat source, a painting and its photos.
- [examples/asset_vehicle.xml](examples/asset_vehicle.xml) — a narrow-gauge locomotive: nodes, axles, lights, parts, collisions, an exhaust, a cab's controls, physics, a cab, roles, sound events, a variant, liveries.
- [examples/prefab.xml](examples/prefab.xml) — a platform's presets.

Check a file: `xmllint --noout --schema asset.xsd asset.xml`.
