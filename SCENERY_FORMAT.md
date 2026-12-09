# Sceneria — format opisu

Status: projekt specyfikacji 0.1.0. Części oznaczone **DRAFT** nie mają jeszcze ustalonej zawartości.

## 1. Zakres i reguły wspólne

Sceneria to katalog w pakiecie danych. Jej punktem wejścia jest plik `scenery.xml`, który jest **spisem**: zawiera metadane scenerii i wskazuje pliki z resztą danych. Loader czyta scenerię, idąc za plikami ze spisu.

Dane dzielą się na dwie grupy:

- **dane całego świata**: pojazdy i składy. Loader zawsze czyta je w całości;
- **dane sektorów**: teren, biomy, elementy (modele, drogi, perony, wody) i kolej (tory, trakcja z zasilaniem). Loader czyta je sektorami, według siatki sektorów świata; kawałki kolei sąsiednich sektorów łączą się tam, gdzie spotykają się ich końce.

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
| `<vehicles file>` | Pojazdy i składy. Może wystąpić wiele razy. Inline: węzły `<vehicle>` i `<trainset>`. **DRAFT** | Opcjonalne |
| `<sectors>` | Każdy sektor scenerii: spis tego, jakie sektory ma. | Wymagane |
| `<sector id file>` | Sektor siatki świata (`id`) i jego plik. Inline: zawartość pliku sektora. | — |

Plik wskazany przez `<vehicles>` ma korzeń o tej samej nazwie i zawiera te same węzły co wersja inline.

## 3. Plik sektora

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

| Element | Znaczenie |
|---|---|
| `<models file>` | Plik modeli sektora (6), związany z nim: modele w nim wygenerowane. Co najmniej jeden. |
| `<models file asset>` | Plik rozstawienia sektora (6.1): modele linii albo obszaru (płoty, ławki placu), `asset` - ten, którego jest najwięcej. |
| `<terrain>` | Teren sektora: plik heightmapy i jego malowanie. **DRAFT** |
| `<biome>` | Biom sektora: plik tekstury i kanał tekstury. **DRAFT** |
| `<model>` | Instancja modelu (4.2). |
| `<road>`, `<platform>`, `<water>` | Elementy sektora budowane z ich parametrów (4.3). |
| `<tracks>`, `<roads>`, `<rivers>`, `<tractions>` | Kolej sektora (4.4). |

Element leżący w kilku sektorach, na przykład droga, jezioro albo budynek przecięte granicą sektora, występuje w pliku każdego z tych sektorów z tymi samymi atrybutami. Dzięki temu każdy sektor buduje się bez czytania sąsiadów.

Plik sektora wiąże jego **plik modeli**, domyślnie `sectors/<id>.glb` (6): modele, które on wymienia, to wygenerowane modele sektora, a elementy `<model>` pliku sektora trzymają tylko ich zmiany. Narzędzie znajduje modele sektora po samym jego pliku.

## 4. Elementy sektora

### 4.1. Atrybuty wspólne

| Atrybut | Znaczenie | Wymaganie |
|---|---|---|
| `id` | Źródło elementu: `osm:way/<id>`, `osm:node/<id>`, `osm:relation/<id>`, `bdot10k:<id>`, albo id nadane instancji. | Wymagane |
| `removed` | `true`: elementu nie ma w scenerii. Domyślnie `false`. | Opcjonalne |

### 4.2. `<model>`

Model to dowolny asset postawiony w scenerii: budynek, drzewo, latarnia, ławka. Assety pakietu danych nie mają rodzaju; to, czym jest model, wynika z jego assetu albo z danych źródłowych. Asset jest modelem albo prefabem (skryptem, który przy budowie scenerii rozwija się na kilka modeli); `<model>` zapisuje się tak samo dla obu.

