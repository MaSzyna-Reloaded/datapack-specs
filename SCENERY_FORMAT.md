# Sceneria — format opisu

Status: projekt specyfikacji 0.1.0. Części oznaczone **DRAFT** nie mają jeszcze ustalonej zawartości. Schemat: [scenery.xsd](scenery.xsd) (XML Schema 1.0) - spis `<scenery>` i plik sektora `<sector>` -, typy wspólne z opisem obiektu w [common.xsd](common.xsd). Sprawdzenie pliku: `xmllint --noout --schema scenery.xsd <plik>`.

## 1. Zakres i reguły wspólne

Sceneria to katalog w pakiecie danych. Jej punktem wejścia jest plik `scenery.xml`, który jest **spisem**: zawiera metadane scenerii i wskazuje pliki z resztą danych. Loader czyta scenerię, idąc za plikami ze spisu.

Dane dzielą się na dwie grupy:

- **dane całego świata**: pojazdy i składy. Loader zawsze czyta je w całości;
- **dane sektorów**: teren, biomy, elementy (modele, drogi, perony, wody) i kolej (tory, trakcja z zasilaniem). Loader czyta je sektorami, według siatki sektorów świata; kawałki kolei sąsiednich sektorów łączą się tam, gdzie spotykają się ich końce.

Elementy sektora opisują zmiany względem danych źródłowych, z których sceneria została zbudowana (OSM i inne). Element jest wskazany przez swoje źródło. Pole, którego element nie podaje, ma wartość z danych źródłowych.

Materiał, którym rysowany jest mesh, jest nazwany URI, `<schemat>://<ścieżka>`, jak asset (4.2); że to materiał, wynika z miejsca nazwy (powierzchnia meshu, `page`), więc ścieżka nie ma rozszerzenia. Schemat to id paczki danych albo silnika: materiał paczki to plik materiału ścieżki w paczce, `.tres` albo `.res` (`common_facades://<tekstura>`; strona atlasu budynków scenerii, `<paczka>://walls_3`; bazowa paczka gry `reloaded`: `reloaded://water/lake`, `reloaded://water/river`, podstawy stron `reloaded://buildings/walls`, `roofs`, `railings`); `maszyna://<tekstura>` to materiał MaSzyny (`maszyna://beton001`). Nazwa bez schematu albo ze schematem, którego nie ma żaden dostawca, nie wskazuje materiału.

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
  <railways>
    <railway id="201" name="Linia kolejowa nr 201" operator="PKP Polskie Linie Kolejowe S.A."/>
  </railways>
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

| Element | Znaczenie | Wymaganie |
|---|---|---|
| `<scenery format="1">` | Korzeń, wersja formatu. | Wymagane |
| `<meta>` | Metadane opisu obiektu ([ASSET_FORMAT.md](ASSET_FORMAT.md) 5.1): `title`, `license`, `started`, `modified`, `<excerpt>`, `<description markup>`, `<authors>` (rodzeństwo `<meta>`, powtarzany `<author name email roles/>`), powtarzany `<period>` (z `preset` - preset epoki budowania) i powtarzany `<tag k v/>`. | Wymagane |
| `<railways>` | Linie kolejowe, do których odwołują się tory sektorów (atrybut `railway` toru, 4.4): `<railway id name operator/>`. Definicja linii, nie jej zasięgu: sceneria z fragmentem linii ma ją całą. | Opcjonalne |
| `<places>` | Miejscowości świata (`place=*` OSM: miasta, wsie, dzielnice): `<place id place name position lat lon population wikidata/>`, `place` to wartość OSM (`city`, `town`, `village`, `suburb`...). Definicja miejscowości, jak linii kolejowej: sceneria z fragmentem miejscowości ma ją całą. | Opcjonalne |
| `<vehicles file>` | Pojazdy i składy. Może wystąpić wiele razy. Inline: węzły `<vehicle>` i `<trainset>`. **DRAFT** | Opcjonalne |
| `<terrain>` | Teren poza sektorami: dalekie tereny bloków sektorów (6.4). | Opcjonalne |
| `<far file sectors>` | Dalekie tereny jednego bloku sektorów: plik `far/<nazwa>.glb` (6.4) i id sektorów, które blok obejmuje, oddzielone spacjami - wprost, bo id sektora może być dowolnym napisem bez spacji. Jeden `<far>` na blok. | Opcjonalne, wiele razy |
| `<stamps>` | Pieczątki decali scenerii (4.8): po jednym `<stamp>`. | Opcjonalne |
| `<maps>` | Mapy, które narzędzie edycji kładzie na scenerię (2.1): po jednym `<map>`, a po nich etykiety, które nad nimi pokazuje (`<labels>`). | Opcjonalne |
| `<sectors>` | Każdy sektor scenerii: spis tego, jakie sektory ma. | Wymagane, chyba że sceneria nie ma jeszcze sektora |
| `<sector id file>` | Sektor siatki świata (`id`) i jego plik. Inline: zawartość pliku sektora. | — |

Plik wskazany przez `<vehicles>` ma korzeń o tej samej nazwie i zawiera te same węzły co wersja inline.

