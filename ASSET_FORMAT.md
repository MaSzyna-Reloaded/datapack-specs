# Opis obiektu — asset.xml i prefab.xml

Status: projekt specyfikacji, format 1. Schemat: [asset.xsd](asset.xsd) (XML Schema 1.0), jego typy wspólne z opisem scenerii w [common.xsd](common.xsd).

## 1. Zakres

Obiekt pakietu danych - budynek, latarnia, peron, pojazd - to folder. Folder zawiera modele glTF obiektu, jego tekstury i dźwięki oraz jeden opis, `asset.xml`. Prefabrykat - obiekt złożony skryptem z innych obiektów - to folder z `prefab.xml` i jego skryptem Lua.

`asset.xml` jest jedynym źródłem znaczenia obiektu i opisuje go w całości: jego modele, znaczenie ich węzłów, światła, części interaktywne, kolizje, poziomy szczegółów, emitery, dźwięki, odprowadzanie wody, źródła ciepła, znaczenie materiałów i klipów, malowania, rzuty zdjęć, warstwy świateł, kanały i metadane; dla pojazdu również jego warianty, fizykę, kabiny, role, osprzęt, zdarzenia dźwiękowe i malowania przewoźników.

glTF daje tylko geometrię: hierarchię i nazwy węzłów, przekształcenia, siatki, UV, szkielety i cele morfingu, materiały PBR, tekstury, klatki kluczowe animacji i strukturę poziomów szczegółów. Opis wiąże się z glTF jednym kluczem: węzeł ścieżką od korzenia modelu (np. `Lyd1/Exterior/Flap_F_L`), materiał i klip nazwą. `semantic_id` jest znaczeniem, nigdy kluczem powiązania.

Datapack, który czyta gra, powstaje z glTF i `asset.xml`: budowanie zapisuje znaczenie z opisu w glTF pakietu w postaci [profilu modeli](MODEL_FORMAT.md) i [profilu pojazdów](DRAFT_VEHICLE_FORMAT.md). Gra nigdy nie czyta `asset.xml` ani źródłowego glTF.

Nazwy atrybutów i elementów to klucze profili, dosłownie: jedno słownictwo służy extras glTF i XML. Znaczenie klucza, jego jednostki i zakresy podaje profil; ten dokument podaje, gdzie klucz stoi w XML.

## 2. Pliki

| Plik | Miejsce | Zawartość |
|---|---|---|
| `asset.xml` | `<folder obiektu>/asset.xml` | Opis obiektu, korzeń `<asset>` |
| `prefab.xml` | `<przestrzeń robocza>/<nazwa>/prefab.xml` | Opis prefabrykatu, korzeń `<prefab>` |
| Skrypt Lua | obok `prefab.xml` | Skrypt prefabrykatu, wskazany przez `prefab.xml` |

Plik to XML 1.0 w UTF-8. Ścieżki plików folderu są względne wobec folderu i używają `/`. Ścieżki źródeł (eksportów programu do modelowania) są względne wobec katalogu źródeł ustawionego w edytorach.

### 2.1. Konwencje

Opis to dane JSON profilu zapisane jako XML według reguł:

| Reguła | JSON | XML |
|---|---|---|
| R1 | Obiekt z kluczami skalarnymi | Element; każdy skalar (tekst, liczba, wartość logiczna) atrybutem o tej samej nazwie; wartości logiczne `true` / `false` |
| R2 | Tablica liczb | Jeden atrybut, liczby rozdzielone pojedynczymi spacjami: wektor `x y z`, kolor liniowy `r g b`, zakres `min max` |
| R3 | Tablica tekstów bez spacji (identyfikatory, epoki, widoki, warianty, role) | Jeden atrybut, rozdzielony spacjami |
| R4 | Zagnieżdżony obiekt | Element potomny nazwany kluczem, np. `<light_control source="…"/>` |
| R5 | Tablica obiektów | Powtarzane elementy potomne o nazwie w liczbie pojedynczej: `author`, `entry`, `axle` |
| R6 | Mapa według kluczy | Powtarzane elementy z kluczem jako atrybutem: modele według `key`, węzły według `path`, materiały i klipy według `name`, warianty według `key`, tagi OSM jako `<tag k="…" v="…"/>`, warstwy świateł według `slot`, materiały malowania według `material` |
| R7 | Tablica punktów 2D | Jeden atrybut, pary `x y` spłaszczone; punkty 3D (`coupled_pose`) jako trójki `x y z` |

Elementy potomne stoją w kolejności schematu. Każdą część nieoznaczoną jako wymagana można pominąć; brakujący atrybut ma wartość domyślną profilu.

### 2.2. Jednostki

| Wielkość | Jednostka |
|---|---|
| Długość, położenie, rozmiar | m |
| Kąt | rad; atrybuty kończące się na `_deg`, `rotation` dodanego węzła i `angle` maszynisty w stopniach |
| Czas | s; `update_time` w ms |
| Kolor | liniowy RGB (`r g b`) albo RGBA, składowe od 0 do 1 |
| Natężenie światła | cd (`point`, `spot`), lx (`directional`) |
| Temperatura | °C |
| Powierzchnia | m² (`catchment_m2`) |

## 3. glTF i opis