| Atrybut | Znaczenie | Wymaganie |
|---|---|---|
| `asset` | Asset: `<pakiet>:<ścieżka>` - id pakietu danych i ścieżka assetu w nim (`base:nature/tree1`, `0234-1233-122-122:platform/bin`), albo model MaSzyny po swojej ścieżce, `maszyna:<ścieżka>`. Bez niego model jest generowany z danych źródłowych, a jego mesh jest w pliku modeli sektora (6). | Opcjonalne |
| `position` | Gdzie stoi model, `x y z` w metrach, w układzie świata: jego początek (modelu generowanego: środek obrysu na jego gruncie). Domyślnie: tam, gdzie został wygenerowany. | Opcjonalne |
| `rotation` | Obrót wokół początku, `x y z` w stopniach. Domyślnie `0 0 0`. | Opcjonalne |
| `painting` | Malowanie assetu: skiny modelu MaSzyny, rozdzielone `|`. | Opcjonalne |
| `visible` | `false`: ukryty, zostaje w scenerii. **DRAFT** | Opcjonalne |

Każda inna wartość modelu jest `<param>` (5): modelu generowanego to dane źródłowe (słownik OSM), prefabu to parametry jego skryptu. Parametr, którego model nie podaje, ma wartość z danych źródłowych albo z assetu.

| Dane źródłowe | Parametry modelu generowanego |
|---|---|
| budynki, części budynków (`building:part`), modele LoD2 | `building`, `colour`, `material`, `facade_material`, `height`, `levels`, `roof_levels`, `min_height`, `min_level`, `roof_height`, `roof_shape`, `roof_direction`, `roof_orientation`, `wikidata` |
| obiekty punktowe | klucze OSM (`barrier`, `natural`, `power`, `highway`, `railway`, `amenity`, `leisure`, `man_made`...), `direction`, `height` |
| ogrodzenia i mury | `barrier`, `fence_type`, `height` |
| linie energetyczne | `power` (`LINE`, `MINOR_LINE`) |

Zmiana `position`, `rotation` albo `removed` modelu nie zmienia żadnego meshu: narzędzie pokazuje instancję na nowo. Zmiana parametru modelu generowanego buduje jego mesh od nowa.

### 4.3. Parametry elementu budowanego

Pozostałe atrybuty elementu `<road>`, `<platform>` albo `<water>` to wspólne parametry jego rodzaju. Ich nazwy i wartości pochodzą ze słownika OSM. Atrybut, którego element nie podaje, ma wartość z danych źródłowych.

| Rodzaj | Co obejmuje | Atrybuty |
|---|---|---|
| `road` | drogi, ścieżki, skrzyżowania, ronda, miejsca postoju, parkingi, place | `highway`, `surface`, `width`, `lanes`, `lanes_forward`, `lanes_backward`, `maxspeed`, `direction` (`BOTH`, `FORWARD`, `BACKWARD`, `ALTERNATING`), `sidewalk` i `parking` (`NONE`, `BOTH`, `LEFT`, `RIGHT`), `parking_orientation`, `footway`, `designated`, `segregated`, `bridge`, `bridge_structure`, `tunnel` (`NONE`, `YES`, `BUILDING_PASSAGE`, `CULVERT`), `layer` |
| `platform` | perony, zadaszenia peronów, stacje, nastawnie | perony: `width`, `height`, `sheltered`; zadaszenia: `height`, `min_height`, `min_level`; stacje i nastawnie: `name`, `ref` |
| `water` | obszary wodne | `landuse`, `natural`, `water`, `surface` |

### 4.4. Kolej

Plik sektora trzyma tory, przęsła trakcji i źródła zasilania, których środek leży w sektorze, w układzie świata, w kontenerze dla każdego grafu, w którym tory się łączą: `<tracks>` (szyny), `<roads>`, `<rivers>`, oraz `<tractions>`. Tag elementu to jego rodzaj; atrybuty to zapisywane właściwości klas rdzenia (`TrackData`, `TractionData`, `PowerSourceData` libreloaded) różne od domyślnych; `id` jest zapisywane zawsze.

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

| Element | Znaczenie |
|---|---|
| `<tracks>` | Graf szynowy: `<track>` (zwykły tor), `<switch>`, `<turn>`, `<table>`. |
| `<roads>` | Graf drogowy: `<road>`, `<crossing>` (skrzyżowanie dróg). |
| `<rivers>` | Graf wodny: `<river>`, `<tributary>`. |
| `<curve>` toru | Krzywa Béziera trzeciego stopnia: końce `p1`, `p2`, uchwyty `c1`, `c2` względem nich, `roll1`, `roll2`, `radius`. Pierwsza to tor zasadniczy, kolejne to odgałęzienia po kolei (rozjazd: zwrotny); strona rozjazdu wynika z geometrii krzywych. |
| `<traction id>` | Przęsło trakcji: końce przewodu jezdnego i nośnego, przewody, źródło zasilania (`power_supply_name`, `id` elementu `<power_source>`), przęsło obok (`parallel`). |
| `<power_source id>` | Źródło zasilania: gdzie stoi, napięcie, prąd i zabezpieczenia. |