### 2.1. Mapy

Mapy scenerii stoją w `<maps>`: kafelki mapy (slippy map, `{z}/{x}/{y}`), które narzędzie edycji kładzie na scenerię, żeby według nich ją układać. Jak referencje (4.9) to pomoc narzędzia: gra ich nigdy nie czyta, eksport je pomija. Mapa jest wbudowana - z rejestru narzędzia, wskazana przez `id` (`osm`: OpenStreetMap) - albo własna, podana przez `url`. Narzędzie pokazuje najpierw wbudowane, w kolejności swojego rejestru, potem własne, w kolejności pliku; późniejsza mapa jest rysowana nad wcześniejszą. Sceneria bez `<maps>` (i wbudowana mapa bez swojego `<map>`) ma mapy wbudowane z wartościami domyślnymi.

| Atrybut | Znaczenie | Wymaganie |
|---|---|---|
| `id` | Mapa wbudowana: jej id w rejestrze narzędzia (`osm`). Bez niego mapa jest własna. | Opcjonalne |
| `name` | Nazwa mapy własnej, którą pokazuje narzędzie. | Opcjonalne |
| `url` | Adres kafelków mapy własnej, `{z}`, `{x}` i `{y}` to zoom i numery kafelka: `https://tile.example.org/{z}/{x}/{y}.png`. | Wymagane dla mapy własnej |
| `min_zoom`, `max_zoom` | Zoomy, które ma serwer mapy własnej. Domyślnie `0` i `19`. | Opcjonalne |
| `credit` | Podpis kafelków mapy własnej (atrybucja serwera), pokazywany z nimi. | Opcjonalne |
| `layer` | Warstwa, na której mapa jest pokazywana: `terrain` - położona na terenie, pod wszystkim innym; `map` - nad wszystkim, przezroczysta. Domyślnie `terrain`. | Opcjonalne |
| `opacity` | Krycie mapy, od 0 do 1. Domyślnie `0.5`. | Opcjonalne |
| `visible` | `false`: niepokazywana, zachowana w scenerii. Domyślnie `true`. | Opcjonalne |

Mapa wbudowana, której wszystkie atrybuty mają wartości domyślne, nie jest zapisywana; `<maps>` bez żadnej mapy i bez `<labels>` też nie.

Narzędzie pisze też nad scenerią nazwy tego, co opisują jej źródła (`name` OSM i podobne), jako etykiety: nazwanych budynków (ich nazwa, marka albo operator), punktów (sklepy, usługi, biura..., także te w budynku), ulic i linii kolejowych, miejscowości i ich dzielnic. `<labels>`, po mapach, mówi, które z tych rodzajów pokazuje - każdy `false`: niepokazywany - i czy w ogóle je pokazuje. Jak mapy, etykiety są tylko pomocą narzędzia.

| Atrybut | Znaczenie | Wymaganie |
|---|---|---|
| `buildings` | Etykiety nazwanych budynków. Domyślnie `true`. | Opcjonalne |
| `lines` | Etykiety ulic i linii kolejowych. Domyślnie `true`. | Opcjonalne |
| `places` | Etykiety miejscowości i dzielnic. Domyślnie `true`. | Opcjonalne |
| `pois` | Etykiety punktów. Domyślnie `true`. | Opcjonalne |
| `visible` | `false`: żadna etykieta niepokazywana, rodzaje zachowane. Domyślnie `true`. | Opcjonalne |

`<labels>`, którego wszystkie atrybuty mają wartości domyślne, nie jest zapisywany.

## 3. Plik sektora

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

| Element | Znaczenie |
|---|---|
| `<models file>` | Plik modeli sektora (6), związany z nim: modele w nim wygenerowane. Jego dzieci `<model>` to zmiany tych modeli (4.2). Co najmniej jeden. |
| `<models file asset>` | Plik rozstawienia sektora (6.1): modele linii albo obszaru (płoty, ławki placu), `asset` - ten, którego jest najwięcej. |
| `<models>` | Modele sektora z assetem (4.2): po jednym `<model asset>`. |
| `<roads file>` | Drogi i skrzyżowania sektora (4.5); `file` - ich mesh, wypalony z nich (6.2). |
| `<platforms>`, `<waters>` | Elementy sektora budowane z ich parametrów: po jednym `<platform>`, `<water>` (4.3). |
| `<tracks>`, `<traction>` | Kolej sektora (4.4). |
| `<terrain>` | Teren sektora: heightmapa, zmiany ręczne do niej dołożone i malowanie (4.6). |
| `<biomes>` | Maski biomów sektora: jeden `<biome>` na każdy bióm namalowany na jego gruncie (4.7). |
| `<decals>` | Decale sektora (4.8). |
| `<references>` | Referencje sektora (4.9), ostatnie w jego pliku: obrazki na płaszczyznach, które narzędzie edycji pokazuje, żeby według nich układać scenerię; nigdy nie eksportowane. |

Każdy rodzaj elementu stoi w swoim kontenerze, w kolejności jak wyżej; kontener bez elementów jest pomijany.

