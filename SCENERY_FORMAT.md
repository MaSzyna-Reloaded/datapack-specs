# Sceneria — format opisu

Status: projekt specyfikacji 0.1.0. Części oznaczone **DRAFT** nie mają jeszcze ustalonej zawartości.

## 1. Zakres i reguły wspólne

Sceneria to katalog w pakiecie danych. Jej punktem wejścia jest plik `scenery.xml`, który jest **spisem**: zawiera metadane scenerii i wskazuje pliki z resztą danych. Loader czyta scenerię, idąc za plikami ze spisu.

Dane dzielą się na dwie grupy:

- **dane całego świata**: tory, trakcja (z zasilaniem), pojazdy i składy. Loader zawsze czyta je w całości;
- **dane sektorów**: teren, biomy i elementy (budynki, drogi, perony, obiekty, wody). Loader czyta je sektorami, według siatki sektorów świata.

Elementy sektora opisują zmiany względem danych źródłowych, z których sceneria została zbudowana (OSM, BDOT10k i inne). Element jest wskazany przez swoje źródło. Pole, którego element nie podaje, ma wartość z danych źródłowych.

Każdy plik jest dokumentem XML w UTF-8. Ścieżki w atrybutach `file` są względne wobec katalogu scenerii. Atrybut `file` jest opcjonalny: zamiast pliku można wpisać tagi bezpośrednio w element, który go deklaruje (inline).

Wartości atrybutów są tekstem:

| Typ | Zapis | Przykład |
|---|---|---|
| Logiczny | `true` / `false` | `bridge="true"` |
| Liczba | kropka dziesiętna | `height="12.5"` |
| Kolor | `#rrggbb` | `colour="#d2b48c"` |
| Wyliczenie | nazwa wartości | `direction="FORWARD"` |
| Wektor | trzy liczby rozdzielone spacją | `position="12.0 0.0 -40.5"` |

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

| Element | Znaczenie | Wymaganie |
|---|---|---|
| `<scenery format="1">` | Korzeń, wersja formatu. | Wymagane |
| `<meta>` | Metadane: tytuł, autorzy, tagi `<tag k="..." v="..."/>`. | Wymagane |
| `<tracks file>` | Tory całego świata. Może wystąpić wiele razy. Inline: węzły `<track>`. **DRAFT** | Opcjonalne |
| `<tractions file>` | Trakcja całego świata i jej zasilanie. Może wystąpić wiele razy. Inline: węzły `<traction>` i `<power_source>`. **DRAFT** | Opcjonalne |
| `<vehicles file>` | Pojazdy i składy. Może wystąpić wiele razy. Inline: węzły `<vehicle>` i `<trainset>`. **DRAFT** | Opcjonalne |
| `<sectors>` | Lista sektorów, które mają własne dane. | Opcjonalne |
| `<sector id file>` | Sektor siatki świata (`id`) i jego plik. Inline: zawartość pliku sektora. | — |

Plik wskazany przez `<tracks>`, `<tractions>` albo `<vehicles>` ma korzeń o tej samej nazwie i zawiera te same węzły co wersja inline.

## 3. Plik sektora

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

| Element | Znaczenie |
|---|---|
| `<terrain>` | Teren sektora: plik mapy wysokości i opis malowania. **DRAFT** |
| `<biome>` | Biom sektora: plik tekstury i jej kanał. **DRAFT** |
| `<building>`, `<road>`, `<platform>`, `<prop>`, `<water>` | Elementy sektora (4). |

Element leżący w kilku sektorach, na przykład droga albo jezioro przecięte granicą sektora, występuje w pliku każdego z tych sektorów z tymi samymi atrybutami. Dzięki temu każdy sektor buduje się bez czytania sąsiadów.

## 4. Elementy sektora

### 4.1. Atrybuty wspólne

| Atrybut | Znaczenie | Wymaganie |
|---|---|---|
| `id` | Źródło elementu: `osm:way/<id>`, `osm:node/<id>`, `osm:relation/<id>`, `bdot10k:<id>`. | Wymagane |
| `removed` | `true`: elementu nie ma w scenerii. Domyślnie `false`. | Opcjonalne |
| `position` | Położenie `x y z` w metrach, w układzie świata. **DRAFT** | Opcjonalne |
| `rotation` | Obrót `x y z` w stopniach. **DRAFT** | Opcjonalne |

### 4.2. Parametry rodzaju

Pozostałe atrybuty elementu to wspólne parametry jego rodzaju. Ich nazwy i wartości pochodzą ze słownika OSM. Atrybut, którego element nie podaje, ma wartość z danych źródłowych.

| Rodzaj | Co obejmuje | Atrybuty |
|---|---|---|
| `building` | budynki, części budynków (`building:part`), modele LoD2 | `building`, `colour`, `material`, `facade_material`, `height`, `levels`, `roof_levels`, `min_height`, `min_level`, `roof_height`, `roof_shape`, `roof_direction`, `roof_orientation`, `wikidata` |
| `road` | drogi, ścieżki, skrzyżowania, ronda, miejsca postoju, parkingi, place | `highway`, `surface`, `width`, `lanes`, `lanes_forward`, `lanes_backward`, `maxspeed`, `direction` (`BOTH`, `FORWARD`, `BACKWARD`, `ALTERNATING`), `sidewalk` i `parking` (`NONE`, `BOTH`, `LEFT`, `RIGHT`), `parking_orientation`, `footway`, `designated`, `segregated`, `bridge`, `bridge_structure`, `tunnel` (`NONE`, `YES`, `BUILDING_PASSAGE`, `CULVERT`), `layer` |
| `platform` | perony, zadaszenia peronów, stacje, nastawnie | perony: `width`, `height`, `sheltered`; zadaszenia: `height`, `min_height`, `min_level`; stacje i nastawnie: `name`, `ref` |
| `prop` | obiekty punktowe, ogrodzenia i mury, linie energetyczne, szpalery drzew | punkty: klucze OSM (`barrier`, `natural`, `power`, `highway`, `railway`, `amenity`, `leisure`, `man_made`...), `direction`, `height`; ogrodzenia: `barrier`, `fence_type`, `height`; linie: `power` (`LINE`, `MINOR_LINE`) |
| `water` | obszary wodne | `landuse`, `natural`, `water`, `surface` |

### 4.3. `<param>`

Parametr spoza schematu rodzaju zapisuje się jako `<param name="..." value="..."/>` wewnątrz elementu.

| Parametr | Element | Znaczenie |
|---|---|---|
| `clearance` | `road` na moście | Prześwit pod pomostem nad każdą drogą i torem, które most przecina [m]. |
| `pier_spacing` | `road` na moście | Rozstaw filarów mostu [m]. |
| `shoreline_seed` | `water` | Ziarno kształtu linii brzegowej. |

## 5. Zapis

Narzędzie zapisujące scenerię zachowuje się deterministycznie:

- pierwsza zmiana elementu w sektorze tworzy plik sektora (domyślnie `sectors/<id>.xml`) i dopisuje `<sector>` do `scenery.xml`;
- istniejący sektor zachowuje plik wskazany w spisie;
- sektor, w którym nie zostało nic do zapisania, traci swój plik i wpis w spisie;
- element jest zapisany w pliku każdego sektora, w którym leży jego fragment;
- atrybuty elementu po `id` są zapisywane w kolejności alfabetycznej;
- plik, którego treść się nie zmieniła, nie jest zapisywany ponownie.
