# Scenery description — scenery.xml

Status: draft specification, format 1. Schema: [scenery.xsd](scenery.xsd) (XML Schema 1.0), its types shared with the object's description in [common.xsd](common.xsd).

## 1. Scope

A scenery is a folder: `<workspace>/<name>/`, with the world the scenery editor writes (`world.res` and its sectors) and one description, `scenery.xml`. This first draft describes the scenery's metadata only; what the world's other files hold moves into the description in later formats.

## 2. Files

| File | Place | Content |
|---|---|---|
| `scenery.xml` | `<scenery folder>/scenery.xml` | The scenery's description, root `<scenery>` |

A file is XML 1.0 in UTF-8, written by the conventions of the object's description ([ASSET_FORMAT_EN.md](ASSET_FORMAT_EN.md) 2.1).

## 3. Root `<scenery>`

```xml
<scenery format="1">
  <meta/>
</scenery>
```

| Attribute | Value | Requirement |
|---|---|---|
| `format` | Version of this format: `1`. | Required |

`<meta>` is optional.

## 4. `<meta>`

The metadata of the object's description ([ASSET_FORMAT_EN.md](ASSET_FORMAT_EN.md) 5.1): `title`, `license`, `started`, `modified`, `epochs`, `<author name email roles/>` repeated and `<tag k v/>` repeated.

## 5. Example

- [examples/scenery.xml](examples/scenery.xml) — a scenery's title, licence, epochs, an author and tags.

Check a file: `xmllint --noout --schema scenery.xsd scenery.xml`.