Element leżący w kilku sektorach, na przykład droga, jezioro albo budynek przecięte granicą sektora, występuje w pliku każdego z tych sektorów z tymi samymi atrybutami. Dzięki temu każdy sektor buduje się bez czytania sąsiadów.

Plik sektora wiąże jego **plik modeli**, domyślnie `sectors/<id>.glb` (6): modele, które on wymienia, to wygenerowane modele sektora, a elementy `<model>` wewnątrz jego `<models file>` trzymają tylko ich zmiany. Narzędzie znajduje modele sektora po samym jego pliku.

## 4. Elementy sektora

### 4.1. Atrybuty wspólne

| Atrybut | Znaczenie | Wymaganie |
|---|---|---|
| `id` | Źródło elementu: `osm:way/<id>`, `osm:node/<id>`, `osm:relation/<id>`, albo id nadane instancji. | Wymagane |
| `removed` | `true`: elementu nie ma w scenerii. Domyślnie `false`. | Opcjonalne |

### 4.2. `<model>`

Model to dowolny asset postawiony w scenerii: budynek, drzewo, latarnia, ławka. Assety pakietu danych nie mają rodzaju; to, czym jest model, wynika z jego assetu albo z danych źródłowych. Asset jest modelem albo prefabem (skryptem, który przy budowie scenerii rozwija się na kilka modeli); `<model>` zapisuje się tak samo dla obu.

| Atrybut | Znaczenie | Wymaganie |
|---|---|---|
| `asset` | Asset: `<pakiet>://<ścieżka>` - id pakietu danych i ścieżka assetu w nim (`base://nature/tree1`, `0234-1233-122-122://platform/bin`), albo model MaSzyny po swojej ścieżce, `maszyna://<ścieżka>` (`maszyna://models/drzewa/drzewo1`). Bez niego model jest generowany z danych źródłowych, a jego mesh jest w pliku modeli sektora (6). | Opcjonalne |
| `position` | Gdzie stoi model, `x y z` w metrach, w układzie świata: jego początek (modelu generowanego: środek obrysu na jego gruncie). Domyślnie: tam, gdzie został wygenerowany. | Opcjonalne |
| `rotation` | Obrót wokół początku, `x y z` w stopniach. Domyślnie `0 0 0`. | Opcjonalne |
| `painting` | Malowanie assetu: skiny modelu MaSzyny, rozdzielone `|`. | Opcjonalne |
| `visible` | `false`: ukryty, zostaje w scenerii. **DRAFT** | Opcjonalne |

`<model>` modelu generowanego stoi w `<models file>` pliku modeli, w którym jest jego mesh, model z assetem w `<models>` bez `file`.

Każda inna wartość modelu jest `<param>` (5): modelu generowanego to dane źródłowe (słownik OSM), prefabu to parametry jego skryptu. Parametr, którego model nie podaje, ma wartość z danych źródłowych albo z assetu.

Model z assetem może ustawić swoje kanały (MODEL_FORMAT 4.9) jako `<channel name="..." value="..."/>` w sobie: wartość, od której zaczyna kanał `name` instancji, jako tekst. Tak latarnia świeci o zmroku przez kanał swojej grupy świateł, `<channel name="light_mode.00" value="daylight"/>` (MODEL_FORMAT 4.6). Kanał, którego model nie podaje, ma wartość własną assetu.

| Dane źródłowe | Parametry modelu generowanego |
|---|---|
| budynki, części budynków (`building:part`) | `building`, `colour`, `material`, `facade_material`, `height`, `levels`, `roof_levels`, `min_height`, `min_level`, `roof_height`, `roof_shape`, `roof_direction`, `roof_orientation`, `wikidata`, `wikipedia`, `name`, `amenity`, `shop`, `tourism`, `historic`, `religion`, `brand`, `operator`, `addr_street`, `addr_housenumber` |
| obiekty punktowe | klucze OSM (`barrier`, `natural`, `power`, `highway`, `railway`, `amenity`, `leisure`, `man_made`...), `direction`, `height` |
| ogrodzenia i mury | `barrier`, `fence_type`, `height` |
| linie energetyczne | `power` (`LINE`, `MINOR_LINE`) |

Odwołanie `<schemat>://<ścieżka>` wskazuje plik po schemacie: id pakietu danych, `maszyna` (model MaSzyny) albo `scenery` - plik z własnego folderu scenerii, ścieżka względem folderu (`scenery://assets/biomes/bush.glb`). Obrazek referencji (4.9) ma oprócz `scenery` dwa własne schematy: `http`/`https` i `ortho`. Nie ma `file://`: sceneria nie wskazuje niczego spoza swojego folderu.

Zmiana `position`, `rotation` albo `removed` modelu nie zmienia żadnego meshu: narzędzie pokazuje instancję na nowo. Zmiana parametru modelu generowanego buduje jego mesh od nowa.

### 4.3. Parametry elementu budowanego

Element `<platform>` albo `<water>` (w `<platforms>`, `<waters>`) ma atrybuty wspólne (4.1); pozostałe jego atrybuty to wspólne parametry jego rodzaju. Ich nazwy i wartości pochodzą ze słownika OSM. Atrybut, którego element nie podaje, ma wartość z danych źródłowych.