| Dane | Gdzie są |
|---|---|
| Hierarchia i nazwy węzłów, przekształcenia, siatki, UV, szkielety, cele morfingu | glTF |
| Materiały PBR (współczynniki, tekstury), tekstury, obrazy | glTF |
| Klatki kluczowe animacji | glTF |
| Struktura poziomów szczegółów: które węzły są niższymi poziomami których (`MSFT_lod`); węzłów poziomów nie ma poza tym w hierarchii | glTF |
| Puste węzły umieszczające kształty kolizji i punkty mocowania | glTF (albo `<added>`, 7.1) |
| Znaczenie węzłów, materiałów i klipów | `asset.xml` |
| Światła, warstwy świateł, części, kolizje, emitery, dźwięki, odprowadzanie wody, źródła ciepła | `asset.xml` |
| Odległości i histereza LOD, automatyczne LOD, usunięte poziomy | `asset.xml` |
| Malowania, rzuty zdjęć, warianty, kanały, metadane | `asset.xml` |
| Fizyka, kabiny, role, osprzęt, zdarzenia dźwiękowe i malowania przewoźników pojazdu | `asset.xml` |

Extras i rozszerzenia profili w źródłowym glTF są konwencją autorską. Edytor czyta je raz, przy imporcie modelu, jako pierwszy opis obiektu:

| W źródłowym glTF | Do |
|---|---|
| `asset.extras`: `forward_axis`, `left_axis`, `up_axis`, `t3d` | `<axes>`, `<t3d>` modelu |
| `asset.extras`: `osm`, `osm_element`, `geo`, `epochs` | `<osm>`, `<geo>`, `<meta>` z `<period epoch>` za każdą epokę |
| `node.extras` (poza kluczami niżej) | `<node>` |
| `KHR_node_visibility` | `<node visible>` |
| `KHR_lights_punctual` i klucze światła jego węzła | `<light>` |
| `interaction` z `rotation_control` / `translation_control` węzła | `<part>` |
| `smoke_source` | `<emitter>` |
| `drip_line`, `water_outlet`, `heat_source` | `<drip_line>`, `<water_outlet>`, `<heat_source>` |
| `OMI_physics_body`, `OMI_physics_shape` i `semantic_id` węzła ciała | `<collision>` |
| `lod_distances_m`, `lod_hysteresis_m` (w miejsce `MSFT_screencoverage`) | `<lod>` |
| `material.extras` | `<material>` |
| `animation.extras` | `<animation>` |

Po imporcie opis jest znaczeniem obiektu. Późniejszy eksport glTF zmienia tylko jego geometrię; tego, co mówią jego extras, nie czyta się ponownie. Dźwięki i malowania istnieją tylko w opisie: budowanie zapisuje je w pakiecie jako `KHR_audio_emitter` i `KHR_materials_variants`.

## 4. Korzeń `<asset>`

```xml
<asset format="1" type="dynamic" class="rail_vehicle">
  <meta/> <osm/> <geo/> <channels/> <models/> <paintings/> <photos/>
  <variants/> <vehicle/> <liveries/> <imports/>
</asset>
```

| Atrybut | Wartość | Wymaganie |
|---|---|---|
| `format` | Wersja tego formatu: `1`. | Wymagane |
| `type` | `static` (stawiany w świecie) albo `dynamic` (ruchomy). | Opcjonalne; domyślnie `static` |
| `class` | Rodzaj obiektu dynamicznego, nazwa rejestrowana przez grę, np. `rail_vehicle`, `road_vehicle`. | Opcjonalne |

`<models>` jest wymagane; pozostałe elementy są opcjonalne, w kolejności jak wyżej.

## 5. Metadane

### 5.1. `<meta>`

| Atrybut | Wartość |
|---|---|
| `title` | Tytuł. |
| `license` | Licencja, identyfikator SPDX. |
| `started`, `modified` | Kiedy zaczęto pracę i kiedy ostatnio zmieniono opis, `RRRR-MM-DDTgg:mm:ss`. |
| `<excerpt>` | Krótki opis, jeden wiersz tekstu. Opcjonalny. |
| `<description markup="plaintext|markdown">` | Długi opis, tekst bez ograniczenia długości, zwykły albo w markdownie (domyślnie `plaintext`). Opcjonalny. |
| `<period epoch year year_start year_end name preset/>` | Okres kolejowy obiektu, powtarzany: epoka `I` … `VI` (profil 4.1), albo lata - `year`, albo od `year_start` do `year_end` (każde z nich może być otwarte); `name` - nazwa okresu. Atrybut `preset` wskazuje preset epoki, w której buduje się scenerię (tylko w `scenery.xml`). Brak `<period>` oznacza każdą epokę. |

`<authors>` jest rodzeństwem `<meta>` w korzeniu `<asset>` (nie w `<meta>`) i zawiera powtarzany `<author name email roles/>`: autor, jego e-mail i role (`model`, `textures`, `physics`, `sounds`, `photos`, `other`). Tytuł, autorzy i licencja tworzą pakiet XMP glTF pakietu (`KHR_xmp_json_ld`).

`<tag k v/>` powtarzany, po autorach: własne fakty opisu, każdy klucz i wartość, np. `<tag k="region" v="Kaszuby"/>`; klucz występuje raz.

### 5.2. `<osm>` i `<geo>`

`<osm element="way/169274682">` z powtarzanym `<tag k v/>`: tagi OSM opisujące obiekt i element OSM, którym jest (profil 4.2). `<geo lat lng elevation heading/>`: położenie i orientacja początku układu modelu (profil 4.3); `lat` i `lng` są wymagane.

