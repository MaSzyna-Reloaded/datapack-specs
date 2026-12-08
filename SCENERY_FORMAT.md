# Opis scenerii — scenery.xml

Status: projekt specyfikacji, format 1. Schemat: [scenery.xsd](scenery.xsd) (XML Schema 1.0), jego typy wspólne z opisem obiektu w [common.xsd](common.xsd).

## 1. Zakres

Sceneria to folder: `<przestrzeń robocza>/<nazwa>/`, ze światem zapisanym przez edytor scenerii (`world.res` i jego sektory) i jednym opisem, `scenery.xml`. Ten pierwszy projekt opisuje tylko metadane scenerii; to, co trzymają pozostałe pliki świata, przechodzi do opisu w kolejnych formatach.

## 2. Pliki

| Plik | Miejsce | Zawartość |
|---|---|---|
| `scenery.xml` | `<folder scenerii>/scenery.xml` | Opis scenerii, korzeń `<scenery>` |

Plik to XML 1.0 w UTF-8, zapisany według konwencji opisu obiektu ([ASSET_FORMAT.md](ASSET_FORMAT.md) 2.1).

## 3. Korzeń `<scenery>`

```xml
<scenery format="1">
  <meta/>
</scenery>
```

| Atrybut | Wartość | Wymaganie |
|---|---|---|
| `format` | Wersja tego formatu: `1`. | Wymagane |

`<meta>` jest opcjonalne.

## 4. `<meta>`

Metadane opisu obiektu ([ASSET_FORMAT.md](ASSET_FORMAT.md) 5.1): `title`, `license`, `started`, `modified`, `epochs`, powtarzany `<author name email roles/>` i powtarzany `<tag k v/>`.

## 5. Przykład

- [examples/scenery.xml](examples/scenery.xml) — tytuł scenerii, licencja, epoki, autor i tagi.

Sprawdzenie pliku: `xmllint --noout --schema scenery.xsd scenery.xml`.