| Rodzaj | Co obejmuje | Atrybuty |
|---|---|---|
| `platform` | perony, zadaszenia peronów, stacje, nastawnie | perony: `width`, `height`, `sheltered`; zadaszenia: `height`, `min_height`, `min_level`; stacje i nastawnie: `name`, `ref` |
| `water` | obszary wodne | `landuse`, `natural`, `water`, `surface` |

### 4.4. Kolej

Plik sektora trzyma tory, przęsła trakcji i źródła zasilania, których środek leży w sektorze, w układzie świata: tory grafu szynowego w `<tracks>`, każdy z linią kolejową, do której należy, sieć trakcyjną w `<traction>` - w sekcjach. Drogi sektora są w `<roads>` (4.5). Tag elementu to jego rodzaj; atrybuty to zapisywane właściwości klas rdzenia (`TrackData`, `TractionData`, `PowerSourceData` libreloaded) różne od domyślnych; `id` jest zapisywane zawsze.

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

| Element | Znaczenie |
|---|---|
| `<tracks>` | Tory sektora: `<track>` (zwykły tor), `<switch>`, `<turn>`, `<table>`. |
| atrybuty toru | `id`; `railway` - linia kolejowa, `id` elementu `<railway>` indeksu (2): jej numer (`ref` relacji OSM `route=railway`), a bez numeru nazwa; tor kilku linii należy do linii o najniższym numerze; `sources` - drogi, wzdłuż których biegnie tor z kilku (po przecinku); `speed_limit` [km/h] (`maxspeed` OSM), `width` (rozstaw [m]), `structure` (`none`, `bridge`, `tunnel`), `bed` (`crushed_stone`, `gravel`, `dirt`, `slab`, `embedded`), `sleeper_kind` (`concrete`, `wood`, `steel`), `friction`, `joint_spacing`, `formation_height`... - wyliczenie po nazwie. Zelektryfikowanie linii nie jest cechą toru: z niego powstaje `<traction>`. |
| `<curve>` toru | Krzywa Béziera trzeciego stopnia: końce `p1`, `p2`, uchwyty `c1`, `c2` względem nich, `roll1`, `roll2`, `radius`. Pierwsza to tor zasadniczy, kolejne to odgałęzienia po kolei (rozjazd: zwrotny); strona rozjazdu wynika z geometrii krzywych. |
| `<section id name>` | Sekcja sieci: źródło zasilania i przęsła, które zasila; `id` i `name` opcjonalne. Przęsła bez zasilania są w sekcji bez `<power_source>`. |
| `<power_source id>` | Źródło zasilania sekcji: gdzie stoi, napięcie, prąd i zabezpieczenia. Co najwyżej jedno w sekcji. |
| `<span id>` | Przęsło sieci między dwoma masztami: końce przewodu jezdnego i nośnego, przewody, przęsło obok (`parallel`). Zasila je źródło jego sekcji. |

Tory łączą się tam, gdzie spotykają się ich końce (w granicach 2 cm), tylko w swoim grafie - drogowy nigdy z szynowym; tor przecięty granicą sektora kończy się na granicy w każdym sektorze. Narzędzie generujące buduje kolej sektora z danych źródłowych; dane gry sektora powstają z pliku.

### 4.5. Drogi

Drogi sektora i ich skrzyżowania stoją w `<roads>`, zapisane w całości, w układzie świata. Narzędzie generujące tłumaczy na nie dane źródłowe; narzędzie edytujące zmienia je tutaj. Ich mesh jest z nich wypalany (6.2) - nikt go nie edytuje. Nasyp albo wykop pod drogą jest terenu, nie drogi: mesh drogi kończy się na zewnętrznej krawędzi jej boków; dwie jezdnie rozdzielone pasem zieleni to dwie drogi.

| Element | Znaczenie |
|---|---|
| `<road id>` | Odcinek drogi: oś - jedna `<curve>` jak toru (4.4) - i przekrój. `id` jak toru: `<sektor>.road.<źródło>#<część>:<n>`. |
| atrybuty drogi | `width` - szerokość jezdni na początku osi [m], `width_end` - na jej końcu, gdy się zmienia (płynnie, bez załamania krawędzi); `lanes_forward`, `lanes_backward` - pasy zgodne i przeciwne do osi (ruch prawostronny: patrząc wzdłuż osi zgodne po prawej); `surface` (`asphalt`, `concrete`, `paving`, `gravel`, `dirt`), `centre_line` - linia między kierunkami (`none`, `dashed`, `solid`, `double`), `median` - co rozdziela kierunki: `none` (sama linia środkowa), `painted` (wymalowany pas wyłączony z ruchu), `island` (wyspa na krawężniku), `median_width` - jego szerokość [m]; `side_left`, `side_right` - boki drogi patrząc wzdłuż osi: `none`, `shoulder` (pobocze z linią krawędziową, za nim skarpa), `sidewalk` (chodnik podniesiony na krawężniku), `side_left_width`, `side_right_width` - ich szerokość [m]; `speed_limit` [km/h], `structure` (`none`, `bridge`, `tunnel`), `friction`; `sources` - drogi źródłowe, wzdłuż których biegnie, z kilku (po przecinku). |
| `<junction id position>` | Skrzyżowanie: środek (`position`) i ramiona; `id` - źródło jego węzła (`osm:node/<id>`). Zapisane w całości w pliku każdego sektora, do którego sięga. |
| `<arm direction width side_left side_right>` | Ramię skrzyżowania: kierunek, w którym droga opuszcza skrzyżowanie (`x z`, z góry), szerokość jej jezdni [m] i jej boki tam, patrząc ze skrzyżowania (jak boki drogi, z szerokościami). Ramieniem jest droga, której koniec leży w środku skrzyżowania i która wychodzi w tym kierunku. |