Tory łączą się tam, gdzie spotykają się ich końce (w granicach 2 cm), tylko w swoim grafie; tor przecięty granicą sektora kończy się na granicy w każdym sektorze. Narzędzie generujące buduje kolej sektora z danych źródłowych; dane gry sektora powstają z pliku.

## 5. `<param>`

Wartość modelu inna niż jego własne atrybuty (4.2) i parametr elementu budowanego spoza schematu jego rodzaju zapisuje się jako `<param name="..." value="..."/>` wewnątrz elementu.

| Parametr | Element | Znaczenie |
|---|---|---|
| `clearance` | `road` na moście | Prześwit pod pomostem nad każdą drogą i torem, które most przecina [m]. |
| `pier_spacing` | `road` na moście | Rozstaw filarów mostu [m]. |
| `shoreline_seed` | `water` | Ziarno kształtu linii brzegowej. |

## 6. Plik modeli sektora

`sectors/<id>.glb` zawiera meshe modeli wygenerowanych w sektorze z danych źródłowych (tych bez `asset`), w glTF 2.0:

- węzeł dla każdego modelu, w jego układzie we własnych współrzędnych sektora (od narożnika sektora) - jego początek i obrót: środek obrysu budynku na gruncie, obrócony tak, że oś obrysu jest jego +Z - z jego meshem w tym układzie; `extras` węzła mają `source`, czyli `id` modelu; `position` i `rotation` modelu, gdy nie są podane, są węzła;
- budynek z częściami jest jednym modelem, z częściami w swoim meshu, pod `id` budynku;
- prymityw meshu dla każdej strony atlasu scenerii, na której model leży; `extras` materiału mają `page`, czyli ścieżkę strony - plik nie osadza żadnej tekstury;
- model przecięty granicą sektora ma fragment w pliku modeli każdego swojego sektora, pod tym samym `id`;
- sektor bez wygenerowanych modeli ma plik z samym węzłem głównym.

Narzędzie rysuje model jako jego mesh ustawiony według `position` i `rotation`; gra dostaje eksport scenerii, w którym modele są wypieczone w dane sektorów.

Model, który dane źródłowe stawiają jako asset (latarnia, drzewo, słup, ławka, wiata peronu), jest osobnym `<model asset>`, zapisanym w całości: narzędzie generujące dopisuje te, których plik sektora nie ma, a te, które ma, zostawia bez zmian. Jego `id` to id jego elementu; element z kilkoma takimi modelami daje kolejnym `#1`, `#2`...

### 6.1. Plik rozstawienia sektora

Modele linii albo obszaru - przęsła płotu, donice placu - stoją w pliku rozstawienia swojego rodzaju, `sectors/<id>.<rodzaj>.glb`, wiązanym przez `<models file asset>`: węzeł glTF na każdy, bez meshu, w miejscu i obrocie modelu we własnych współrzędnych sektora; jego `extras` mają `source`, jego `asset`, gdy nie jest assetem pliku, i jego `painting`. Plik jest generowany w całości ze swoim elementem; nie trzyma własnych zmian.

## 7. Zapis

Narzędzie zapisujące scenerię zachowuje się deterministycznie:

- każdy sektor scenerii ma swój `<sector>` w `scenery.xml` i swój plik (domyślnie `sectors/<id>.xml`), który wiąże jego plik modeli (`<models file>`) - bez zmian samo wiązanie;
- istniejący sektor zachowuje plik wskazany w spisie;
- sektor, którego sceneria już nie ma, traci swoje pliki i wpis w spisie;
- plik w folderze sektorów, którego nie wskazuje ani spis, ani plik żadnego sektora, i brakujący wskazany plik to błędy, które narzędzie zgłasza;
- element jest zapisany w pliku każdego sektora, w którym leży jego fragment;
- atrybuty elementu po `id` są zapisywane w kolejności alfabetycznej;
- plik, którego treść się nie zmieniła, nie jest zapisywany ponownie.