## 6. Kanały

`<channels>` definiuje każdy kanał, który obiekt nazywa: własne kanały instancji (`part.<id>.position`, `headlight.front.left.level`), kanały świata, które czyta (`weather.rain`, `clock.minute`), i kanały symulacji (`axle.0.angle`). Wszystko inne odwołuje się do kanału tylko jego nazwą, w atrybucie `source` (`light_control source="…"`).

```xml
<channels>
  <channel name="part.door.left.0.position" type="number" default="0" min="0" max="1" title="Drzwi lewe"/>
  <channel name="axle.0.angle" type="number" default="0" unit="rad"/>
</channels>
```

| Atrybut `<channel>` | Wartość | Wymaganie |
|---|---|---|
| `name` | Nazwa kanału, segmenty rozdzielone kropkami. | Wymagane, unikalne |
| `type` | `number`, `integer`, `bool`, `text` albo `vec3`. | Wymagane |
| `default` | Wartość przed pierwszą aktualizacją kanału, typu kanału. | Opcjonalne |
| `min`, `max` | Zakres liczby. | Opcjonalne |
| `unit` | Jednostka, np. `rad`, `m`. | Opcjonalne |
| `title` | Nazwa pokazywana człowiekowi. | Opcjonalne |

Sterowanie profilu (`light_control`, `rotation_control`, `playback`, `sound_control`, `smoke_source`, `heat`, `heat_source`) z `source` bierze wartość przed pierwszą aktualizacją kanału z `default` kanału i pomija własne `default` - chyba że jego wartość przed pierwszą aktualizacją różni się od kanałowej (świecące okna zapalone, światła tego samego kanału zgaszone): wtedy zachowuje własne `default`. `default` sterowania bez `source` jest jego stałą wartością (np. `smoke_source`, `heat`).

## 7. Modele

`<models>` zawiera powtarzany `<model>`, co najmniej jeden.

| Atrybut `<model>` | Wartość | Wymaganie |
|---|---|---|
| `key` | Klucz modelu w obiekcie: `model` obiektu z jednym modelem; w pojeździe `exterior`, `low_poly_interior`, `cab_<n>`. | Wymagane, unikalne |
| `file` | glTF modelu w folderze; brak, dopóki model jest czytany ze źródła (`import`) i nie trafił jeszcze do folderu. | Opcjonalne |

Elementy potomne modelu, w tej kolejności:

| Element | Zawartość |
|---|---|
| `<sources origin>` z `<source kind id sha256 file/>`, w nim `<param name value/>` powtórzone | Źródła modelu, każde rodzaju `kind` (raz): `gltf` - eksport zrobiony gdzie indziej (Blender), `t3d` - model gry T3D/E3D, `osm` - budynek OSM (zbudowany z najlepszego, co o nim jest). `id`: plik źródła plikowego (`gltf` w katalogu źródeł; `t3d` jego ścieżka w danych gry, bez rozszerzenia) albo identyfikator zdalnego (element OSM budynku, `way/123`). `origin`: rodzaj źródła, z którego model wzięto i z którego domyślnie jest odświeżany i importowany ponownie (domyślnie `gltf`). Eksport `gltf` edytor tylko czyta, nigdy go nie zapisuje; model zbudowany z innego źródła zapisuje jako `file` (glTF w folderze obiektu). `sha256`: skrót glTF, z którego model wzięto. `<param>`: opcje, z którymi źródło zaimportowano, każda po nazwie `name` (tekst `value`), do ponownego importu z tymi samymi; źródła `osm`: `model` - z czego go zbudowano, `mesh` (siatka 3D), `lod2` (model LoD2) albo `osm` (tagi OSM), bez niej z najlepszego, co jest. Nagłówek (`osm_element`, `<t3d>`) źródła nie wskazuje. |
| `<axes forward_axis left_axis up_axis/>` | Osie, wzdłuż których stoi model, `+X` … `-Z` (profil 4.1). |
| `<t3d model skins textures/>` | Pochodzenie T3D/E3D (profil 4.5): model gry, nazwy slotów w kolejności indeksów, tekstury węzła scenerii. |
| `<node>`, `<added>` | Znaczenie węzłów (7.1). |
| `<lod>`, `<auto_lod>`, `<levels_removed>` | Poziomy szczegółów (7.2). |
| `<material>` | Znaczenie materiałów (7.3). |
| `<animation>` | Znaczenie klipów (7.4). |
| `<light>`, `<light_layer>` | Światła i warstwy świateł (7.5). |
| `<part>` | Części interaktywne (7.6). |
| `<collision>` | Kształty kolizji (7.7). |
| `<emitter>` | Emitery cząstek (7.8). |
| `<sound>` | Dźwięki (7.9). |
| `<drip_line>`, `<water_outlet>`, `<heat_source>` | Odprowadzanie wody i ciepło (7.10). |

### 7.1. Węzły

`<node path="…">` podaje znaczenie węzła glTF pod `path`. Wartość jest w jednym miejscu: światło, część, emiter, dźwięk, kolizja, odprowadzanie wody, źródło ciepła i LOD węzła są osobnymi elementami, nie atrybutami `<node>`.