Nawierzchnia skrzyżowania to końce ramion połączone zaokrąglonymi narożnikami; drogi są rysowane do jej brzegu, a boki narożników łączą boki ramion: pobocza z liniami krawędziowymi, chodniki z krawężnikami. Linie na jezdni nie są zapisywane: mesh rysuje je z przekroju drogi - przerywane między pasami jednego kierunku, `centre_line` między kierunkami, krawędziowe przy poboczach (na skrzyżowaniu biegną wzdłuż narożników), kreski liczone wzdłuż całej drogi.

### 4.6. Teren

Teren sektora stoi w `<terrain>`: jego heightmapa, zmiany ręczne dołożone do niej i malowanie. Pliki są w układzie świata (6.3).

| Element | Znaczenie |
|---|---|
| `<heightmap file height_scale>` | Heightmapa sektora. Wysokość terenu nad poziomem morza [m] to wartość heightmapy × `height_scale`. `height_scale` - liczba dziesiętna, domyślnie `1`. |
| `<sculpting file>` | Opcjonalny. Zmiany ręczne dołożone do terenu zbudowanego: wysokości w metrach dodawane do heightmapy (po `height_scale`), zachowane przy ponownym zbudowaniu. Rysowany teren = heightmapa × `height_scale` + sculpting. |
| `<painting file>` | Malowanie terenu zbudowanego: tekstury i flagi każdego piksela (6.3). |
| `<repainting file>` | Opcjonalny. Ręczne malowanie terenu dołożone do `<painting>`: piksele, które ręcznie namalowano; zachowane przy ponownym zbudowaniu (6.3). |

### 4.7. Biomy

Maski biomów sektora stoją w `<biomes>`: jeden `<biome>` na każdy bióm namalowany na gruncie sektora. Bióm bez maski w sektorze nic tam nie rośnie; sektor bez `<biomes>` nie rośnie żadnego bioma.

| Element | Znaczenie |
|---|---|
| `<biome id file>` | Maska biomu `id` - biomu sceny, zdefiniowanego poza tym formatem (dane budowania sceny): jej PNG (6.5). |

### 4.8. Decale i pieczątki

**Decal** to pieczątka (obraz, na przykład graffiti) położona na powierzchni budynku, bariery, mostu lub tunelu. Jest ustawiona jako pudełko w układzie świata: obraz rzutowany jest przez pudełko wzdłuż jego głębokości. Decal nie jest przywiązany do modelu, na którym został położony; zostaje tam, gdzie go postawiono.

**Pieczątka** (stamp) to obraz decala, plik z katalogu scenerii, zwykle `assets/decals/`. Spis (`<stamps>` w `scenery.xml`) trzyma pieczątki scenerii; decal wskazuje swoją pieczątkę przez `id`.

| Element | Atrybut | Znaczenie | Wymaganie |
|---|---|---|---|
| `<stamp>` | `id` | Nazwa pieczątki, unikalna w scenerii (`stamp#<n>`). | Wymagane |
| | `image` | Plik obrazu, względem katalogu scenerii. | Wymagane |
| | `corners` | Cztery rogi prostokąta fotografii, `x0 y0 x1 y1 ...` w pikselach obrazu, dla perspektywy. | Opcjonalne |
| | `name` | Nazwa, którą pokazuje narzędzie. | Opcjonalne |
| | `outline` | Kontur pieczątki, wielokąt `x0 y0 x1 y1 ...` w pikselach obrazu. | Opcjonalne |
| | `background` | Punkty wskazane na tle obrazu, `x0 y0 x1 y1 ...` w jego pikselach: tło usunięte. | Opcjonalne |
| | `selection` | Co usuwa punkt tła: `area` - podobne do niego piksele z nim połączone, `colour` - podobne do niego piksele na całym obrazie. Zapisywane z `background`. | Opcjonalne |
| | `tolerance` | Jak daleko kolor piksela może być od koloru punktu, żeby został z nim usunięty, od 0 (ten sam kolor) do 1 (czarny i biały). Zapisywane z `background`. | Opcjonalne |
| | `feather` | Zewnętrzna część tolerancji, na której cięcie zanika, od 0 do 1. Zapisywane z `background`. | Opcjonalne |
| | `alpha_cut` | Przezroczystość obrazu, poniżej której piksel nie jest rysowany, od 0 do 1. Domyślnie `0.5`. | Opcjonalne |
| `<decal>` | `id` | Nazwa decala, unikalna w scenerii (`decal#<n>`). | Wymagane |
| | `name` | Nazwa, którą pokazuje narzędzie. | Opcjonalne |
| | `stamp` | `id` pieczątki. | Wymagane |
| | `position` | Jego środek, `x y z` w metrach, w układzie świata. | Wymagane |
| | `rotation` | Jego obrót, `x y z` w stopniach. Domyślnie `0 0 0`. | Opcjonalne |
| | `size` | Rozmiar pudełka w metrach: `x` i `z` w poprzek powierzchni, `y` jego głębokość. | Wymagane |
| | `colour` | Odcień `#rrggbb`. Domyślnie `#ffffff`. | Opcjonalne |
| | `opacity` | Nieprzezroczystość, od 0 do 1. Domyślnie `1`. | Opcjonalne |
| | `normal_fade` | Jak bardzo decal gaśnie tam, gdzie powierzchnia odwraca się od niego, od 0 do 1. Domyślnie `0`. | Opcjonalne |
| | `range` | Odległość [m], w której decal jest rysowany. Domyślnie `150`. | Opcjonalne |

