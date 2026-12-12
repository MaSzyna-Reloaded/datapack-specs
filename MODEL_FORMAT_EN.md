# Models — common glTF profile

Status: draft specification 0.6.0. Base format: glTF 2.0.

## 1. Scope and common rules

This profile describes the rules shared by static models and [dynamic models](DRAFT_VEHICLE_FORMAT_EN.md).

Custom fields defined here are placed directly in the `extras` of the relevant object. Keys describe specific data or behaviors. Standard glTF data is the source of values for geometry, materials, lights and animations.

This document defines the target contract. Implementation conformance is checked against the version given in `model_format_version`. Support for an extension in the format, the exporter and the rendering engine is verified separately during integration.

## 2. Container, coordinate system and resources

A model is stored as a valid glTF 2.0 file: `.gltf` with its resources, or `.glb`. External resource URIs are relative to the glTF file. The package contains all dependencies. A GLB file may also have external dependencies, which the packer resolves in the same way.

The profile uses meters, seconds and radians. A model has a single default scene with a single root representing the whole object. Model coordinate system: +Y up, +Z object front, +X to the left from the perspective of a viewer looking towards +Z. The exporter converts the authoring tool's coordinate system to this one. A model may also stand along other axes when its header declares them (`forward_axis`, `left_axis`, `up_axis`, 4.1); the importer then turns it into the profile's system. Without them the profile's system applies, and it stays the recommended one.

The root transform in the file is identity. The instance placement transform holds the world transform. Directional lights and cameras keep their own glTF axis conventions. Moving nodes use TRS with a correctly placed pivot. Mechanism scale is baked before export.

Geometry, hierarchy, skeletons, morph targets and clips use the corresponding [glTF 2.0](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) objects. `name` fields are for presentation in tools.

## 3. Standard representations

| Author data | Representation |
| --- | --- |
| Mesh and PBR materials | `meshes`, `materials`, `textures` |
| Transform and hierarchy | `nodes` |
| Translation / rotation / scale | `animations` with TRS channels |
| Skeleton and shape keys | `skins`, skeleton nodes, morph targets and animated `weights` |
| Optional viewpoint | glTF camera attached to a node |
| Spot, point or directional light | `KHR_lights_punctual`: `spot` / `point` / `directional` |
| Strong surface emission | `emissiveFactor`, `emissiveTexture`, `KHR_materials_emissive_strength` |
| Time-varying parameters | `KHR_animation_pointer` |
| Branch visibility | `KHR_node_visibility` |
| Levels of detail (LOD) | `MSFT_lod` on a node or material |

Every extension used in the model is listed in `extensionsUsed`. Extensions required for correct interpretation of the model are also listed in `extensionsRequired`; the importer checks them before creating an instance. When geometry variants rely on hiding parts, `KHR_node_visibility` is required. Control through pointers requires `KHR_animation_pointer`.

Levels of detail are stored with [MSFT_lod](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Vendor/MSFT_lod). The node or material that contains the extension is the highest LOD level. The `ids` array points to subsequent nodes or materials in order of decreasing detail.

The following extensions may be chosen for materials and asset distribution:

| Need | Extension |
| --- | --- |
| Glass, light transmission | `KHR_materials_transmission`, `KHR_materials_volume`, `KHR_materials_ior` |
| Clear coat, reflections | `KHR_materials_clearcoat`, `KHR_materials_specular` |
| Directional highlights, fabrics | `KHR_materials_anisotropy`, `KHR_materials_sheen` |
| Iridescence, dispersion | `KHR_materials_iridescence`, `KHR_materials_dispersion` |
| Lighting-independent material | `KHR_materials_unlit` |
| UV transform | `KHR_texture_transform` |
| KTX2/Basis Universal textures | `KHR_texture_basisu` |
| Geometry compression / quantization | `KHR_draco_mesh_compression`, `KHR_mesh_quantization` |
| Authorship and rights metadata | `KHR_xmp_json_ld` |