| Atrybut `<node>` | Wartość (sekcja profilu) |
|---|---|
| `path` | Ścieżka od korzenia modelu, nazwy węzłów złączone `/`. Wymagane, unikalne w modelu. |
| `semantic_id` | Funkcja węzła (4.1, pojazdy §3). |
| `visible` | Domyślna widoczność, `KHR_node_visibility` (4.9); domyślnie `true`. |
| `view_filter` | Widoki, w których rysuje się poddrzewo: `external`, `cab`, `passenger`, `reflection`, `shadow`, `editor` (pojazdy §10). |
| `variants` | Warianty modelu, w których węzeł jest rysowany (4.5). |
| `visibility_range` | Odległości `begin end` [m], w których węzeł jest rysowany. |
| `replacable_texture` | Slot wymiennej tekstury węzła (4.5). |
| `billboard` | `camera` albo `vertical` (pojazdy §7). |
| `repeat`, `repeat_pitch`, `repeat_axis`, `repeat_count`, `repeat_fit` | Część powtarzalna (4.15). |
| `wheel_radius` | Promień toczny kół [m]. |
| `gauge` | Szerokość toru [m]. |
| `mass_kg` | Masa ruchomego członu [kg]. |
| `joint`, `joint_limit_deg` | Rodzaj przegubu członu (np. `hinge`) i jego granice `min max` [°]. |
| `physics_body`, `physics_hint` | Rodzaj ciała symulowanego członu (np. `rigid`) i wskazówka dla jego układu (np. `bone_chain`). |
| `coupled_pose` | Poza łańcucha po sprzęgnięciu, jedno `x y z` na człon, spłaszczone. |
| `source` | Pochodzenie modelowanych danych: rysunki, zdjęcia, pomiary. |
| `light_id`, `light_color`, `light_state`, `light_mode`, `light_threshold`, `light_hours` | Przynależność siatki świateł do grupy świateł i jej tryb (4.6). |
| `light_ambient` | Siatkę świateł zapala światło otoczenia poniżej `light_threshold`, jak w trybie `daylight`. |

| Element potomny `<node>` | Wartość (sekcja profilu) |
|---|---|
| `<visibility_control source equals/>` | Widoczność według kanału (4.9). |
| `<rotation_control/>` albo `<translation_control/>` | Ruch kanałem węzła, którego nikt nie obsługuje: osi, stopnia, lusterka, wycieraczki (4.16). Atrybuty `source`, `axis`, `scale`, `offset`, `default`, `limits`, `time`, `easing`. |
| `<cab_control kind function stand axis mmd range_deg range_m rest/>` | Urządzenie kabiny tak, jak je wymodelowano: rodzaj (`lever`, `switch`, `wheel`, `valve`, `lamp`…), funkcja słowami, stanowisko (`A`, `B`), oś, dawny rodzaj animacji (`rot`, `mov`), zakres ruchu `min max` w ° albo m i położenie spoczynkowe. |
| `<light_control source default/>`, `<light_blink period ratio/>` | Sterowanie i miganie grupy świateł, na siatce świateł z `light_id` bez światła (4.6, 4.7.1). |
| `<pantograph/>` | Kinematyka pantografu (pojazdy 9.1); `animation` nazywa klip, `contact_node` to ścieżka węzła, `height_to_time` to pary `wysokość czas`. |
| `<ik/>` | Łańcuch dwuczłonowy (pojazdy 9.2); `root`, `middle`, `tip` to ścieżki węzłów. |
| `<e3d>` | Własne rekordy submodelu z pliku `.e3d`, z którego model powstał, zachowane, żeby zapisać model znowu jako ten plik (dowolne elementy i atrybuty, `asset.xsd` `sourceRecords`). |

`<node path="">` (pusta ścieżka) to korzeń modelu.

Węzeł niosący światło opisuje jego `<light>`; klucze, których `<light>` nie definiuje (`light_ambient`, `light_state`), mogą zostać na jego `<node>`. Węzeł obsługiwany przez człowieka to `<part>`, który niesie jego sterowanie; węzeł poruszany tylko kanałem niesie sterowanie na `<node>`. Sterowanie każdego węzła jest w jednym miejscu.

`<added name parent position rotation>` dodaje pusty węzeł: `name` pod węzłem `parent` (bez niego pod korzeniem), w `position` [m] i `rotation` (kąty Eulera X Y Z [°]) w układzie rodzica. Przyjmuje wszystkie atrybuty i elementy `<node>` poza `path`. Jego ścieżka to `parent/name`; inne elementy odwołują się do niego tą ścieżką.

### 7.2. Poziomy szczegółów

| Element | Wartość |
|---|---|
| `<lod node distances_m hysteresis_m/>` | Odległości [m], od których każdy poziom `MSFT_lod` węzła ustępuje następnemu, i margines [m], w którym się przełączają. `distances_m` ma jedną liczbę na niższy poziom. |
| `<auto_lod enabled mode levels reduction least_triangles first_distance/>` | Poziomy tworzone z siatek modelu: czy są tworzone, `nodes` (węzły niższych poziomów) albo `meshes` (własne poziomy każdej siatki), ile najwyżej, jaką część trójkątów każdy odejmuje od poprzedniego, najmniejsza siatka dostająca poziomy [trójkąty], odległość pierwszego poziomu [m]. |
| `<levels_removed node names/>` | Poziomy `MSFT_lod` węzła wyjęte, nazwami ich węzłów. |

### 7.3. Materiały