Decal leży w sektorze, którego plik go trzyma; decal przeniesiony do innego sektora przechodzi do pliku tego sektora. Obrazy pieczątek są bezstratne (PNG); pieczątka nie ma mapy normalnych.

### 4.9. Referencje

Referencje sektora stoją w `<references>`, ostatnich w jego pliku: obrazki położone na płaszczyznach, które narzędzie edycji pokazuje, żeby według nich układać scenerię - ortofotomapa pod terenem, zdjęcie stacji postawione obok niej, rysunek układu torów. To pomoc narzędzia: gra ich nigdy nie czyta, eksport je pomija; nie zmieniają żadnej budowy sektora. Referencja jest w pliku sektora, w którym leży jej `position`; przesunięta do innego sektora, przechodzi do jego pliku. Sektor może mieć ich wiele.

| Atrybut | Znaczenie | Wymaganie |
|---|---|---|
| `id` | `reference#<n>`, unikalne w scenerii. | Wymagane |
| `name` | Nazwa, którą pokazuje narzędzie; bez niej `id`. | Opcjonalne |
| `uri` | Obrazek (niżej). | Wymagane |
| `position` | Środek płaszczyzny, `x y z` w metrach, w układzie świata. | Wymagane |
| `rotation` | Obrót płaszczyzny wokół jej środka, `x y z` w stopniach. Domyślnie `0 0 0`. | Opcjonalne |
| `size` | `szerokość wysokość` w metrach: rozmiar płaszczyzny wzdłuż jej własnych X i Z. | Wymagane |
| `opacity` | Krycie obrazka rysowanego na scenerii, od 0 do 1. Domyślnie `0.5`. | Opcjonalne |
| `visible` | `false`: niepokazywana, zachowana w scenerii. Domyślnie `true`. | Opcjonalne |

Bez obrotu referencja leży płasko, północą do góry, jak obrazy terenu (6.3): góra obrazka w stronę +Z (północ), jego prawa strona w stronę -X (wschód - X świata rośnie na zachód). `rotation="-90 0 0"` stawia ją pionowo, czytaną od południa.

| `uri` | Obrazek |
|---|---|
| `scenery://<ścieżka>` | Plik obrazka z folderu scenerii (PNG, JPEG, WebP), ścieżka względem folderu: `scenery://references/station.jpg`. Ścieżka wychodząca poza folder (`..`) jest odrzucana; plik spoza folderu najpierw kopiuje się do folderu. |
| `http://...`, `https://...` | Obrazek w sieci (PNG, JPEG, WebP). Narzędzie pobiera go do własnej pamięci podręcznej, nigdy do folderu scenerii. |
| `ortho://<kwadrat>` | Ortofotomapa kwadratu siatki po id kwadratu: `ortho://PL92-E0437-N0702` - polskiego Geoportalu, kwadratu siatki PUWG 1992, 1024 px na jego 1024 m (1 px = 1 m). Narzędzie pobiera ją do własnej pamięci podręcznej. |

Narzędzie importujące może dodać referencję `ortho://` każdego importowanego kwadratu: leżącą płasko na najniższym gruncie kwadratu, `size` kwadratu, jej środek w środku kwadratu.

## 5. `<param>`

Wartość modelu inna niż jego własne atrybuty (4.2) i parametr elementu budowanego spoza schematu jego rodzaju zapisuje się jako `<param name="..." value="..."/>` wewnątrz elementu.