Extension selection is based on the [Khronos registry](https://github.com/KhronosGroup/glTF/blob/main/extensions/README.md). The list above is the feature selection for this profile. Each use follows the semantics and constraints of the corresponding extension specification.

The profile does not carry shader code or material graphs. Appearance that depends on the world state is described by parameters, e.g. the weather response in 4.10, and implemented by the renderer. Embedding GLSL programs in glTF was attempted by the `KHR_techniques_webgl` extension, which Khronos archived.

## 4. Model structure

### 4.1. Header

Example `asset` header:

```json
{
  "version": "2.0",
  "extras": {
    "model_format_version": "0.6.0"
  }
}
```


| Key in `asset.extras` | Described value | Example | Requirement |
| --- | --- | --- | --- |
| `model_format_version` | Model profile version. | `"0.6.0"` | Required |
| `osm` | Tags describing the model. | `{"natural":"tree"}` | Optional |
| `osm_element` | The OSM element the model is. | `"way/169274682"` | Optional |
| `geo` | Geographic position and orientation of the model. | `{"lat":54.3520,"lng":18.6466,"elevation":12.5,"heading":90.0}` | Optional |
| `t3d` | T3D/E3D compatibility data. | `{"skins":["body","cab"]}` | Optional |
| `forward_axis` | glTF axis the model's front faces along: `"+X"`, `"-X"`, `"+Y"`, `"-Y"`, `"+Z"`, `"-Z"`. | `"+X"` | Optional; `"+Z"` by default |
| `left_axis` | glTF axis the model's left side faces along, of the same values. | `"-Z"` | Optional; `"+X"` by default |
| `up_axis` | glTF axis the model's top faces along, of the same values. | `"+Y"` | Optional; `"+Y"` by default |
| `epochs` | The railway epochs the object belongs to (I–VI); by them and by its tags a tool picks the models for a scenery of an epoch. | `["IV","V"]` | Optional; none means every epoch |


`extras.semantic_id` on nodes, materials and animations identifies elements used by the simulation. Values are unique within the given model collection and stable across re-exports. The reference type follows from the field: `node` points to a node, `material` to a material, and `animation` to a clip. The value is always the `semantic_id` of the target object.

An identifier consists of dot-separated segments matching `[a-z0-9_]+`, e.g. `building.clock.minute`, `infrastructure.signal.0.red`, `vehicle.door.left.0`. Reserved meanings of specific paths are defined by profiles. Other paths are stable author addresses. Ordinal indices start at zero.

Standard glTF references and JSON Pointers use indices as defined by the standard. The exporter updates them when rebuilding arrays. Semantic identifiers are used to bind the model to configuration and world state.

### 4.2. Tags

A model is identified by the path of its file in the data package. Model semantics are described by tags in `asset.extras.osm`. It is an object whose keys and values correspond to OSM tags, e.g. `{"natural":"tree"}` or `{"building":"train_station"}`. Several tags may be given at once.

| Key in `asset.extras` | Described value | Example | Requirement |
|---|---|---|---|
| `osm` | Map of tags describing the model's purpose. | `{"natural":"tree"}` | Optional |
| `osm_element` | The OSM element the model is, in OSM's notation `<type>/<id>`; the type is `node`, `way` or `relation`. | `"way/169274682"` | Optional |

A model of a particular object, e.g. a station building, gives in `asset.extras.osm_element` the one OSM element that identifies it unambiguously: the outline of the building or object. A tool building a scenery from OSM finds the element's model by it and places the model in the element's stead. The tags in `osm` may describe the model more generally; the element always points to one object.

#### 4.2.1. Well-known tag sets

The table lists tag sets recognized by tools. It was derived from the categories and models in MaSzyna's `nodebank.txt` and the corresponding OSM tags.

| `asset.extras.osm` | Meaning | Group in `nodebank.txt` |
|---|---|---|
| `{"natural":"tree"}` | Tree | Małe drzewka, Duże drzewka |
| `{"natural":"shrub"}` | Shrub | Krzaki |
| `{"landuse":"grass"}` | Grass | Trawy, Trawy atlas |
| `{"building":"house"}` | Residential house | Domki |
| `{"building":"barn"}` | Barn | Stodoły |
| `{"building":"apartments"}` | Apartment block | Bloki, wieżowce |
| `{"building":"industrial"}` | Industrial building | Przemysł |
| `{"building":"train_station"}` | Station building | Dworce |
| `{"railway":"signal_box"}` | Signal box | Nastawnie |
| `{"railway":"signal"}` | Signal or indicator | Semafory i wskaźniki |
| `{"railway":"platform"}` | Platform | Perony |
| `{"railway":"buffer_stop"}` | Buffer stop | Kozły oporowe |
| `{"railway":"level_crossing"}` | Level crossing | Przejazdy |
| `{"railway":"turntable"}` | Turntable | Mosty, wiadukty, tunele, obrotnice |
| `{"barrier":"gate"}` | Gate or wicket | Bramy |
| `{"barrier":"fence"}` | Fence | Ogrodzenia |
| `{"power":"pole"}` | Power pole | Słupy nN, SN |
| `{"power":"tower"}` | High-voltage pylon | Słupy WN i NN |
| `{"highway":"street_lamp"}` | Lamp or street light | Lampy i latarnie |
| `{"man_made":"street_cabinet"}` | Technical cabinet | Obiekty elektryczne, obiekty przytorowe |
| `{"man_made":"bridge"}` | Bridge or viaduct | Mosty, wiadukty, tunele, obrotnice |

### 4.3. Geographic position

The optional `asset.extras.geo` describes the position of the model's origin and its orientation:

| Key in `geo` | Described value | Example | Requirement |
|---|---|---|---|
| `lat` | WGS84 latitude in degrees, from −90 to 90. | `54.3520` | Required when `geo` is present |
| `lng` | WGS84 longitude in degrees, from −180 to 180. | `18.6466` | Required when `geo` is present |
| `elevation` | Height in meters above mean sea level. | `12.5` | Optional |
| `heading` | Direction of the local `+Z` axis in degrees, clockwise from geographic north. | `90.0` | Optional; defaults to `0.0` |

For `heading: 0` local `+Z` points north, and for `heading: 90` east. The local `+Y` axis points up.

### 4.4. Materials

Materials are stored as standard [`material`](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#materials) objects in the `materials` array. The `primitive.material` field contains the index of the material used by the given mesh primitive. If the field is absent, the default glTF material is used. The profile does not add its own material format.

| Field in `material` | Described value | Example | Default value | Requirement |
| --- | --- | --- | --- | --- |
| `name` | Material name. | `"paint_red"` | — | Optional |
| `pbrMetallicRoughness.baseColorFactor` | RGBA base color multiplier. | `[0.8, 0.1, 0.1, 1.0]` | `[1.0, 1.0, 1.0, 1.0]` | Optional |
| `pbrMetallicRoughness.baseColorTexture.index` | Base color texture index. | `0` | — | Optional |
| `pbrMetallicRoughness.metallicFactor` | Metalness from 0 to 1. | `0.0` | `1.0` | Optional |
| `pbrMetallicRoughness.roughnessFactor` | Roughness from 0 to 1. | `0.7` | `1.0` | Optional |
| `pbrMetallicRoughness.metallicRoughnessTexture.index` | Index of the combined roughness and metalness texture. | `1` | — | Optional |
| `normalTexture.index` | Normal map texture index. | `2` | — | Optional |
| `normalTexture.scale` | Normal deviation multiplier. | `0.8` | `1.0` | Optional |
| `occlusionTexture.index` | Ambient occlusion texture index. | `1` | — | Optional |
| `occlusionTexture.strength` | Occlusion strength from 0 to 1. | `1.0` | `1.0` | Optional |
| `emissiveTexture.index` | Emissive texture index. | `3` | — | Optional |
| `emissiveFactor` | RGB emissive color multiplier. | `[1.0, 0.8, 0.6]` | `[0.0, 0.0, 0.0]` | Optional |
| `alphaMode` | Alpha channel handling: `OPAQUE`, `MASK` or `BLEND`. | `"MASK"` | `"OPAQUE"` | Optional |
| `alphaCutoff` | Fragment discard threshold with `alphaMode: "MASK"`. | `0.5` | `0.5` | Optional |
| `doubleSided` | Render both sides of the surface. | `true` | `false` | Optional |

Every texture field contains an `index` pointing to an element of the `textures` array. A `texture` element points to an image via `source` and to an optional sampling mode via `sampler`. The `texCoord` field selects the texture coordinate set; its default value is `0`.

| Texture | Channel usage | Color space |
| --- | --- | --- |
| `baseColorTexture` | RGB: base color; A: transparency | sRGB |
| `metallicRoughnessTexture` | G: roughness; B: metalness | linear |
| `normalTexture` | RGB: tangent-space normal | linear |
| `occlusionTexture` | R: ambient occlusion | linear |
| `emissiveTexture` | RGB: emissive color | sRGB |

| Use case | Encoding |
|---|---|
| Solid surface | `alphaMode: OPAQUE` |
| Alpha cutout: mesh, leaf, fence | `alphaMode: MASK`, threshold `alphaCutoff` |
| Transparency blending | `alphaMode: BLEND` |
| Optical glass | PBR with transmission / volume / IOR extensions |
| Double-sided surface | `doubleSided` |

The exporter chooses the mode matching the intended effect. Coverage transparency and optical transmission are independent material properties. A dirty window pane may combine appropriately prepared layers.

Constant surface emission is stored in the material, optionally with [KHR_materials_emissive_strength](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_emissive_strength). Illumination of the surroundings is assigned to a light attached to the corresponding node.

`emissiveTexture` is always rendered according to the material and is not used to switch lights on or off.

The material's response to weather is described by the optional `material.extras.weather` (4.10.2), and its surface temperature by `material.extras.heat` (4.11.1).

### 4.5. Replaceable textures

The model contains default glTF materials and textures. A set of replaceable textures is a map from their names to resources, e.g. `{"body":"skins/red/body.png"}`. It replaces the specified parts of the model; the others use the default textures. A slot may also give its base colour, ORM texture and normal map separately: `{"body":{"base_color":"skins/red/body_col.png","orm":"skins/red/body_orm.png","normal":"skins/red/body_nrm.png"}}`; each of them is optional, and a bare path stands for the base colour.

| Slot texture | Channel usage | Color space |
|---|---|---|
| `base_color` | RGB: base color; A: transparency | sRGB |
| `orm` | R: ambient occlusion; G: roughness; B: metalness | linear |
| `normal` | RGB: tangent-space normal | linear | The optional `asset.extras.t3d.skins` maps legacy format numbers to these names, without mixing them with glTF material numbers.

| Key in `asset.extras.t3d` | Described value | Example | Requirement |
|---|---|---|---|
| `skins` | Names of replaceable texture slots in T3D/E3D index order; index 0 corresponds to `-1`. | `["body", "cab"]` | Optional |
| `model` | The model in the game's data the model was made of, by its path in the data without its extension (`.e3d` or `.t3d`). | `"models/stacje/dworzec_olkusz"` | Optional |
| `textures` | The model's replaceable textures as a scenery node gives them: a list of slots `a\|b` or the name of a set `name,1` … `name,4`; the first draws the model, each is a painting. | `["stacje/dworzec_a", "stacje/dworzec_b"]` | Optional in a `t3d` of `model` |

A tool can build a model of `t3d.model` again of the game's data: the same model and the same textures give the same glTF.

The model's paintings, its own colour sets, are variants of its materials, [KHR_materials_variants](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_variants): a variant's name is the painting's name, and a primitive names its material in each variant. Paintings use no slots of replaceable textures. The slots serve textures put on the model from outside, e.g. operators' liveries on a vehicle.

| Key in `node.extras` | Described value | Example | Requirement |
|---|---|---|---|
| `replacable_texture` | Name of the replaceable texture of the model part represented by the node. | `"body"` | Optional; present for parts with a replaceable texture |
| `variants` | The model's variant, or a list of them, the node is drawn in, e.g. a building's rebuildings or a vehicle variant's equipment; the object chooses one variant. | `["with_chimney"]` | Optional; none means every variant |

| Key in `material.extras` | Described value | Example | Requirement |
|---|---|---|---|
| `replacable_texture` | Name of the material's replaceable texture: every surface of the material takes the slot's textures, whichever node draws it. It serves meshes joining parts of several slots, e.g. an interior with walls, benches and floor in one mesh. | `"interior_wall"` | Optional |

### 4.6. Light layers

A model may have several independent light groups, e.g. signal light chambers or vehicle lamps. Each group has a node (submodel) with a mesh of the light surfaces. Two atlases are used: the base appearance and a separate light layer. Assignment of a surface to a group follows from the node. In a scenery's generated models (SCENERY_FORMAT 6) the light layer is the atlas page's light mask, lit by the rule of the model's node (`light_mode`, `light_threshold`, `light_hours`) in its light (`light_color`); for a model of a data pack how the light atlas is referenced is still to be decided.

| Key in `node.extras` | Described value | Example | Default value | Requirement |
|---|---|---|---|---|
| `light_id` | Identifier of an independently controlled light group. | `"lamp"` | — | Required on a node with a light mesh; optional on a light's node (section 4.7) |
| `light_color` | Light color as RGB. | `[1.0, 0.0, 0.0]` | `[1.0, 1.0, 1.0]` | Optional on a node with `light_id` |
| `light_state` | Light state represented by the node's mesh: `"on"` or `"off"`. | `"on"` | `"on"` | Optional on a node with `light_id` |
| `light_mode` | When the light is on: `"manual"` - by `light_control`, and with no channel always; `"daylight"` - while the ambient light is below `light_threshold`; `"hours"` - as `"daylight"`, but only within the hours `light_hours`; `"blink"` - blinking by `light_blink`. | `"daylight"` | `"manual"` | Optional on a light mesh's node or a light's node (section 4.7) |
| `light_threshold` | Ambient light level below which a light of the mode `"daylight"` or `"hours"` is on. | `0.325` | `0.325` | Optional on a node of the mode `"daylight"` or `"hours"` |
| `light_hours` | The hours `[from, to]` of the simulation's time a light of the mode `"hours"` is on within; the range may pass midnight. | `[5, 1]` | `[0, 24]` | Optional on a node of the mode `"hours"` |
| `light_blink` | The blinking of a light of the mode `"blink"`: its period in seconds of the simulation's time (`period`) and the share of it the light is on (`ratio`, 0 to 1). | `{"period": 1.0, "ratio": 0.5}` | `{"period": 1.0, "ratio": 0.5}` | Optional on a node of the mode `"blink"` |

### 4.7. Light definitions (DRAFT)

Lights are stored with [KHR_lights_punctual](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_lights_punctual). The Blender exporter maps `POINT` to `point`, `SPOT` to `spot`, `SUN` to `directional`. The exporter is responsible for converting the author's units.

A definition contains `type`, `color`, `intensity`, optional `range`, and the angles `spot.innerConeAngle` and `spot.outerConeAngle`. `point` and `spot` use candelas, `directional` uses lux. The node transform sets position and orientation; a `spot` light shines along local −Z. An omitted `range` means infinite range, as defined by the extension.

Example of a complete glTF with a lamp:

```json
{
  "asset": {"version": "2.0"},
  "extensionsUsed": ["KHR_lights_punctual"],
  "extensions": {
    "KHR_lights_punctual": {
      "lights": [{
        "type": "spot",
        "color": [1.0, 0.9, 0.75],
        "intensity": 1200.0,
        "range": 40.0,
        "spot": {"innerConeAngle": 0.25, "outerConeAngle": 0.5}
      }]
    }
  },
  "nodes": [{
    "extensions": {"KHR_lights_punctual": {"light": 0}},
    "extras": {"semantic_id": "infrastructure.lamp.0"}
  }],
  "scenes": [{"nodes": [0]}],
  "scene": 0
}
```

This is an example of the light mechanism; the profile header is added as described in section 4.1. A plain lamp works once this data is loaded. Scenario control is described by the optional `light_control` on the node:

```json
{
  "light_control": {
    "source": "lighting.platform.0.level",
    "default": 1.0
  }
}
```

`source` points to a numeric instance channel in the range [0,1]. A default value is required. The engine multiplies the light's base `intensity` by the channel value. The dusk rule or schedule is supplied by the world. A shared light definition is instantiated with separate state for each controlled node.

A light's falloff, shadows and glare are stored in the optional `node.extras` of the light's node:

| Key in `node.extras` | Described value | Example | Default value | Requirement |
|---|---|---|---|---|
| `light_attenuation` | Exponent of the intensity's falloff with the distance: `0` none up to `range`, `2` the inverse of the distance's square. | `2.0` | engine setting | Optional on a `point` or `spot` light's node |
| `light_angle_attenuation` | Exponent of the intensity's falloff towards the cone's edge. | `1.0` | engine setting | Optional on a `spot` light's node |
| `light_shadows` | Whether the light casts shadows. | `true` | `false` | Optional on a light's node |
| `light_glare` | Whether the lit source has a glare (a star) drawn on the screen. | `false` | `true` | Optional on a light's node |

A light of a static object (a street lamp, a fixture, a backlight) stores `light_attenuation` of `2.0`. A light without the key has the falloff the engine sets.

An area light (a glowing rectangle, e.g. a strip of lamps under a shelter's roof) is stored as a `point` light with its shape in `node.extras`. A reader with no support of the shape sees a plain point light of the same intensity:

| Key in `node.extras` | Described value | Example | Default value | Requirement |
|---|---|---|---|---|
| `light_shape` | The light's shape: `"area"` - a rectangle shining along the node's local −Z. | `"area"` | a point | Optional on a `point` light's node |
| `area_size` | The rectangle's size [m]: along the node's local X and Y. | `[10.2, 1.4]` | `[1.0, 1.0]` | Optional on a node with `light_shape` |

An area light's `intensity` is in candelas as a `point` light's; its energy does not depend on the rectangle's size.

#### 4.7.1. Light group

A light's node may belong to a light group of section 4.6 by the same `light_id`, e.g. a street lamp's spots and the mesh of its lenses. A light of a group without its own `light_control` and `light_mode` is lit with the group: in its mode (the `light_mode` of a light or a light layer of that `light_id`, with its parameters), and in the mode `"manual"` by the group's `light_control`. A light of no group is lit in its own mode.

The mode is declared explicitly by `light_mode`. A light or a group with neither `light_mode` nor `light_control` is always on; the parameters of a mode other than its own change nothing.

A placed model may change a group's mode by the text channel `light_mode.<light_id>` (e.g. by a scenery or in a prefab): its value, a mode's name, takes the place of the group's `light_mode`, the mode's parameters staying the model's. So a model's lamp lit at dusk by default may in one place be always on, or off (`"manual"` with the group's `light_control` channel).

The engine does not recognise the kind of object (street lamp, notice board, signal): the rules hold for every light group. Tags of section 4.2 are metadata.

#### 4.7.2. Economical light drawing

The engine may draw lights economically. The lights of one group of an instance are then replaced by one light, determined deterministically from their definitions and their places in the model:

- position and direction are the `intensity`-weighted means;
- `intensity` is the sum, the colour the `intensity`-weighted mean;
- the cone covers the cones of every light of the group; a group with a `point` light or a cone wider than a hemisphere gives a `point` light;
- `range` is the largest range increased by the light's distance from the replacing position.

Lights without `light_id` are each drawn on their own. The author adds no data for the economical mode.

Photometric profiles are stored with the optional [EXT_lights_ies](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Vendor/EXT_lights_ies); image-based lighting resources are described by [EXT_lights_image_based](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Vendor/EXT_lights_image_based). Their use requires declared support in the processing pipeline.

### 4.8. Smoke and other emitters (DRAFT)

The emitter position is represented by a node. Local +Y defines the initial direction. `node.extras.smoke_source` describes a specific particle effect:

```json
{
  "semantic_id": "building.chimney.0",
  "smoke_source": {
    "rate": 12.0,
    "max_particles": 400,
    "lifetime": [3.0, 6.0],
    "speed": [0.8, 1.4],
    "cone_angle": 0.2,
    "size": [0.25, 0.5],
    "growth": 0.15,
    "acceleration": [0.0, 0.1, 0.0],
    "drag": 0.1,
    "inherit_velocity": 0.0,
    "material": "effects.chimney_smoke",
    "source": "chimney.0.output",
    "default": 0.0
  }
}
```

Required: `rate` in particles/s, a positive integer `max_particles`, a positive `lifetime` range in seconds, non-negative ranges `speed` in m/s and `size` (diameter) in meters, and a `material` reference. The remaining fields default to 0, except `default` = 1. `source` is an optional [0,1] channel that multiplies `rate`.

`cone_angle` is a half-angle in [0,π]; directions are distributed uniformly over solid angle. Range parameters are sampled uniformly and independently at birth. `growth` is the diameter growth rate in m/s; the diameter is clamped from below at zero. `acceleration` is a vector in m/s² in the model coordinate system, `drag` ≥ 0 is a drag coefficient in 1/s; the velocity equation is `dv/dt = acceleration - drag*v`. `inherit_velocity` ∈ [0,1] multiplies the emitter's world-space velocity at birth.

Particles live in world space and are camera-facing quads. At birth, the velocity direction is transformed by the emitter transform, and the acceleration by the model rotation, into world space; these values are then used by the integrator. The glTF material defines texture, color, emission and alpha. Alpha is additionally multiplied by `1-age/lifetime`. Once the limit is reached, new particles are skipped, and after the emission channel is switched off, existing particles live out their lifetime. Hiding the node via `KHR_node_visibility` stops births and hides the whole effect; particle age keeps advancing.

### 4.9. Animation (DRAFT)

A clip stores animation prepared by the author. The results of constraints and inverse kinematics (IK) computed in the tool are baked into channels. Animating material and light parameters uses [KHR_animation_pointer](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_animation_pointer).

A clip selected by the world contains `animation.extras.semantic_id`. The optional `animation.extras.playback` defines how it is controlled:

```json
{
  "semantic_id": "building.gate.opening",
  "playback": {
    "mode": "position",
    "source": "gate.0.open_fraction",
    "input": [0.0, 1.0],
    "time": [0.0, 2.4],
    "default": 0.0
  }
}
```

In `position` mode the input x is clamped to `[a,b] = input`, and the sample time is `t0 + (t1-t0)*(x-a)/(b-a)`. All fields shown are required; `a < b`, and `time` lies within the clip. This mode allows reversing and stopping the motion at any opening.

`loop` mode uses `source` as a boolean run flag, `default` as a boolean value, `time` as the clip range, and an optional `speed` > 0 (default 1). A `false` → `true` change starts playback from t0, `true` plays cyclically, and `false` stops at t0. Time comes from the simulation clock. The author encodes a constant loop by omitting `source` and setting `default: true`.

Visibility and its animation use [KHR_node_visibility](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_visibility). The default `visible` is stored in the node's extension. A logical channel can control it via `node.extras.visibility_control`:

```json
{
  "visibility_control": {
    "source": "season",
    "equals": "winter"
  }
}
```

With `equals`, the result is a strict comparison of the channel value with the literal. With `source` alone, a boolean channel is required. Before the first channel update, `visible` from the extension applies. This encoding supports seasonal variants and signal-dependent appearance.

A clock may use `position` clips sampled by the channels `clock.second`, `clock.minute`, `clock.hour12`, `clock.hour24`. The world supplies numbers with a fractional part; the author sets the clip range and interpolation. Programmed blinking may use a `loop` clip, while the signal aspect is an input from the scenario.

#### 4.9.1. Update contract

A `source` channel is the name of a value supplied by the world or simulation to a specific instance. Instance configuration resolves the required channels before activation. Channels carry booleans, numbers or text depending on the consumer; IK target channels in the dynamic profile and `weather.wind` carry a three-component vector (`vec3`). The `clock.*` and `weather.*` channels are supplied by the world. Numbers are finite.

Order: read a consistent snapshot of channels → sample clips → procedural drivers → update world-space transforms → lights, visibility, emission and particles. Each written property has a single active writer in a given instance. A conflict between two clips, or between a clip and a driver, is a configuration error. Shared materials have per-instance state or copy-on-write. Two instances keep independent playback states.

### 4.10. Weather (DRAFT)

Precipitation, its direction and wind are simulated by the world. The model describes how its surfaces respond: getting wet, water runoff, snow accumulation, and draining water through eaves and gutters. The renderer draws the effect from this data; the model contains no shader code (section 3). A renderer without support for this section shows the materials unchanged.

#### 4.10.1. Weather channels

The `weather.*` channels are reserved. The world supplies them to every instance without additional configuration and may give an instance local values, e.g. zero under a canopy. The model may use them in any `source` field, e.g. `smoke_source.source: "weather.rain"`.

| Channel | Type | Described value |
| --- | --- | --- |
| `weather.rain` | number [0,1] | Rain intensity: `min(rate_mm_h / 20, 1)`. |
| `weather.snow` | number [0,1] | Snowfall intensity as water equivalent: `min(rate_mm_h / 5, 1)`. |
| `weather.wetness` | number [0,1] | Wetness of an exposed surface: 0 dry, 1 full water film. |
| `weather.snow_cover` | number [0,1] | Snow cover of an exposed horizontal surface. |
| `weather.wind` | `vec3` | Wind velocity in m/s in the world coordinate system. |
| `weather.temperature` | number | Air temperature in °C. |

The build-up and decay of `weather.wetness` and `weather.snow_cover` (wetting, drying, melting) are computed by the world. The model holds no weather state.

#### 4.10.2. Material response

The optional `material.extras.weather` describes how a material responds to the weather channels:

```json
{
  "semantic_id": "building.roof_tiles",
  "weather": {
    "wet": {"porosity": 0.6, "roughness": 0.1, "mask": {"index": 4}},
    "runoff": {"flow": "slope", "speed": 1.1, "density": 6.0, "min_slope": 0.05},
    "snow": {"max_slope": 0.8}
  }
}
```

| Key in `weather` | Described value | Example | Default value | Requirement |
| --- | --- | --- | --- | --- |
| `wet.porosity` | Porosity from 0 to 1; sets how much the base color darkens when wet. | `0.6` | `0.0` | Optional |
| `wet.roughness` | Roughness of a surface covered by a water film, from 0 to 1. | `0.1` | `0.1` | Optional |
| `wet.mask` | Mask texture: R exposure to precipitation, G susceptibility to standing water. | `{"index": 4}` | R = 1, G = 0 | Optional |
| `runoff.flow` | Flow direction: `"slope"` or a direction texture. | `"slope"` | — | Required in `runoff` |
| `runoff.speed` | Rivulet speed in m/s. | `1.1` | `1.0` | Optional |
| `runoff.density` | Approximate number of rivulets per meter across the flow. | `6.0` | `4.0` | Optional |
| `runoff.min_slope` | Smallest surface slope in radians at which rivulets form. | `0.05` | `0.02` | Optional |
| `snow.max_slope` | Largest surface slope in radians on which snow settles. | `0.8` | `0.8` | Optional |
| `snow.mask` | Mask texture: R whether snow can settle. | `{"index": 5}` | R = 1 | Optional |

Texture fields are `textureInfo` objects (`index`, optional `texCoord`) sampled in linear space. The presence of `wet`, `runoff` or `snow` enables that effect.

Wetness `w = weather.wetness × mask.R`. The base color RGB is multiplied by `1 − 0.6 × w × porosity`, and roughness is linearly interpolated from the material value to `wet.roughness` with weight `w`. Metalness does not change. A fragment with `mask.G` > 0 may be covered by standing water: a smooth surface with the geometric normal. At `weather.wetness` = 1 it covers every fragment with `mask.G` = 1. The renderer chooses the fill curve.

Rivulets run along the flow direction. Their intensity is `weather.rain × mask.R`. With `flow: "slope"`, the direction is the projection of the world gravity vector onto the surface, so the runoff follows the instance placement. A direction texture encodes a unit direction in UV space in RG as `0.5 + 0.5 × direction`. On a surface sloped less than `min_slope` no rivulets form, while wetting still applies. The renderer may increase speed with slope.

Snow covers fragments sloped no more than `max_slope`, with coverage `weather.snow_cover × snow.mask.R`. Warm fragments (4.11.1) are excluded from the cover. The appearance of snow, drops and rivulets is chosen by the renderer.

Weather effects are applied in the order: wetting → rivulets → snow. They act on the resulting material values after `KHR_animation_pointer` animations and are not property writes in the sense of 4.9.1. Their state depends on instance channels, so a shared material follows the per-instance state rule of 4.9.1.

#### 4.10.3. Water drainage

An eave that drips water is described by `node.extras.drip_line`. The outlet of a gutter or downspout is described by `node.extras.water_outlet`. The water-collecting area is given by `catchment_m2` (horizontal projection in m²). The flow is `Q = 20 × x × catchment_m2 / 3 600 000` m³/s, where `x` is the value of the `source` channel.

```json
{
  "semantic_id": "building.part_0.roof",
  "drip_line": {
    "edges": [
      {"a": [-5.0, 3.1, 4.2], "b": [5.0, 3.1, 4.2], "outward": [0.0, 0.0, 1.0]}
    ],
    "catchment_m2": 42.0
  }
}
```

```json
{
  "semantic_id": "building.part_0.downspout.0",
  "water_outlet": {
    "catchment_m2": 42.0,
    "diameter": 0.08,
    "speed": 0.5
  }
}
```

| Key in `drip_line` | Described value | Example | Default value | Requirement |
| --- | --- | --- | --- | --- |
| `edges` | Eave segments in node coordinates: endpoints `a`, `b` and a horizontal unit flow direction `outward`. | as above | — | Required |
| `catchment_m2` | Roof area drained by the whole line. | `42.0` | — | Required |
| `material` | Drop material reference. | `"effects.drop"` | renderer material | Optional |
| `source` | Intensity channel [0,1]. | `"weather.rain"` | `"weather.rain"` | Optional |

| Key in `water_outlet` | Described value | Example | Default value | Requirement |
| --- | --- | --- | --- | --- |
| `catchment_m2` | Roof area drained to the outlet. | `42.0` | — | Required |
| `diameter` | Outlet diameter in meters. | `0.08` | `0.08` | Optional |
| `speed` | Initial water speed in m/s. | `0.5` | `0.5` | Optional |
| `material` | Stream material reference. | `"effects.water"` | renderer material | Optional |
| `source` | Intensity channel [0,1]. | `"weather.rain"` | `"weather.rain"` | Optional |

The flow of an eave line is distributed evenly over the length of its segments. Drops detach at the edge in the `outward` direction. An eave with a gutter is not part of a `drip_line`; its water is drained by a `water_outlet`. The outlet releases a stream along the node's local +Y, like the emitter in 4.8. Drop and stream motion accounts for gravity and `weather.wind`, and their contact with the terrain is handled by the world. Hiding the node via `KHR_node_visibility` disables drainage.

#### 4.10.4. Model scope

The model does not describe falling precipitation, splashes or marks on the terrain around it; the world does that. The model contains no shader code, including for a selected engine, and no fixed precipitation intensity. A new kind of weather response enters the profile as a new key with parameters.

### 4.11. Heat (DRAFT)

A model may describe the temperature of its own surfaces and the heat it gives off to its surroundings. Temperatures are in degrees Celsius, and the air temperature `T_air` is given by the `weather.temperature` channel. The model does not simulate heat transfer: it describes sources, and the state of the surroundings is computed by the world.

#### 4.11.1. Surface temperature

The optional `material.extras.heat` describes warm areas of a material, e.g. a chimney, a boiler-room wall or an engine cover:

```json
{
  "semantic_id": "building.chimney_wall",
  "heat": {
    "temperature": 45.0,
    "mask": {"index": 6},
    "source": "building.heating.level",
    "default": 1.0
  }
}
```

| Key in `heat` | Described value | Example | Default value | Requirement |
| --- | --- | --- | --- | --- |
| `temperature` | Surface temperature at full heating, °C. | `45.0` | — | Required |
| `mask` | Mask texture: R heat share at a given location. | `{"index": 6}` | R = 1 | Optional |
| `source` | Heating level channel [0,1]. | `"building.heating.level"` | — | Optional |
| `default` | Heating level before the first channel update or without `source`. | `1.0` | `1.0` | Optional |

The fragment temperature is `T = T_air + mask.R × x × (temperature − T_air)`, where `x` is the value of the `source` channel. The mask is sampled in linear space. Snow from 4.10.2 does not settle on fragments warmer than 0 °C; the transition width is chosen by the renderer. The renderer may also reduce the wetness of warm fragments.

#### 4.11.2. Heat sources in the surroundings

`node.extras.heat_source` describes a region in which the model changes the temperature of its surroundings: ground, air and neighboring objects. The shape lies in node coordinates and moves with the node.

```json
{
  "semantic_id": "building.boiler_room",
  "heat_source": {
    "shape": "box",
    "size": [4.0, 3.0, 5.0],
    "falloff": 2.5,
    "temperature": 25.0,
    "source": "building.heating.level",
    "default": 1.0
  }
}
```

| Key in `heat_source` | Described value | Example | Default value | Requirement |
| --- | --- | --- | --- | --- |
| `shape` | Region shape: `"sphere"` or `"box"`. | `"box"` | — | Required |
| `radius` | Sphere radius in meters. | `2.0` | — | Required for `sphere` |
| `size` | Full box dimensions along the node axes, in meters. | `[4.0, 3.0, 5.0]` | — | Required for `box` |
| `falloff` | Soft edge width in meters. | `2.5` | `1.0` | Optional |
| `temperature` | Temperature inside the region at full heating, °C. | `25.0` | — | Required |
| `source` | Heating level channel [0,1]. | `"building.heating.level"` | — | Optional |
| `default` | Heating level before the first channel update or without `source`. | `1.0` | `1.0` | Optional |

The influence weight is 1 inside the shape and falls smoothly (`smoothstep`) to 0 at distance `falloff` from its surface. The local ambient temperature is `T = T_air + Σ weight × x × (temperature − T_air)`, clamped to the interval spanned by `T_air` and the source temperatures. A temperature below `T_air` describes a cold source. The world may approximate sources on its own sampling grid, whose resolution it chooses; the result affects snow and drying in the surroundings like the air temperature does. Hiding the node via `KHR_node_visibility` disables the source. Dynamic models use the same fields, and the heating level is supplied by the simulation, e.g. through an `engine.heat` channel.

### 4.12. Collisions (DRAFT)

A model may carry collision shapes. They are optional: a model without them is drawn and simulated as before. Shapes use [OMI_physics_shape](https://github.com/omigroup/gltf-extensions/tree/main/extensions/2.0/OMI_physics_shape) (document level: `box`, `sphere`, `capsule`, `cylinder`, `convex`, `trimesh`), placed by nodes with [OMI_physics_body](https://github.com/omigroup/gltf-extensions/tree/main/extensions/2.0/OMI_physics_body) whose `motion.type` is `static` or `kinematic`. Collision nodes carry no mesh and are not drawn.

The body node's `extras.semantic_id` gives its role:

| `semantic_id` | Role |
|---|---|
| `<object>.collision.body` | The object's outer volume, e.g. one box |
| `<object>.collision.interior` | What a person inside collides with: floor, inner walls, partitions |

`<object>` is the model's kind, e.g. `vehicle` (see the [dynamic models](DRAFT_VEHICLE_FORMAT_EN.md) catalog). A collision body under a node moved by a clip or a procedural driver (a door's `…opening`, a flap) moves with that node's pose.

### 4.13. Sounds (DRAFT)

Sounds are written with [KHR_audio_emitter](https://github.com/KhronosGroup/glTF/pull/2137) (a draft Khronos extension, described by [OMI](https://omigroup.github.io/gltf-extensions/KHR_audio_emitter)). The sound data (`audio`) are files of the package - OGG Vorbis or WAV - with URIs relative to the glTF file. A source (`sources`) gives `gain` and `loop`; its `autoPlay` is always `false`, as every emitter of a model plays by its channel (`sound_control`). A model uses `positional` emitters, attached to nodes by `node.extensions.KHR_audio_emitter.emitter`; a sound with no position (the background of a place) belongs to the world.

A `positional` emitter gives `refDistance`, `maxDistance`, `rolloffFactor` and `distanceModel` (`linear`, `inverse`, `exponential`) in metres, and the cone `coneInnerAngle`, `coneOuterAngle` (full angles in radians) and `coneOuterGain`. The cone points along the node's local −Z, as a `spot` light does. An emitter with no cone (both angles 2π) plays alike in every direction.

Example of a bell on a platform:

```json
{
  "extensionsUsed": ["KHR_audio_emitter"],
  "extensions": {
    "KHR_audio_emitter": {
      "audio": [{"uri": "sounds/bell.ogg", "mimeType": "audio/ogg"}],
      "sources": [{"gain": 1.0, "loop": true, "autoPlay": false, "audio": 0}],
      "emitters": [{
        "type": "positional",
        "gain": 0.8,
        "sources": [0],
        "positional": {
          "coneInnerAngle": 6.283185307179586,
          "coneOuterAngle": 6.283185307179586,
          "coneOuterGain": 0.0,
          "distanceModel": "inverse",
          "refDistance": 2.0,
          "maxDistance": 80.0,
          "rolloffFactor": 1.0
        }
      }]
    }
  },
  "nodes": [{
    "extensions": {"KHR_audio_emitter": {"emitter": 0}},
    "extras": {
      "semantic_id": "infrastructure.bell.0",
      "sound_control": {"source": "bell.0.ringing", "default": 0.0, "play": "nonzero"}
    }
  }]
}
```

The required `node.extras.sound_control` tells when the node's emitter plays, as `light_control` drives a light. An `"always"` emitter triggers itself: it plays from the model's appearing (a looped source on and on, one of no loop once), of no channel. The other modes play by a channel:

| Key in `sound_control` | Described value | Example | Default | Requirement |
| --- | --- | --- | --- | --- |
| `source` | Channel [0,1] of the emitter's volume. | `"bell.0.ringing"` | — | Required, but of `play` `"always"` and `"never"` |
| `default` | Value before the channel's first update. | `0.0` | — | Required with `source` |
| `play` | When the emitter plays: `"always"` always, `"never"` never, `"nonzero"` while the value is above 0, `"zero"` while the value is 0, `"rising"` once as the value rises from 0, `"falling"` once as the value falls to 0. | `"rising"` | `"nonzero"` | Optional |

With `"nonzero"` the engine multiplies the emitter's `gain` by the channel's value; a source with `loop: true` plays while the value is above 0, and a source with no loop starts from its beginning when the value rises from 0 and plays to its end. `"zero"` works the same while the value is 0, at full `gain`. `"always"` plays at full `gain` whatever the value, `"never"` does not play (the emitter turned off without removing it). With `"rising"` and `"falling"` the source starts from its beginning at that change and plays to its end, at the volume of the value after it (`"falling"`: of the value before it). Opening and closing a part are two emitters on the same channel `part.<id>.position`. An emitter with no `sound_control` is a profile error. Hiding the node with `KHR_node_visibility` silences the emitter. A model may use the world's channels, e.g. `weather.rain`.

A light group of the model (4.6, 4.7) has the channel `light.<light_id>`: 1 while the group is lit, 0 while it is not - by its mode (`light_mode`, 4.6) - in the mode `"manual"` by its `light_control`, and with no channel always 1. Its one author is the engine that lights the group; the world does not set it. `sound_control` and `smoke_source` read it, e.g. a board's buzzer of `"source": "light.backlight"` and `"play": "rising"` sounds as its LEDs light up at dusk.

### 4.14. Interactive parts (DRAFT)

A part a person operates - a gate, a barrier, a door of a building, a hatch, a switch - is a node of `node.extras.interaction`. Its id in the instance is given by the profile; in a static model it is the `semantic_id` without its first segment, e.g. `gate.0` of `building.gate.0`. The part's position is the channel `part.<id>.position` in [0,1], and its movement a clip whose `playback` in the `position` mode is sampled by that channel (4.9). Example extras of a gate, of a button next to it and of the gate's clip:

```json
{
  "semantic_id": "building.gate.0",
  "interaction": {"caption": "Gate", "states": 2, "time": 6.0}
}
```

```json
{
  "semantic_id": "building.gate_button.0",
  "interaction": {"caption": "Open the gate", "operation": "toggle", "target": "gate.0"}
}
```

```json
{
  "semantic_id": "building.gate.opening",
  "playback": {"mode": "position", "source": "part.gate.0.position", "input": [0.0, 1.0], "time": [0.0, 6.0], "default": 0.0}
}
```

| Field of `interaction` | Described value | Example | Default | Requirement |
| --- | --- | --- | --- | --- |
| `caption` | Shown while the pointer is over the part. | `"Gate"` | — | Required |
| `states` | Positions the part's channel goes through, spread evenly from 0 to 1. | `3` | `2` | Optional |
| `operation` | What operating the part does: the name of an operation the owner of the instance carries out. | `"open"` | `"toggle"` | Optional |
| `target` | Id of the part the operation acts on. | `"gate.0"` | the part itself | Optional |
| `time` | Time of the channel's move from 0 to 1, in seconds. | `6.0` | `1.0` | Optional |

A part is operated one way: a click on it or a console command sends the owner of the instance the operation with its id. The owner of a static model is the world, of a vehicle the vehicle (vehicle profile, §5). Common operations: `toggle` moves the target's channel to its next state (after the last, to 0), `open` to 1, `close` to 0; the channel changes over `time`. The owner may add operations of its own; a part of an operation it does not know is not operated. A part the owner locks is not operated.

The channel `part.<id>.position` has one author: the owner of the instance. A clip, a sound (`sound_control`) and a light (`light_control`) may read it, e.g. the sound of the gate's motor of the channel of its movement given by the world.

### 4.15. Repeated parts (DRAFT)

A model of a variable length (a platform wall, a fence, a noise barrier) is made of a module repeated along an axis and optional start and end parts. The model holds one copy of each part, laid out as it looks of one module: start, module, end. The engine draws the module as many times as the instance gives, each next copy one step further, and the end after the last copy. The copies are not written into the model.

| Key in `node.extras` | Described value | Example | Default value | Requirement |
|---|---|---|---|---|
| `repeat` | The node's role: `"start"`, `"middle"` (the module repeated) or `"end"`. | `"middle"` | — | Optional; one node of each role |
| `repeat_pitch` | The module's step [m]: the distance between consecutive copies. | `1.0` | — | Required on the `"middle"` node |
| `repeat_axis` | The model's axis the copies stand along: `"+X"`, `"-X"`, `"+Y"`, `"-Y"`, `"+Z"`, `"-Z"`. | `"+X"` | `"+X"` | Optional on the `"middle"` node |
| `repeat_count` | The number of modules drawn when the instance gives none. | `10` | `1` | Optional on the `"middle"` node |
| `repeat_fit` | Automatic length: the number of modules follows the length of the text of the middle's display (4.17), not `repeat_count`. | `true` | `false` | Optional on the `"middle"` node |

The step is given explicitly, since an element can be shorter than its module (a 99.5 cm element in a 1.0 m module). The world placing an instance gives its number of modules (the placed model's `repeat_count`); an editor converts a length into a number of modules. The instance's dimensions and bounds cover every copy. A node of no `repeat` is drawn once, where it stands.

### 4.16. Parts moved by a channel (DRAFT)

A part turned or shifted directly by a channel's value - a clock's hand, a barrier, a wheel, a hinge - is described by `node.extras.rotation_control` or `translation_control`, with no clip. Example minute hand:

```json
{
  "rotation_control": {
    "source": "clock.minute",
    "axis": [0.0, 0.0, -1.0],
    "scale": 0.10472,
    "offset": 0.0,
    "default": 0.0
  }
}
```

`source` and a unit local `axis` are required. `scale` defaults to 1, `offset` and `default` to 0. Angle `θ = source*scale + offset`. The resulting local rotation is `q_rest * angleAxis(θ, axis)`, with the angle in radians and the right-hand rule. The optional `limits: [min,max]` clamps θ after conversion. The angle may grow continuously; the renderer reduces it modulo 2π when building the quaternion.

`translation_control` has the same fields. The result is `t_rest + axis*(source*scale+offset)` in meters. To compose independent motions around several axes, the author creates successive pivot nodes with separate channels.

A control with a `time` [s] moves the part to its channel's new value over that time for each unit of the way; its optional `easing` is the curve of Godot's `ease()` the move follows: 1 (the default) at an even pace, greater than 1 soft at the start, between 0 and 1 soft at the end, negative soft at both ends.

The scale of driven nodes and their ancestors MUST be identity after baking on export. Pivots, offsets and geometry define the physical position of the mechanism in the model. A node has one author of its motion: a control or a clip (4.9.1).

### 4.17. Displays (DRAFT)

A display's material - a destination sign, an LCD screen, a LED matrix - shows text the engine draws. It is described by `material.extras.display`:

```json
{
  "display": {
    "type": "vehicle.side_display",
    "style": "led_matrix",
    "size": [256, 64]
  }
}
```

| Key | Described value | Requirement |
|---|---|---|
| `type` | What the display shows: a type the engine or a plugin registers, of named inputs and where they come from in the world. A name or an array of names, the most particular first (e.g. `["sdip.wkr", "station.platform_display"]`). | Required |
| `style` | How the text is drawn: a style the application or a plugin registers (e.g. `led_matrix`, `lcd_text`). A name or an array of names, the most particular first (e.g. `["dysten.wkr", "platform_board"]`). | Required |
| `size` | The resolution of the texture drawn [px]. | Optional, `[256, 64]` of none |

The instance's owner fills the type's inputs of the context it placed it in (a vehicle, its trainset and run). An instance's text channel `display.<input>` overrides an input, e.g. of a scenario or in an editor. The engine draws one texture for the same inputs, style and size and puts it in as the `baseColor` of a copy of the material, and as its emission too of a glowing material (one of an emission in glTF); the wagons of one train share one texture. As a CSS class list: the engine takes the first registered type and the first registered style of the list that draws that type. While no type or no style is known, the glTF material's texture stays as the stand-in.

A display on the material of a repeated middle part (4.15) runs across all its copies. Its texture is `size` wide times the count of copies, and each copy shows its slice. Each face reads the slices in the order its `u` coordinate runs, so a board's front and back share one material and one set of inputs. With `repeat_fit` there are as many copies as the text needs (the style tells the width it needs); without it the text fits in `repeat_count` copies.

The type `station.name_board` shows the station's name of the context (input `station`); a board placed in a world gets it by the channel `display.station`. The engine registers the style `name_board` for it.

The type `station.platform_display` shows the next departures from a station. The world hands a placed model its station, platform and track by the channels `display.station`, `display.platform` and `display.track` (the placed model's channels). Inputs: `station`, `platform`, `track`, `time` (the departure's time), `number`, `to`, `via`, `delay` (empty when on time) and `next` (the departures after it, one per line).

## 5. Export and validation

1. The author prepares geometry, materials, lights, pivots and clips in the tool.
2. glTF export includes lights, animations and the custom properties used by the profile. Baking includes the results of constraints and inverse kinematics (IK).
3. The packaging stage normalizes metadata to the locations defined in this specification, assigns stable identifiers and updates references. Exporter settings and the placement of custom properties are checked for the tool version in use.
4. The glTF validator checks the standard structure; the profile validator checks the model contract.
5. An import test checks the scene, scale, emission, alpha, lights and representative clip samples. Support for each extension used is verified on the exported file.

Profile validation checks:

- the header, version, identity root and resolvability of resources;
- declared axes: mutually perpendicular, left = up × forward, as in the profile's system;
- ID uniqueness and the type and target of each reference;
- value ranges in the optional `geo`;
- channel types, numeric ranges and the single writer of each property;
- assignment of `light_control` to a node with a light;
- the value of `light_state`, the value of `light_mode` (`"manual"`, `"daylight"`, `"hours"`, `"blink"`), the numeric value of `light_threshold`, `light_hours` as two numbers from 0 to 24 and `light_blink` of a positive `period` and a `ratio` from 0 to 1;
- `light_shadows` and `light_glare` as booleans;
- `rotation_control` and `translation_control` of a `source` channel and a unit `axis`, `limits` as `[min,max]` of `min <= max`, a non-negative `time`;
- `display` of `type` and `style` each a non-empty name or a non-empty array of non-empty names, and `size` as two positive integers;
- `repeat` as `"start"`, `"middle"` or `"end"`, at most one node of each role; on the `"middle"` node a positive `repeat_pitch`, a `repeat_axis` of the list of axes, `repeat_count` as an integer of at least 1 and `repeat_fit` as a boolean;
- `light_shape` of `"area"` only on a `point` light's node, `area_size` as two positive numbers;
- existence of the emitter material and positive lifetime limits;
- ranges of `material.extras.weather` fields: `porosity` and `roughness` in [0,1], `min_slope` and `max_slope` in [0,π/2], existence of the referenced textures;
- non-empty `edges` in `drip_line`, horizontal unit `outward`, positive `catchment_m2` in `drip_line` and `water_outlet`;
- finite `temperature` in `heat` and `heat_source`, `shape` consistent with a positive `radius` or `size`, non-negative `falloff`;
- `sound_control` on every node of a `positional` emitter, of a channel but of `play` `always` and `never`, `play` one of `always`, `never`, `nonzero`, `zero`, `rising`, `falling`, the sources' `autoPlay` `false`, sound files OGG Vorbis or WAV, `refDistance` > 0, `maxDistance` ≥ `refDistance`, cone angles in [0,2π], `coneInnerAngle` ≤ `coneOuterAngle`;
- an integer `states` ≥ 2, a positive `time`, a `target` naming a part of `interaction`, a non-empty `caption`;
- extension declarations, their constraints and importer capabilities.

The profile version is independent of `asset.version`. `PATCH` clarifies the contract, `MINOR` adds optional capabilities, and `MAJOR` changes data interpretation. During the 0.x phase the importer explicitly negotiates every version.

## 6. Authoring convention and the object description

The extras and extensions of this profile in a glTF exported from an authoring tool are an authoring convention. An editor reads them once, when it imports the model, as the first description of the object. After that the object's binding meaning is its [`asset.xml`](ASSET_FORMAT_EN.md), and the glTF gives only geometry: the node hierarchy and names, transforms, meshes, UV, skins, PBR materials, textures and animation keyframes. The datapack the game reads is built from the glTF and `asset.xml`; the game never reads either.

## 7. Sources

- [glTF 2.0](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html).
- [Extension registry](https://github.com/KhronosGroup/glTF/blob/main/extensions/README.md).
- [OMI glTF extensions](https://github.com/omigroup/gltf-extensions) — `OMI_physics_shape`, `OMI_physics_body`, the description of `KHR_audio_emitter`.
- [KHR_audio_emitter](https://github.com/KhronosGroup/glTF/pull/2137) — the draft sound extension.
- [Blender light exporter](https://github.com/blender/blender-addons/blob/main/io_scene_gltf2/blender/exp/gltf2_blender_gather_lights.py) — an example implementation of the conversion; the processing pipeline pins a specific exporter version.