`<material name semantic_id replacable_texture>`: materiał glTF `name`, jego funkcja (4.1) i slot wymiennej tekstury (4.5). Atrybuty materiału zrobionego z `.e3d`: `e3d_material` (jego nazwa w modelu), `external_texture` (tekstura z danych gry, z której jest rysowany, po ścieżce tam). Element `<e3d_material_file>` zachowuje plik `.mat` gry, z którego materiał powstał, żeby zapisać go znowu takim, jakim był (`sourceRecords`). Elementy potomne:

| Element | Wartość (sekcja profilu) |
|---|---|
| `<weather>` z `<wet porosity roughness>`, `<runoff flow speed density min_slope/>`, `<snow max_slope>` | Reakcja na pogodę (4.10.2). `flow` to `slope` albo ścieżka tekstury kierunku. |
| `<heat temperature source default>` | Temperatura powierzchni (4.11.1). |
| `<display type style size/>` | Wyświetlacz (4.17); `type` i `style` to listy nazw, najbardziej szczegółowa pierwsza; `size` w px. |

Maska (`<mask file texCoord/>` w `<wet>`, `<snow>`, `<heat>`) to plik tekstury folderu, próbkowany w przestrzeni liniowej. Budowanie wstawia ją do glTF pakietu.

### 7.4. Klipy

`<animation name semantic_id>` z `<playback mode source input time default speed/>` (4.9): klip glTF `name`, jego funkcja i sposób odtwarzania kanałem.

### 7.5. Światła i warstwy świateł

Każdy element modelu (światło, emiter, dźwięk, linia okapu, wylot wody, źródło ciepła) stoi na węźle glTF albo na węźle, który dodaje:

| Atrybut | Wartość |
|---|---|
| `node` | Ścieżka węzła, na którym jest element. |
| `name`, `parent`, `position`, `rotation` | Węzeł dodany przez element, jak `<added>` (7.1). |

`<light>` to pełna definicja światła (4.7):

| Atrybut | Wartość | Domyślnie |
|---|---|---|
| `type` | `point`, `spot` albo `directional`. | `point` |
| `color` | Liniowy `r g b`. | `1 1 1` |
| `intensity` | cd; lx dla `directional`. | `1` |
| `range` | m; brak oznacza nieskończony. | — |
| `inner_cone`, `outer_cone` | Kąty stożka `spot` [rad]. | `0`, `π/4` |
| `light_shape`, `area_size` | `area` i jego rozmiar `x y` [m] (4.7). | punkt |
| `light_id`, `light_mode`, `light_threshold`, `light_hours` | Grupa świateł i tryb (4.6, 4.7.1). | — |
| `light_attenuation`, `light_angle_attenuation`, `light_shadows`, `light_glare` | Spadek, cienie, poświata (4.7). | silnik |

Elementy potomne: `<light_control source default/>`, `<light_blink period ratio/>`.

`<light_layer slot>` to warstwa świateł malowań modelu (4.6): powierzchnie slotu wymiennej tekstury `slot` świecą teksturą światła każdego malowania, w odcieniu malowania (sekcja 8). `light_id`, `light_mode`, `light_threshold`, `light_hours` i elementy `<light_control>`, `<light_blink>` włączają ją do grupy świateł i podają jej tryb.

### 7.6. Części interaktywne

`<part node>` to węzeł obsługiwany przez człowieka (4.14, pojazdy §5): `<interaction caption states operation target time/>` (wymagany) i ruch części, `<rotation_control/>` albo `<translation_control/>`. Identyfikatorem części jest `semantic_id` jej węzła odczytany według profilu.

### 7.7. Kolizje

`<collision node kind center size motion semantic_id/>` (4.12): kształt w układzie węzła `node`.

| Atrybut | Wartość | Domyślnie |
|---|---|---|
| `kind` | `box`, `convex` (otoczka siatki węzła) albo `mesh` (siatka węzła). | `box` |
| `center`, `size` | Środek i pełny rozmiar prostopadłościanu [m]. | `0 0 0`, — |
| `motion` | Ruch ciała: `static`, `kinematic` albo `dynamic` (`OMI_physics_body`). | `static` |
| `semantic_id` | Rola ciała, np. `vehicle.collision.body`. | — |

### 7.8. Emitery

`<emitter>` z `<smoke_source rate max_particles lifetime speed cone_angle size growth acceleration drag inherit_velocity material source default/>` (4.8).

### 7.9. Dźwięki

```xml
<sound name="Bell" parent="Station" position="-3.1 3.0 5.8" audio="sounds/bell.ogg">
  <source gain="1.0" loop="true"/>
  <emitter type="positional" gain="0.8">
    <positional distanceModel="inverse" refDistance="2" maxDistance="80" rolloffFactor="1"/>
  </emitter>
  <sound_control source="bell.0.ringing" play="nonzero"/>
</sound>
```

`audio` (wymagany) to plik dźwięku folderu, OGG Vorbis albo WAV. `<source gain loop/>` i `<emitter>` z `<positional coneInnerAngle coneOuterAngle coneOuterGain distanceModel refDistance maxDistance rolloffFactor/>` są polami `KHR_audio_emitter`; `<sound_control source default play/>` jest wymagany (4.13).

### 7.10. Odprowadzanie wody i ciepło