| Parametr | Element | Znaczenie |
|---|---|---|
| `shoreline_seed` | `water` | Ziarno kształtu linii brzegowej. |
| `light_mode` | wygenerowany budynek (`model`) | Kiedy świecą jego okna: `daylight` albo `hours`, jak `light_mode` warstwy świateł (MODEL_FORMAT 4.6). Domyślnie: reguła budynku narzędzia generującego. |
| `light_threshold` | wygenerowany budynek (`model`) | Poziom światła otoczenia, poniżej którego świecą jego okna (MODEL_FORMAT 4.6); `0` nigdy. Domyślnie: reguła narzędzia generującego. |
| `light_hours` | wygenerowany budynek (`model`) | Godziny, w których świecą jego okna, `od do` - dwie liczby, zakres może przechodzić przez północ (MODEL_FORMAT 4.6). Domyślnie: reguła narzędzia generującego. |

## 6. Plik modeli sektora

`sectors/<id>.glb` zawiera meshe modeli wygenerowanych w sektorze z danych źródłowych (tych bez `asset`), w glTF 2.0:

- węzeł dla każdego modelu, w jego układzie we własnych współrzędnych sektora (od narożnika sektora) - jego początek i obrót: środek obrysu budynku na gruncie, obrócony tak, że oś obrysu jest jego +Z - z jego meshem w tym układzie; `extras` węzła mają `source`, czyli `id` modelu; `position` i `rotation` modelu, gdy nie są podane, są węzła;
- budynek z częściami jest jednym modelem, z częściami w swoim meshu, pod `id` budynku; `extras` jego węzła mają też regułę jego okien: `light_mode`, `light_threshold`, `light_hours` i ich światło, `light_color` - liniowe, białe jego natężenia (MODEL_FORMAT 4.6) - wszystkie jego świecące okna razem, jego `<param>` (5) w ich miejsce, oraz `light_window_colours`, kolory jego świecących okien: obiekt nazwy koloru - `warm` (żarówki domu), `neutral_white`, `cold_white`, `red`, `tv_blue` (telewizora) - na jego udział w oknach, 0 lub więcej (udziały nie muszą sumować się do 1, każdy jest udziałem w ich sumie; kolor pominięty ma 0; kolor każdego okna wybiera z udziałów narzędzie generujące; bez niego lub bez udziału powyżej 0 każde okno `warm`), np. `{"warm": 0.6, "neutral_white": 0.25, "cold_white": 0.13, "red": 0.01, "tv_blue": 0.01}`; model bez niej nigdy nie świeci;
- prymityw meshu dla każdej strony atlasu scenerii, na której model leży; `extras` materiału mają `page`, czyli nazwę materiału strony (1: `<paczka>://<strona>`) - plik nie osadza żadnej tekstury;
- model przecięty granicą sektora ma fragment w pliku modeli każdego swojego sektora, pod tym samym `id`;
- sektor bez wygenerowanych modeli ma plik z samym węzłem głównym.

Strona atlasu budynków to plik materiału paczki atlasu, kopia materiału bazowej paczki jej części z jej teksturami; ma swój kolor, ORM, strona ścian - mapę normalnych i maskę świateł - od szarej do białej tam, gdzie świeci okno, według natężenia okna, warstwę świateł formatu modelu (MODEL_FORMAT 4.6) strony: ściany budynku świecą tam, kiedy mówi jego reguła, jego światłem - każde okno w jednym z jego kolorów (`light_window_colours`) -, reszta nigdy.

Narzędzie rysuje model jako jego mesh ustawiony według `position` i `rotation`; gra dostaje eksport scenerii, w którym modele są wypieczone w dane sektorów.

Model, który dane źródłowe stawiają jako asset (latarnia, drzewo, słup, ławka, wiata peronu), jest osobnym `<model asset>` w `<models>` sektora bez `file`, zapisanym w całości: narzędzie generujące dopisuje te, których plik sektora nie ma, a te, które ma, zostawia bez zmian. Jego `id` to id jego elementu; element z kilkoma takimi modelami daje kolejnym `#1`, `#2`...

### 6.1. Plik rozstawienia sektora

Modele linii albo obszaru - przęsła płotu, donice placu - stoją w pliku rozstawienia swojego rodzaju, `sectors/<id>.<rodzaj>.glb`, wiązanym przez `<models file asset>`: węzeł glTF na każdy, bez meshu, w miejscu i obrocie modelu we własnych współrzędnych sektora; jego `extras` mają `source`, jego `asset`, gdy nie jest assetem pliku, jego `painting`, jego `range` - liczbę, odległość [m] od kamery, do której model jest rysowany; bez niego model nie ma własnej granicy - i jego `channels` - obiekt: nazwa kanału -> wartość, od której zaczyna kanał instancji, jako tekst, jak `<channel>` modelu (4.2), np. `{"light_mode.lamp": "daylight"}`; bez niego kanały mają wartości własne assetu. Plik jest generowany w całości ze swoim elementem; nie trzyma własnych zmian.

### 6.2. Plik dróg sektora

`sectors/<id>.roads.glb`, wiązany przez `<roads file>`, to mesh dróg i skrzyżowań sektora wypalony z jego `<roads>` (4.5): jezdnie, pobocza, nawierzchnie skrzyżowań, linie. Węzeł glTF na każdy kwadrat 128 m sektora, który ma coś z dróg, w jego własnych współrzędnych; prymityw na stronę atlasu dróg scenerii, `extras` materiału mają `page`, czyli nazwę materiału strony (1) - plik nie osadza żadnej tekstury. Plik jest wypalany w całości przy każdej zmianie dróg sektora; nie trzyma własnych zmian.