| Element | Atrybuty (sekcja profilu) |
|---|---|
| `<drip_line>` z powtarzanym `<edge a b outward/>` | `catchment_m2` (wymagane), `material`, `source` (4.10.3). Krawędzie w układzie węzła. |
| `<water_outlet>` | `catchment_m2` (wymagane), `diameter`, `speed`, `material`, `source` (4.10.3). |
| `<heat_source>` | `shape` (`sphere`, `box`), `radius`, `size`, `falloff`, `temperature` (wymagane), `source`, `default` (4.11.2). |

## 8. Malowania

Malowanie to wariant materiałów modelu, jego własny zestaw kolorów (4.5). Pierwsze malowanie rysuje model. Sceneria i prefabrykaty wskazują malowanie jego `name`.

```xml
<paintings>
  <painting name="photo" source="station/export/skins/photo">
    <material material="Walls" base_color="skins/photo/walls_base_color.png" normal="skins/photo/walls_normal.png" normal_strength="-0.7"/>
    <light layer="walls" tint="0.8627 0.5282 0.098 1" blend="0.3" brightness="0.58"/>
  </painting>
</paintings>
```

| Element / atrybut | Wartość |
|---|---|
| `painting name` | Nazwa malowania. Wymagane, unikalne. |
| `painting source`, `sha256` | Eksport skóry, z którego je wzięto, i jego SHA-256. |
| `painting index_line` | Wiersz indeksu skór gry, z którego powstało. |
| `material material` | Materiał glTF, którego tekstury zastępuje; `base_color`, `orm`, `normal` to pliki folderu, `normal_strength` mnożnik mapy normalnych. |
| `light layer` | Warstwa świateł (7.5) w tym malowaniu: `tint` liniowy RGBA, `blend` od 0 do 1 udział odcienia w miejscach barwionych, `brightness` 0 kolor jak jest, −1 czarny, powyżej 0 jaśniejszy. |

## 9. Zdjęcia

Zdjęcia, z których zrobiono malowanie, i sposób rzutowania ich części na ściany modelu.

| Element / atrybut | Wartość |
|---|---|
| `photo file` | Zdjęcie w folderze. |
| `part points` | Obszar zdjęcia: jego obrys, pary `x y` [px]. |
| `part corners` | Indeksy czterech narożników obrysu w `points`. |
| `part tile` | Część powtarzana na ścianie: szerokość i wysokość kafla [m]. |
| `projections painting` | Rzuty wskazanego malowania. |
| `projections size` | Rozmiar [px] tekstur malowania malowanych ze zdjęć; brak - rozmiar tekstur modelu. |
| `base material`, `file` | Tekstura koloru materiału malowania sprzed rzutów (plik folderu), na której malują się zdjęcia; brak - kolor modelu. Bez rzutów na materiał kolor malowania wraca do niej. |
| `projection material`, `slot` | Materiał i slot ściany. |
| `projection photo`, `part` | Zdjęcie i indeks jego części. |
| `projection size` | Szerokość i wysokość ściany [m]. |
| `projection outline` | Obrys ściany w teksturze materiału, pary UV od 0 do 1. |
| `projection uv` | Czworokąt tekstury, na który przechodzą narożniki części, cztery pary UV. |

## 10. Warianty

Warianty obiektu, np. przebudowy budynku albo wersje pojazdu. Wariant wybiera modele, z których składa się obiekt, i wariant modelu, w którym rysują się jego węzły.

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

| Element / atrybut | Wartość |
|---|---|
| `variant key` | Klucz wariantu. Wymagane, unikalne. |
| `variant variant` | Wariant modelu: rysują się węzły bez `variants` i te, których `variants` go wymieniają. |
| `variant title` | Nazwa pokazywana człowiekowi. |
| `model ref`, `role` | Model wariantu jego kluczem, w roli (`exterior`, `low_poly_interior`, `cab_<n>`); domyślnie rolą jest `ref`. Wariant bez `<models>` składa się ze wszystkich modeli. |

## 11. Pojazd

`<vehicle>` to część pojazdu obiektu dynamicznego. Elementy potomne w tej kolejności: powtarzany `<physics>`, `<cabs>`, `<roles>`, `<fittings>`, `<attachments>`, `<coupler_adapter>`, `<locations>`, `<loads>`, `<cab_shake>`, `<destination_sign>`, `<sound_events>`, `<entries>`, `<includes>`, `<variants>`.

| Atrybut `<vehicle>` | Wartość |
|---|---|
| `physics` | Identyfikator domyślnej fizyki. |
| `pantograph_factors` | Położenia i wysokości pantografów tak, jak czyta je backend fizyki. |
| `joint_cabs` | Kabiny są jednym modelem: każdy numer kabiny rysuje ten sam model kabiny. |

### 11.1. Fizyka

`<physics id backend file parser/>`: fizyka pojazdu jej `id` - backend, który ją symuluje, jej plik w folderze i parser tego pliku, np. `id="maszyna" backend="maszyna_mover" file="lyd1.fiz" parser="maszyna_fiz"`.

### 11.2. Kabiny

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

| Element / atrybut | Wartość |
|---|---|
| `cab id` | Identyfikator kabiny; numery kabin podaje wariant (11.7). Wymagane. |
| `cab model` | Klucz modelu kabiny. |
| `cab light` | Kolor światła kabiny tak, jak zapisuje go definicja backendu (dziewięć liczb). |
| `bounds min max` | Przestrzeń, w której porusza się kamera, w układzie kabiny (przód +Z, lewo +X, góra +Y) [m]. |
| `driver position`, `sit_position`, `angle` | Gdzie maszynista stoi i siedzi [m] i w którą stronę patrzy [°]. |
| `entry label` | Rola urządzenia, nazwa backendu. |
| `entry node` | Węzeł urządzenia, ścieżka w modelu kabiny. |
| `entry animation`, `offset`, `scale`, `friction` | Jak węzeł się porusza: `rot` albo `mov`, jego przesunięcie, skala i tarcie. |
| `entry end_value`, `end_scale` | Wartość, przy której zmienna skala osiąga `end_scale`. |
| `entry numbers` | Liczby, które rola przyjmuje przed kształtem, np. wagon i jego wartość. |
| `entry type` | Rodzaj przycisku, np. `impulse`, `toggle`. |
| `entry mmd value` | Wpis backendu jeszcze niemodelowany: jego klucz i słowa. |
| `sound increase decrease` | Dźwięki ruchu urządzenia w górę i w dół; `<position value file/>` dźwięk w położeniu. |
| `parameters target script update_time` | Ekran rysowany skryptem: jego cel, skrypt, odstęp [ms] (0 domyślny, −1 raz); `<value k v/>` wartości przekazywane skryptowi. |

### 11.3. Role

`<roles>` z powtarzanym `<role name node/>`: węzły nadwozia poruszane ruchem pojazdu, według ról. Role to nazwy rejestrowane przez grę: `front_bogie`, `rear_bogie`, `wheels`, `wipers`, `pantographs`, `swinging` (część zwisająca swobodnie na początku układu węzła). Rola wielu węzłów powtarza `<role>`.

### 11.4. Osprzęt

`<fittings>` z powtarzanym `<fitting/>`: osprzęt końców pojazdu (koniec A to przód), poruszany stanem sprzęgnięcia jego końca.

| Atrybut | Wartość |
|---|---|
| `key` | `coupler_a`, `coupler_b`, `hose_a_left`, `hose_a_right`, `hose_b_left`, `hose_b_right`. Wymagane. |
| `kind` | Rodzaj sprzęgu: `screw`. |
| `coupling_animation` | Klip nadwozia odtwarzany przy sprzęganiu; bez niego osprzęt przechodzi z pozy do pozy. |
| `hook`, `link`, `screw`, `shackle` | Węzły sprzęgu śrubowego: hak, ogniwo wiszące na sworzniu haka, śruba, kabłąk zakładany na hak sąsiada. |
| `hose`, `head` | Szkielet przewodu hamulcowego i jego głowica, węzeł albo kość (`Rig/Skeleton3D:b15`). |

### 11.5. Inne dane

| Element | Wartość |
|---|---|
| `<attachments>` z `<attachment model/>` | Modele rysowane z nadwoziem, ścieżki w danych gry. |
| `<coupler_adapter model length height/>` | Adapter dawany sąsiadowi z innym sprzęgiem: jego model, długość [m], wysokość [m]. |
| `<locations bogies traction_motors/>` | Położenia wzdłuż pojazdu [m] jego wózków i silników trakcyjnych, z przodu ujemne. |
| `<loads>` z `<load name model/>` | Model każdego ładunku, który pojazd wiezie, według nazwy ładunku. |
| `<cab_shake/>` | Jak trzęsie się widok z kabiny: `spring_stiffness`, `spring_damping`, `jolt_scale` (`x y z`), `jolt_limit`, `angle_scale` (`x y`), `engine_scale`, `engine_fade_in_rpm`, `engine_fade_in_factor`, `engine_fade_out_rpm`, `engine_fade_out_factor`. |
| `<destination_sign script parameters instancing background/>` | Tablica kierunkowa rysowana skryptem: skrypt, jego parametry, sposób dzielenia tekstury między pojazdami, tło. |
| `<entries>` z `<entry key value/>` | Wpisy backendu, których opis jeszcze nie modeluje: etykieta i jej słowa. |
| `<includes>` z `<include file>` | Pliki dołączane przez opis backendu, z ich `<entry key value/>`. |

### 11.6. Zdarzenia dźwiękowe

```xml
<sound_event event="horn_low" offset="0.154 2.8038 -1.0572" range="200">
  <sound begin="horn_start.wav" file="horn.wav" end="horn_stop.wav"/>
  <amplitude factor="0.5" offset="0.85"/>
  <frequency factor="0.09" offset="-0.05"/>
</sound_event>
```

| Element / atrybut | Wartość |
|---|---|
| `sound_event event` | Zdarzenie, nazwa rejestrowana przez backend (`engine`, `horn_low`, `wheel_clatter`…). Wymagane, unikalne. |
| `sound_event offset`, `range` | Gdzie brzmi w układzie pojazdu [m], jak daleko je słychać [m]. |
| `sound begin file end` | Początek dźwięku, jego pętla i koniec. |
| `amplitude`, `frequency` | `factor` i `offset` głośności i wysokości: `factor × wejście + offset`, wejściem jest wielkość zdarzenia. |
| `axles` z `<axle place/>` | Osie, przy których brzmi, według miejsc numerowanych przez backend. |

### 11.7. Warianty pojazdu