### 6.3. Pliki terenu sektora

Pliki terenu sektora leżą w katalogu scenerii i wiąże je `<terrain>` (4.6):

- `sectors/<id>.heightmap.exr` i `sectors/<id>.sculpting.exr`: OpenEXR, linie skanowane, jeden kanał 32-bitowy float o nazwie `Y`, kompresja ZIP (bezstratna);
- `sectors/<id>.painting.png`: PNG RGBA8. R - id tekstury bazowej, G - id nakładki, B - mieszanie (blend), A - flagi: bit 0 dziura, bit 1 nawigacja, bit 2 autoshader. Id tekstur są id z atlasu terenu scenerii.
- `sectors/<id>.repainting.png` (opcjonalny): PNG RGBA8; R = 255 tam, gdzie ręcznie nic nie namalowano. Rysowane malowanie to `painting`, na którego pikselach o R różnym od 255 leżą R, G i B z `repainting`; kanał A (flagi) zawsze z `painting` - w `repainting` nieużywany (0).

Wszystkie obrazy mają północ u góry i wschód w prawo; piksel (0,0) to narożnik północno-zachodni. 1 px = 1 m, a bok obrazu to rozmiar sektora: 1024 px.

### 6.4. Dalekie tereny

`far/<nazwa>.glb`, wiązany przez `<far file>` (2), to siatka terenu bloku sektorów widziana z daleka: uproszczona siatka wysokości w układzie świata (6.3), w metrach. Kolor i normalne gruntu są w dwóch mapach osadzonych w pliku - tekstury glTF są w nim, nie w osobnych plikach. Sektory bloku wymienia `sectors`. Plik jest wyliczony w całości z terenu tych sektorów i nie trzyma własnych zmian.

### 6.5. Maski biomów sektora

`sectors/<id>.biome.<biome id>.png`, wiązany przez `<biome id file>` (4.7), to maska jednego biomu: PNG w skali szarości, 8 bitów na piksel, o boku w pikselach równym rozmiarowi sektora w metrach (1024 px dla sektora 1024 m): piksel co 1 m nad kwadratem sektora, północ u góry i wschód w prawo jak obrazy terenu, na tej samej siatce co malowanie (6.3). Wartość piksela to gęstość biomu, 0 do 255: szansa, że instancja biomu wyrośnie na pikselu; 0 to nic nie rośnie. Każdy biom ma własny kanał na piksel, więc drzewa, trawa i kwiaty malowane są niezależnie na tym samym gruncie.

Maska biomu bez gęstości (wszystkie piksele są 0) nie jest zapisywana: jej plik i `<biome>` znikają.

## 7. Zapis

Narzędzie zapisujące scenerię zachowuje się deterministycznie:

- każdy sektor scenerii ma swój `<sector>` w `scenery.xml` i swój plik (domyślnie `sectors/<id>.xml`), który wiąże jego plik modeli (`<models file>`) - bez zmian samo wiązanie;
- istniejący sektor zachowuje plik wskazany w spisie;
- sektor, którego sceneria już nie ma, traci swoje pliki i wpis w spisie;
- plik w folderze sektorów, którego nie wskazuje ani spis, ani plik żadnego sektora, i brakujący wskazany plik to błędy, które narzędzie zgłasza;
- element jest zapisany w pliku każdego sektora, w którym leży jego fragment;
- atrybuty elementu po `id` są zapisywane w kolejności alfabetycznej;
- plik zapisany przez narzędzie jest poprawny według [scenery.xsd](scenery.xsd);
- plik, którego treść się nie zmieniła, nie jest zapisywany ponownie;
- sculpting, w którym są same zera, nie jest zapisywany: plik i `<sculpting>` znikają;
- repainting, w którym nie ma żadnego namalowanego piksela, nie jest zapisywany: plik i `<repainting>` znikają;
- maska biomu bez gęstości (wszystkie piksele są 0) nie jest zapisywana: jej plik i element `<biome>` znikają;
- bióm usunięty z definicji sceny traci swoje maski i swoje elementy w każdym sektorze;
- referencja (4.9) i mapa (2.1) nigdy nie są eksportowane.

## 8. Przykłady

- [examples/scenery.xml](examples/scenery.xml) — spis: meta scenerii (tytuł, licencja, krótki opis, opis, okresy, tagi), autor, linia kolejowa, miejscowość, daleki teren bloku, pieczątki (jedna z usuniętym tłem), mapy i etykiety oraz sektor.
- [examples/sector.xml](examples/sector.xml) — plik sektora: jego plik modeli i plik rozstawienia, zmiany modeli generowanych (okna budynku zapalane w godzinach), modele z assetem (ich kanały, parametry prefabu, malowanie), drogi i skrzyżowanie, perony, jezioro, tory linii kolejowej i bez linii, sieć trakcyjna w sekcjach, teren, maski biomów, decale i referencje.