`<vehicle><variants>` zawiera `<variant key>`: część pojazdu wariantu obiektu o tym samym `key` (sekcja 10). Jego atrybut `physics` wybiera inną fizykę domyślną. Może podawać `<physics>`, `<cabs>` i każdą sekcję z 11.3 do 11.6:

- element listy - `physics` według `id`, rola według `name` i `node`, `fitting` według `key`, `attachment` według `model`, `load` według `name`, `sound_event` według `event` - zastępuje element pojazdu o tym samym kluczu; `remove="true"` go usuwa;
- `<physics extend="true">` nakłada plik wariantu na plik pojazdu; scala je parser, w swoim formacie;
- sekcja jednego elementu (`coupler_adapter`, `locations`, `cab_shake`, `destination_sign`) oraz `<entries>`, `<includes>` zastępują sekcję pojazdu w całości;
- `<cabs>` podaje kabiny wariantu: `<cab number ref/>`, numer kabiny (0 przedział maszynowy, 1 kabina przednia, 2 tylna) i identyfikator kabiny (11.2).

## 12. Malowania przewoźników

`<liveries textures>`: malowania przewoźników pojazdu, tekstury wymiennych slotów nakładane na model z zewnątrz. `textures` to indeks skór gry, z którego je wzięto.

| Element / atrybut | Wartość |
|---|---|
| `livery folder` | Folder tekstur malowania. Wymagane, unikalne. |
| `livery title`, `description`, `license` | Opis malowania. |
| `livery fits` | Klucze wariantów, do których pasuje. |
| `livery epochs` | Epoki, w których jeździło. |
| `livery source`, `sha256` | Eksport, z którego je wzięto, i jego SHA-256. |
| `author name email roles` | Jego autorzy. |
| `years from to` | Lata, w których jeździło. |
| `meta` z `<tag k v/>` i `<source file title author license url/>` | Dowolne dane malowania i materiały, z których powstało. |
| `texture slot base_color orm normal` | Tekstury slotu (4.5). |
| `material slot file` | Plik materiału gry, z którego wzięto slot. |

## 13. Importy

`<imports>` z `<import key source model/>`: model `key` tego opisu zaimportowano z opisu innego obiektu `source`, z jego modelu `model`. Edytor odświeża model z tamtego opisu.

## 14. Prefabrykat

Prefabrykat to folder `<przestrzeń robocza>/<nazwa>/` z `prefab.xml` i jego skryptem Lua. Skrypt stawia elementy prefabrykatu według swoich parametrów; preset to nazwany zestaw parametrów i nadpisań.

```xml
<prefab format="1" script="peron.lua">
  <preset name="120m">
    <parameter name="length" value="120"/>
    <override element="latarnia_peronowa_podwojna#1" hidden="true"/>
    <override element="lawka_dworzec_dwustronna_nr69#1" paintings="ral_6018"/>
  </preset>
</prefab>
```

| Element / atrybut | Wartość | Wymaganie |
|---|---|---|
| `prefab format` | `1`. | Wymagane |
| `prefab script` | Skrypt Lua obok `prefab.xml`. | Wymagane |
| `preset name` | Nazwa presetu. | Wymagane, unikalne |
| `parameter name value` | Parametr skryptu i jego wartość, typu zadeklarowanego przez skrypt: liczba, `true` / `false`, tekst. | Nazwa unikalna w presecie |
| `override element` | Klucz elementu stawianego przez skrypt, np. `lawka#1`. | Wymagane, unikalne w presecie |
| `override hidden` | Element nie jest stawiany. | Opcjonalne |
| `override paintings` | Nazwy malowań (sekcja 8), w których element jest rysowany, rozdzielone spacjami. | Opcjonalne |

## 15. Walidacja

Schemat sprawdza strukturę, typy, wartości atrybutów i klucze: unikalne klucze modeli, ścieżki węzłów, nazwy materiałów i klipów, nazwy kanałów, klucze wariantów, nazwy malowań i foldery malowań przewoźników; istnienie modelu kabiny, modelu wariantu, modelu importu, wariantu pojazdu i malowania rzutu. Edytor sprawdza też:

- każde `source` nazywa kanał z `<channels>`, typu czytanego przez sterowanie;
- każde `node`, `parent` i ścieżka węzła w atrybucie nazywa węzeł modelu albo dodany;
- materiał i klip nazywają istniejące w glTF;
- element stoi na `node` albo na `name`, nie na obu;
- zakresy i reguły profilu dla każdego klucza (MODEL_FORMAT.md §5, DRAFT_VEHICLE_FORMAT.md §15);
- jedno miejsce każdej wartości: żaden węzeł nie jest jednocześnie `<part>` i `<node>` ze sterowaniem, klucze światła są na jego `<light>`.

## 16. Przykłady

- [examples/asset_static.xml](examples/asset_static.xml) — budynek dworca ze zdjęć: OSM, geo, pogoda i ciepło materiałów, lampa, warstwy świateł, komin, dzwon, odprowadzanie wody, źródło ciepła, malowanie i jego zdjęcia.
- [examples/asset_vehicle.xml](examples/asset_vehicle.xml) — lokomotywa wąskotorowa: węzły, osie, światła, części, kolizje, wydech, urządzenia kabiny, fizyka, kabina, role, zdarzenia dźwiękowe, wariant, malowania przewoźników.
- [examples/prefab.xml](examples/prefab.xml) — presety peronu.

Sprawdzenie pliku: `xmllint --noout --schema asset.xsd asset.xml`.
