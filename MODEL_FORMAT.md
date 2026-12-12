# Modele — wspólny profil glTF

Status: projekt specyfikacji 0.6.0. Format bazowy: glTF 2.0.

## 1. Zakres i reguły wspólne

Profil opisuje reguły wspólne dla [modeli statycznych](STATIC_MODEL_FORMAT.md) i [dynamicznych](DYNAMIC_MODEL_FORMAT.md).

Własne pola zdefiniowane tutaj znajdują się bezpośrednio w `extras` właściwego obiektu. Klucze opisują konkretne dane lub zachowania. Standardowe dane glTF są źródłem wartości geometrii, materiałów, świateł i animacji.

Dokument definiuje kontrakt docelowy. Zgodność implementacji jest sprawdzana dla wersji wskazanej w `model_format_version`. Obsługa rozszerzenia w formacie, eksporterze i mechanizmie renderowania jest weryfikowana oddzielnie podczas integracji.

## 2. Kontener, układ i zasoby

Model jest zapisany jako poprawny plik glTF 2.0: `.gltf` z zasobami albo `.glb`. Zewnętrzne adresy URI zasobów są względne wobec pliku glTF. Pakiet zawiera wszystkie zależności. Plik GLB może również mieć zależności zewnętrzne, które pakowarka rozwiązuje tak samo.

Profil przyjmuje metry, sekundy i radiany. Model ma jedną domyślną scenę z jednym korzeniem reprezentującym cały obiekt. Układ modelu: +Y w górę, +Z przód obiektu, +X w lewo z perspektywy patrzącego w kierunku +Z. Eksporter przelicza układ narzędzia autorskiego do tego układu. Model może też stać w innych osiach, jeśli deklaruje je nagłówek (`forward_axis`, `left_axis`, `up_axis`, 4.1); importer obraca go wtedy do układu profilu. Bez deklaracji obowiązuje układ profilu, który pozostaje zalecany.

Przekształcenie korzenia w pliku jest jednostkowe. Przekształcenie umieszczenia instancji przechowuje świat. Światła kierunkowe i kamery zachowują własne konwencje osi glTF. Ruchome węzły używają TRS z prawidłowo ustawionym punktem obrotu. Skala mechanizmów jest wypieczona przed eksportem.

Geometria, hierarchia, szkielety, cele morfingu i klipy korzystają z odpowiednich obiektów [glTF 2.0](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html). Nazwy `name` służą prezentacji w narzędziach.

## 3. Standardowe reprezentacje

| Dane autora | Reprezentacja |
| --- | --- |
| Siatka i materiały PBR | `meshes`, `materials`, `textures` |
| Przekształcenie i hierarchia | `nodes` |
| Ruch / obrót / skala | `animations` z kanałami TRS |
| Szkielet i klucze kształtu | `skins`, węzły szkieletu, cele morfingu i animowane `weights` |
| Opcjonalny punkt obserwatora | Kamera glTF przypięta do węzła |
| Światło stożkowe, punktowe lub kierunkowe | `KHR_lights_punctual`: `spot` / `point` / `directional` |
| Silna emisja powierzchni | `emissiveFactor`, `emissiveTexture`, `KHR_materials_emissive_strength` |
| Parametry zmieniające się w czasie | `KHR_animation_pointer` |
| Widoczność gałęzi | `KHR_node_visibility` |
| Poziomy szczegółowości (LOD) | `MSFT_lod` na węźle albo materiale |

Każde rozszerzenie użyte w modelu znajduje się w `extensionsUsed`. Rozszerzenia niezbędne do poprawnej interpretacji modelu znajdują się również w `extensionsRequired`; importer sprawdza je przed utworzeniem instancji. Gdy warianty geometrii polegają na ukrywaniu części, wymagane jest `KHR_node_visibility`. Sterowanie przez wskaźniki wymaga `KHR_animation_pointer`.

Poziomy szczegółowości zapisuje [MSFT_lod](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Vendor/MSFT_lod). Węzeł albo materiał zawierający rozszerzenie jest najwyższym poziomem LOD. Tablica `ids` wskazuje kolejne węzły albo materiały w kolejności malejącej szczegółowości.

Poniższe rozszerzenia mogą być dobierane do materiałów i dystrybucji zasobów:

| Potrzeba | Rozszerzenie |
| --- | --- |
| Szkło, przechodzenie światła | `KHR_materials_transmission`, `KHR_materials_volume`, `KHR_materials_ior` |
| Lakier, odbicia | `KHR_materials_clearcoat`, `KHR_materials_specular` |
| Kierunkowe refleksy, tkaniny | `KHR_materials_anisotropy`, `KHR_materials_sheen` |
| Iryzacja, dyspersja | `KHR_materials_iridescence`, `KHR_materials_dispersion` |
| Materiał niezależny od oświetlenia | `KHR_materials_unlit` |
| Przekształcenie UV | `KHR_texture_transform` |
| Tekstury KTX2/Basis Universal | `KHR_texture_basisu` |
| Kompresja / kwantyzacja geometrii | `KHR_draco_mesh_compression`, `KHR_mesh_quantization` |
| Metadane autorstwa i praw | `KHR_xmp_json_ld` |

Dobór rozszerzeń opiera się na [rejestrze Khronos](https://github.com/KhronosGroup/glTF/blob/main/extensions/README.md). Lista powyżej jest wyborem funkcji dla tego profilu. Każde użycie stosuje semantykę i ograniczenia właściwej specyfikacji rozszerzenia.

Profil nie przenosi kodu shaderów ani grafów materiałów. Wygląd zależny od stanu świata opisują parametry, np. reakcję na pogodę w 4.10, a implementuje go renderer. Dołączanie programów GLSL do glTF próbowało rozszerzenie `KHR_techniques_webgl`, które Khronos zarchiwizował.

## 4. Struktura modelu

### 4.1. Nagłówek

Przykład nagłówka `asset`:

```json
{
  "version": "2.0",
  "extras": {
    "model_format_version": "0.6.0"
  }
}
```


| Klucz w `asset.extras` | Opisana wartość | Przykład | Wymaganie |
| --- | --- | --- | --- |
| `model_format_version` | Wersja profilu modelu. | `"0.6.0"` | Wymagane |
| `osm` | Tagi opisujące model. | `{"natural":"tree"}` | Opcjonalne |
| `osm_element` | Element OSM, którym jest model. | `"way/169274682"` | Opcjonalne |
| `geo` | Położenie i orientacja geograficzna modelu. | `{"lat":54.3520,"lng":18.6466,"elevation":12.5,"heading":90.0}` | Opcjonalne |
| `t3d` | Dane zgodności z T3D/E3D. | `{"skins":["body","cab"]}` | Opcjonalne |
| `forward_axis` | Oś glTF, w którą zwrócony jest przód modelu: `"+X"`, `"-X"`, `"+Y"`, `"-Y"`, `"+Z"`, `"-Z"`. | `"+X"` | Opcjonalne; domyślnie `"+Z"` |
| `left_axis` | Oś glTF, w którą zwrócona jest lewa strona modelu, z tych samych wartości. | `"-Z"` | Opcjonalne; domyślnie `"+X"` |
| `up_axis` | Oś glTF, w którą zwrócona jest góra modelu, z tych samych wartości. | `"+Y"` | Opcjonalne; domyślnie `"+Y"` |
| `epochs` | Epoki kolejowe, w których obiekt występuje (I–VI); po nich i po tagach narzędzie wybiera modele do scenerii danej epoki. | `["IV","V"]` | Opcjonalne; brak oznacza każdą epokę |


`extras.semantic_id` w węzłach, materiałach i animacjach identyfikuje elementy używane przez symulację. Wartości są unikalne w obrębie danej kolekcji modelu i stabilne przy ponownym eksporcie. Typ referencji wynika z pola: `node` wskazuje węzeł, `material` materiał, a `animation` klip. Wartością jest zawsze `semantic_id` docelowego obiektu.

Identyfikator to segmenty rozdzielone kropką, zgodne z `[a-z0-9_]+`, np. `building.clock.minute`, `infrastructure.signal.0.red`, `vehicle.door.left.0`. Zarezerwowane znaczenia konkretnych ścieżek definiują profile. Pozostałe ścieżki są stabilnymi adresami autora. Indeksy porządkowe zaczynają się od zera.

Standardowe referencje glTF i JSON Pointer używają indeksów zgodnie ze standardem. Eksporter aktualizuje je podczas przebudowy tablic. Identyfikatory semantyczne służą wiązaniu modelu z konfiguracją i stanem świata.

### 4.2. Tagi

Model identyfikuje ścieżka jego pliku w pakiecie danych. Semantykę modelu opisują tagi w `asset.extras.osm`. Jest to obiekt, którego klucze i wartości odpowiadają tagom OSM, np. `{"natural":"tree"}` albo `{"building":"train_station"}`. Można podać kilka tagów jednocześnie.

| Klucz w `asset.extras` | Opisana wartość | Przykład | Wymaganie |
|---|---|---|---|
| `osm` | Mapa tagów opisujących przeznaczenie modelu. | `{"natural":"tree"}` | Opcjonalne |
| `osm_element` | Element OSM, którym jest model, w zapisie OSM `<typ>/<id>`; typ to `node`, `way` albo `relation`. | `"way/169274682"` | Opcjonalne |

Model konkretnego obiektu, np. budynku dworca, podaje w `asset.extras.osm_element` jeden element OSM, który jednoznacznie go identyfikuje: obrys budynku albo obiektu. Narzędzie budujące scenerię z OSM odnajduje po nim model elementu i stawia go w miejsce tego elementu. Tagi w `osm` mogą opisywać model ogólniej, element zawsze wskazuje jeden obiekt.

#### 4.2.1. Well-known tag sets

Tabela podaje zestawy tagów rozpoznawane przez narzędzia. Powstała na podstawie kategorii i modeli z `nodebank.txt` MaSzyny oraz odpowiadających im tagów OSM.

| `asset.extras.osm` | Znaczenie | Grupa w `nodebank.txt` |
|---|---|---|
| `{"natural":"tree"}` | Drzewo | Małe drzewka, Duże drzewka |
| `{"natural":"shrub"}` | Krzew | Krzaki |
| `{"landuse":"grass"}` | Trawa | Trawy, Trawy atlas |
| `{"building":"house"}` | Dom mieszkalny | Domki |
| `{"building":"barn"}` | Stodoła | Stodoły |
| `{"building":"apartments"}` | Blok mieszkalny | Bloki, wieżowce |
| `{"building":"industrial"}` | Budynek przemysłowy | Przemysł |
| `{"building":"train_station"}` | Budynek stacyjny lub dworzec | Dworce |
| `{"railway":"signal_box"}` | Nastawnia | Nastawnie |
| `{"railway":"signal"}` | Semafor lub wskaźnik | Semafory i wskaźniki |
| `{"railway":"platform"}` | Peron | Perony |
| `{"railway":"buffer_stop"}` | Kozioł oporowy | Kozły oporowe |
| `{"railway":"level_crossing"}` | Przejazd kolejowo-drogowy | Przejazdy |
| `{"railway":"turntable"}` | Obrotnica | Mosty, wiadukty, tunele, obrotnice |
| `{"barrier":"gate"}` | Brama lub furtka | Bramy |
| `{"barrier":"fence"}` | Ogrodzenie | Ogrodzenia |
| `{"power":"pole"}` | Słup energetyczny | Słupy nN, SN |
| `{"power":"tower"}` | Słup wysokiego napięcia | Słupy WN i NN |
| `{"highway":"street_lamp"}` | Lampa lub latarnia | Lampy i latarnie |
| `{"man_made":"street_cabinet"}` | Szafa techniczna | Obiekty elektryczne, obiekty przytorowe |
| `{"man_made":"bridge"}` | Most lub wiadukt | Mosty, wiadukty, tunele, obrotnice |

### 4.3. Położenie geograficzne

Opcjonalne `asset.extras.geo` opisuje położenie początku układu modelu oraz jego orientację:

| Klucz w `geo` | Opisana wartość | Przykład | Wymaganie |
|---|---|---|---|
| `lat` | Szerokość geograficzna WGS84 w stopniach, od −90 do 90. | `54.3520` | Wymagane, gdy występuje `geo` |
| `lng` | Długość geograficzna WGS84 w stopniach, od −180 do 180. | `18.6466` | Wymagane, gdy występuje `geo` |
| `elevation` | Wysokość w metrach nad średnim poziomem morza. | `12.5` | Opcjonalne |
| `heading` | Kierunek lokalnej osi `+Z` w stopniach, zgodnie z ruchem wskazówek zegara od północy geograficznej. | `90.0` | Opcjonalne; domyślnie `0.0` |

Dla `heading: 0` lokalne `+Z` wskazuje północ, a dla `heading: 90` wschód. Lokalna oś `+Y` wskazuje górę.

### 4.4. Materiały

Materiały zapisuje standardowy obiekt [`material`](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#materials) w tablicy `materials`. Pole `primitive.material` zawiera indeks materiału używanego przez dany prymityw siatki. Brak tego pola oznacza domyślny materiał glTF. Profil nie dodaje własnego formatu materiałów.

| Pole w `material` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
| --- | --- | --- | --- | --- |
| `name` | Nazwa materiału. | `"paint_red"` | — | Opcjonalne |
| `pbrMetallicRoughness.baseColorFactor` | Mnożnik koloru bazowego RGBA. | `[0.8, 0.1, 0.1, 1.0]` | `[1.0, 1.0, 1.0, 1.0]` | Opcjonalne |
| `pbrMetallicRoughness.baseColorTexture.index` | Indeks tekstury koloru bazowego. | `0` | — | Opcjonalne |
| `pbrMetallicRoughness.metallicFactor` | Metaliczność od 0 do 1. | `0.0` | `1.0` | Opcjonalne |
| `pbrMetallicRoughness.roughnessFactor` | Szorstkość od 0 do 1. | `0.7` | `1.0` | Opcjonalne |
| `pbrMetallicRoughness.metallicRoughnessTexture.index` | Indeks wspólnej tekstury szorstkości i metaliczności. | `1` | — | Opcjonalne |
| `normalTexture.index` | Indeks tekstury normalnych. | `2` | — | Opcjonalne |
| `normalTexture.scale` | Mnożnik odchylenia normalnych. | `0.8` | `1.0` | Opcjonalne |
| `occlusionTexture.index` | Indeks tekstury przesłaniania światła otoczenia. | `1` | — | Opcjonalne |
| `occlusionTexture.strength` | Siła przesłaniania od 0 do 1. | `1.0` | `1.0` | Opcjonalne |
| `emissiveTexture.index` | Indeks tekstury emisji. | `3` | — | Opcjonalne |
| `emissiveFactor` | Mnożnik koloru emisji RGB. | `[1.0, 0.8, 0.6]` | `[0.0, 0.0, 0.0]` | Opcjonalne |
| `alphaMode` | Sposób obsługi kanału alfa: `OPAQUE`, `MASK` albo `BLEND`. | `"MASK"` | `"OPAQUE"` | Opcjonalne |
| `alphaCutoff` | Próg odrzucenia fragmentu przy `alphaMode: "MASK"`. | `0.5` | `0.5` | Opcjonalne |
| `doubleSided` | Rysowanie obu stron powierzchni. | `true` | `false` | Opcjonalne |

Każde pole tekstury zawiera `index` wskazujący element tablicy `textures`. Element `texture` wskazuje obraz przez `source` i opcjonalny sposób próbkowania przez `sampler`. Pole `texCoord` wybiera zestaw współrzędnych tekstury; jego domyślna wartość to `0`.

| Tekstura | Wykorzystanie kanałów | Przestrzeń barw |
| --- | --- | --- |
| `baseColorTexture` | RGB: kolor bazowy; A: przezroczystość | sRGB |
| `metallicRoughnessTexture` | G: szorstkość; B: metaliczność | liniowa |
| `normalTexture` | RGB: normalna w przestrzeni stycznej | liniowa |
| `occlusionTexture` | R: przesłanianie światła otoczenia | liniowa |
| `emissiveTexture` | RGB: kolor emisji | sRGB |

| Zastosowanie | Zapis |
|---|---|
| Pełna powierzchnia | `alphaMode: OPAQUE` |
| Wycinanie według kanału alfa: siatka, liść, ogrodzenie | `alphaMode: MASK`, próg `alphaCutoff` |
| Mieszanie przezroczystości | `alphaMode: BLEND` |
| Szkło optyczne | PBR z rozszerzeniami transmission / volume / IOR |
| Powierzchnia dwustronna | `doubleSided` |

Eksporter dobiera tryb do zamierzonego efektu. Przezroczystość pokrycia i transmisja optyczna są niezależnymi własnościami materiału. Szyba z zabrudzeniami może łączyć odpowiednio przygotowane warstwy.

Stała emisja powierzchni jest zapisana w materiale, z opcjonalnym [KHR_materials_emissive_strength](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_emissive_strength). Oświetlenie otoczenia przypisuje się światłu powiązanemu z odpowiednim węzłem.

`emissiveTexture` jest zawsze renderowana zgodnie z materiałem i nie służy do włączania ani wyłączania świateł.

Reakcję materiału na pogodę opisuje opcjonalne `material.extras.weather` (4.10.2), a temperaturę powierzchni `material.extras.heat` (4.11.1).

### 4.5. Wymienne tekstury

Model zawiera domyślne materiały i tekstury glTF. Zestaw wymiennych tekstur jest mapą ich nazw na zasoby, np. `{"body":"skins/red/body.png"}`. Podmienia wskazane części modelu; pozostałe używają tekstur domyślnych. Slot może też podawać osobno kolor bazowy, teksturę ORM i mapę normalnych: `{"body":{"base_color":"skins/red/body_col.png","orm":"skins/red/body_orm.png","normal":"skins/red/body_nrm.png"}}`; każda z nich jest opcjonalna, a sama ścieżka oznacza kolor bazowy.

| Tekstura slotu | Użycie kanałów | Przestrzeń barw |
|---|---|---|
| `base_color` | RGB: kolor bazowy; A: przezroczystość | sRGB |
| `orm` | R: okluzja otoczenia; G: chropowatość; B: metaliczność | liniowa |
| `normal` | RGB: normalna w przestrzeni stycznej | liniowa | Opcjonalne `asset.extras.t3d.skins` mapuje numery starszego formatu na te nazwy, bez mieszania ich z numerami materiałów glTF.

| Klucz w `asset.extras.t3d` | Opisana wartość | Przykład | Wymaganie |
|---|---|---|---|
| `skins` | Nazwy slotów wymiennych tekstur w kolejności indeksów T3D/E3D; indeks 0 odpowiada `-1`. | `["body", "cab"]` | Opcjonalne |
| `model` | Model w danych gry, z którego powstał model, ścieżką w danych bez rozszerzenia (`.e3d` albo `.t3d`). | `"models/stacje/dworzec_olkusz"` | Opcjonalne |
| `textures` | Tekstury wymienne modelu tak, jak podaje je węzeł scenerii: lista slotów `a\|b` albo nazwa zestawu `nazwa,1` … `nazwa,4`; pierwsza rysuje model, każda jest malowaniem. | `["stacje/dworzec_a", "stacje/dworzec_b"]` | Opcjonalne w `t3d` z `model` |

Model z `t3d.model` narzędzie może zbudować ponownie z danych gry: ten sam model i te same tekstury dają ten sam glTF.

Malowania modelu, czyli jego własne zestawy kolorów, są wariantami materiałów [KHR_materials_variants](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_variants): nazwa wariantu jest nazwą malowania, a prymityw wskazuje swój materiał w każdym wariancie. Malowania nie używają slotów wymiennych tekstur. Sloty służą teksturom nakładanym na model z zewnątrz, np. malowaniom przewoźników na pojeździe.

| Klucz w `node.extras` | Opisana wartość | Przykład | Wymaganie |
|---|---|---|---|
| `replacable_texture` | Nazwa wymiennej tekstury części modelu reprezentowanej przez węzeł. | `"body"` | Opcjonalne; obecne dla części z wymienną teksturą |
| `variants` | Wariant albo lista wariantów modelu, w których węzeł jest rysowany, np. przebudowy budynku albo wyposażenie wariantu pojazdu; obiekt wybiera jeden wariant. | `["z_kominkiem"]` | Opcjonalne; brak oznacza każdy wariant |

| Klucz w `material.extras` | Opisana wartość | Przykład | Wymaganie |
|---|---|---|---|
| `replacable_texture` | Nazwa wymiennej tekstury materiału: każda powierzchnia z tym materiałem przyjmuje tekstury slotu, niezależnie od węzła, który ją rysuje. Służy siatkom łączącym części kilku slotów, np. wnętrzu ze ścianami, ławkami i podłogą w jednej siatce. | `"interior_wall"` | Opcjonalne |

### 4.6. Warstwy świateł

Model może mieć kilka niezależnych grup świateł, np. komory semafora lub lampy pojazdu. Każda grupa ma węzeł (podmodel) z siatką powierzchni świateł. Używa się dwóch atlasów: bazowego wyglądu i osobnej warstwy światła. Przypisanie powierzchni do grupy wynika z węzła. W wygenerowanych modelach scenerii (SCENERY_FORMAT 6) warstwą świateł jest maska świateł strony atlasu, zapalana według reguły węzła modelu (`light_mode`, `light_threshold`, `light_hours`) jego światłem (`light_color`); dla modelu paczki danych sposób odwołania do atlasu światła pozostaje do ustalenia.

| Klucz w `node.extras` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
|---|---|---|---|---|
| `light_id` | Identyfikator niezależnie sterowanej grupy świateł. | `"lamp"` | — | Wymagane w węźle z siatką świateł; opcjonalne w węźle światła (sekcja 4.7) |
| `light_color` | Kolor światła jako RGB. | `[1.0, 0.0, 0.0]` | `[1.0, 1.0, 1.0]` | Opcjonalne w węźle z `light_id` |
| `light_state` | Stan światła przedstawiany przez siatkę węzła: `"on"` albo `"off"`. | `"on"` | `"on"` | Opcjonalne w węźle z `light_id` |
| `light_mode` | Kiedy światło świeci: `"manual"` - według `light_control`, a bez kanału zawsze; `"daylight"` - gdy oświetlenie środowiska jest poniżej `light_threshold`; `"hours"` - jak `"daylight"`, ale tylko w godzinach `light_hours`; `"blink"` - miga według `light_blink`. | `"daylight"` | `"manual"` | Opcjonalne w węźle siatki świateł lub światła (sekcja 4.7) |
| `light_threshold` | Poziom oświetlenia środowiska, poniżej którego świeci światło trybu `"daylight"` albo `"hours"`. | `0.325` | `0.325` | Opcjonalne w węźle trybu `"daylight"` albo `"hours"` |
| `light_hours` | Godziny `[od, do]` czasu symulacji, w których świeci światło trybu `"hours"`; zakres może przechodzić przez północ. | `[5, 1]` | `[0, 24]` | Opcjonalne w węźle trybu `"hours"` |
| `light_blink` | Miganie światła trybu `"blink"`: okres w sekundach czasu symulacji (`period`) i część okresu, przez którą świeci (`ratio`, od 0 do 1). | `{"period": 1.0, "ratio": 0.5}` | `{"period": 1.0, "ratio": 0.5}` | Opcjonalne w węźle trybu `"blink"` |

### 4.7. Definicje świateł (DRAFT)

Światła zapisuje [KHR_lights_punctual](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_lights_punctual). Eksport Blendera mapuje `POINT` na `point`, `SPOT` na `spot`, `SUN` na `directional`. Eksporter odpowiada za przeliczenie jednostek autora.

Definicja zawiera `type`, `color`, `intensity`, opcjonalne `range` oraz kąty `spot.innerConeAngle` i `spot.outerConeAngle`. `point` i `spot` używają kandeli, `directional` luksów. Przekształcenie węzła ustala pozycję i orientację; światło `spot` świeci w lokalnym kierunku −Z. Pominięte `range` oznacza nieskończony zasięg zgodnie z rozszerzeniem.

Przykład kompletnego glTF z lampą:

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

To przykład mechanizmu światła; nagłówek profilu dodaje się według sekcji 4.1. Zwykła lampa działa po załadowaniu tych danych. Sterowanie scenariuszem opisuje opcjonalne `light_control` w węźle:

```json
{
  "light_control": {
    "source": "lighting.platform.0.level",
    "default": 1.0
  }
}
```

`source` wskazuje kanał liczbowy instancji w zakresie [0,1]. Wartość domyślna jest wymagana. Silnik mnoży bazowe `intensity` światła przez wartość kanału. Regułę zmierzchu lub harmonogram dostarcza świat. Wspólna definicja światła jest instancjonowana z oddzielnym stanem dla każdego sterowanego węzła.

Spadek światła, cienie i poświatę zapisuje opcjonalne `node.extras` węzła światła:

| Klucz w `node.extras` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
|---|---|---|---|---|
| `light_attenuation` | Wykładnik spadku natężenia z odległością: `0` bez spadku do `range`, `2` odwrotność kwadratu odległości. | `2.0` | ustawienie silnika | Opcjonalne w węźle światła `point` lub `spot` |
| `light_angle_attenuation` | Wykładnik spadku natężenia ku krawędzi stożka. | `1.0` | ustawienie silnika | Opcjonalne w węźle światła `spot` |
| `light_shadows` | Czy światło rzuca cienie. | `true` | `false` | Opcjonalne w węźle światła |
| `light_glare` | Czy świecące źródło ma poświatę (gwiazdkę) rysowaną na ekranie. | `false` | `true` | Opcjonalne w węźle światła |

Światło obiektu stałego (latarnia, oprawa, podświetlenie) zapisuje `light_attenuation` równe `2.0`. Światło bez tego klucza ma spadek ustawiony w silniku.

Światło powierzchniowe (prostokąt świecący, np. pas lamp pod dachem wiaty) zapisuje się jako światło `point` z kształtem w `node.extras`. Czytnik bez obsługi kształtu widzi zwykłe światło punktowe tej samej światłości:

| Klucz w `node.extras` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
|---|---|---|---|---|
| `light_shape` | Kształt światła: `"area"` - prostokąt świecący wzdłuż lokalnego −Z węzła. | `"area"` | punkt | Opcjonalne w węźle światła `point` |
| `area_size` | Wymiary prostokąta [m]: wzdłuż lokalnego X i Y węzła. | `[10.2, 1.4]` | `[1.0, 1.0]` | Opcjonalne w węźle z `light_shape` |

`intensity` światła powierzchniowego jest w kandelach jak światła `point`; jego energia nie zależy od wymiarów prostokąta.

#### 4.7.1. Grupa świateł

Węzeł światła może należeć do grupy świateł z sekcji 4.6 przez ten sam `light_id`, np. reflektory latarni i siatka jej kloszy. Światło grupy bez własnego `light_control` i `light_mode` świeci razem z grupą: w jej trybie (`light_mode` światła lub warstwy świateł o tym `light_id`, z jego parametrami), a w trybie `"manual"` według `light_control` grupy. Światło bez grupy świeci we własnym trybie.

Tryb deklaruje się jawnie przez `light_mode`. Światło albo grupa bez `light_mode` i bez `light_control` świeci zawsze; parametry innego trybu niż własny niczego nie zmieniają.

Postawienie modelu może zmienić tryb grupy kanałem tekstowym `light_mode.<light_id>` (np. scenerią albo w prefabie): jego wartość, nazwa trybu, zastępuje `light_mode` grupy, a parametry trybu zostają modelu. Tak lampa modelu domyślnie świecąca po zmroku może w jednym miejscu świecić zawsze albo być zgaszona (`"manual"` z kanałem `light_control` grupy).

Rodzaju obiektu (latarnia, gablota, semafor) silnik nie rozpoznaje: reguły dotyczą każdej grupy świateł. Tagi z sekcji 4.2 są metadanymi.

#### 4.7.2. Oszczędne rysowanie świateł

Silnik może rysować światła oszczędnie. Wtedy światła jednej grupy w instancji zastępuje jedno światło, wyznaczone deterministycznie z ich definicji i położeń w modelu:

- pozycja i kierunek to średnie ważone `intensity`;
- `intensity` to suma, kolor to średnia ważona `intensity`;
- stożek obejmuje stożki wszystkich świateł grupy; grupa ze światłem `point` albo stożek szerszy niż półsfera daje światło `point`;
- `range` to największy zasięg powiększony o odległość światła od pozycji zastępczej.

Światła bez `light_id` są rysowane każde osobno. Autor nie dopisuje danych dla trybu oszczędnego.

Profile fotometryczne zapisuje opcjonalne [EXT_lights_ies](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Vendor/EXT_lights_ies); zasoby oświetlenia środowiskowego opisuje [EXT_lights_image_based](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Vendor/EXT_lights_image_based). Ich użycie wymaga zadeklarowanego wsparcia w procesie przetwarzania.

### 4.8. Dym i inne emitery (DRAFT)

Pozycję emitera reprezentuje węzeł. Lokalny +Y określa kierunek początkowy. `node.extras.smoke_source` opisuje konkretny efekt cząstkowy:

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

Wymagane: `rate` w cząstkach/s, dodatnie całkowite `max_particles`, dodatni zakres `lifetime` w sekundach, nieujemne zakresy `speed` w m/s i `size` (średnica) w metrach, referencja `material`. Pozostałe pola mają wartości domyślne 0, z wyjątkiem `default` = 1. `source` jest opcjonalnym kanałem [0,1], który mnoży `rate`.

`cone_angle` to półkąt [0,π], rozkład kierunków jest jednostajny po kącie bryłowym. Parametry w zakresach są losowane jednostajnie i niezależnie przy narodzinach. `growth` jest przyrostem średnicy w m/s; średnica jest ograniczana od dołu zerem. `acceleration` jest wektorem m/s² układu modelu, `drag` ≥ 0 współczynnikiem oporu 1/s; równanie prędkości to `dv/dt = acceleration - drag*v`. `inherit_velocity` ∈ [0,1] mnoży prędkość emitera w układzie świata przy narodzinach.

Cząstki żyją w układzie świata i są płaszczyznami skierowanymi do kamery. Przy narodzinach kierunek prędkości jest przeliczany przekształceniem emitera, a przyspieszenie obrotem modelu do układu świata; te wartości są następnie używane przez integrator. Materiał glTF określa teksturę, barwę, emisję i kanał alfa. Kanał alfa jest dodatkowo mnożony przez `1-age/lifetime`. Po osiągnięciu limitu nowe cząstki są pomijane, a po wyłączeniu kanału emisji istniejące kończą życie. Ukrycie węzła przez `KHR_node_visibility` zatrzymuje narodziny i ukrywa cały efekt; wiek cząstek nadal narasta.

### 4.9. Animacja (DRAFT)

Klip przechowuje animację przygotowaną przez autora. Wynik więzów i odwrotnej kinematyki (IK) obliczonych w narzędziu jest wypiekany do kanałów. Animowanie parametrów materiałów i świateł używa [KHR_animation_pointer](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_animation_pointer).

Klip wybierany przez świat zawiera `animation.extras.semantic_id`. Opcjonalne `animation.extras.playback` definiuje jego sterowanie:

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

W trybie `position` wejście x jest ograniczane do `[a,b] = input`, a czas próbki wynosi `t0 + (t1-t0)*(x-a)/(b-a)`. Wymagane są wszystkie pokazane pola; `a < b`, a `time` mieści się w klipie. Ten tryb umożliwia odwracanie i zatrzymywanie ruchu przy dowolnym otwarciu.

Tryb `loop` używa `source` jako wartości logicznej uruchomienia, `default` jako wartości logicznej, `time` jako zakresu klipu oraz opcjonalnego `speed` > 0 (domyślnie 1). Zmiana `false` → `true` rozpoczyna odtwarzanie od t0, `true` odtwarza cyklicznie, a `false` zatrzymuje na t0. Czas pochodzi z zegara symulacji. Stałą pętlę autor zapisuje przez pominięcie `source` i ustawienie `default: true`.

Widoczność i jej animacja używają [KHR_node_visibility](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_visibility). Domyślne `visible` zapisuje rozszerzenie węzła. Kanał logiczny może sterować nim przez `node.extras.visibility_control`:

```json
{
  "visibility_control": {
    "source": "season",
    "equals": "winter"
  }
}
```

Przy `equals` wynik jest ścisłym porównaniem wartości kanału z literałem. Przy samym `source` wymagany jest kanał logiczny. Przed pierwszą aktualizacją kanału obowiązuje `visible` z rozszerzenia. Taki zapis obsługuje warianty sezonowe i wygląd zależny od sygnału.

Zegar może używać klipów `position` próbkowanych kanałami `clock.second`, `clock.minute`, `clock.hour12`, `clock.hour24`. Świat dostarcza liczby z częścią ułamkową; autor ustala zakres i interpolację klipu. Zaprogramowane mruganie może używać klipu `loop`, podczas gdy aspekt sygnalizatora jest wejściem ze scenariusza.

#### 4.9.1. Kontrakt aktualizacji

Kanał `source` jest nazwą wartości dostarczanej przez świat lub symulację do konkretnej instancji. Konfiguracja instancji rozwiązuje wymagane kanały przed aktywacją. Kanały przekazują wartości logiczne, liczby albo tekst zgodnie z odbiorcą; kanały celów IK w profilu dynamicznym i `weather.wind` przekazują wektor trójelementowy (`vec3`). Kanały `clock.*` i `weather.*` dostarcza świat. Liczby są skończone.

Kolejność: odczyt spójnej migawki kanałów → próbkowanie klipów → sterowniki proceduralne → aktualizacja przekształceń w układzie świata → światła, widoczność, emisja i cząstki. Każda zapisywana właściwość ma jednego aktywnego autora w danej instancji. Konflikt dwóch klipów lub klipu i sterownika jest błędem konfiguracji. Współdzielone materiały mają stan instancji albo kopię przy zapisie. Dwie instancje zachowują niezależne stany odtwarzania.

### 4.10. Pogoda (DRAFT)

Opad, jego kierunek i wiatr symuluje świat. Model opisuje reakcję swoich powierzchni: moknięcie, spływ wody, zaleganie śniegu oraz odprowadzanie wody okapem i rynną. Renderer rysuje efekt na podstawie tych danych; model nie zawiera kodu shaderów (sekcja 3). Renderer bez obsługi tej sekcji pokazuje materiały bez zmian.

#### 4.10.1. Kanały pogodowe

Kanały `weather.*` są zarezerwowane. Świat dostarcza je każdej instancji bez dodatkowej konfiguracji i może nadać instancji wartości lokalne, np. zero pod zadaszeniem. Model może ich używać w każdym polu `source`, np. `smoke_source.source: "weather.rain"`.

| Kanał | Typ | Opisana wartość |
| --- | --- | --- |
| `weather.rain` | liczba [0,1] | Natężenie deszczu: `min(opad_mm_h / 20, 1)`. |
| `weather.snow` | liczba [0,1] | Natężenie opadu śniegu w ekwiwalencie wodnym: `min(opad_mm_h / 5, 1)`. |
| `weather.wetness` | liczba [0,1] | Zmoczenie odsłoniętej powierzchni: 0 sucha, 1 pełny film wody. |
| `weather.snow_cover` | liczba [0,1] | Pokrycie śniegiem odsłoniętej powierzchni poziomej. |
| `weather.wind` | `vec3` | Prędkość wiatru w m/s w układzie świata. |
| `weather.temperature` | liczba | Temperatura powietrza w °C. |

Narastanie i zanikanie `weather.wetness` oraz `weather.snow_cover` (moknięcie, schnięcie, topnienie) oblicza świat. Model nie przechowuje stanu pogody.

#### 4.10.2. Reakcja materiału

Opcjonalne `material.extras.weather` opisuje, jak materiał reaguje na kanały pogodowe:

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

| Klucz w `weather` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
| --- | --- | --- | --- | --- |
| `wet.porosity` | Porowatość od 0 do 1; określa ściemnienie koloru bazowego po zmoczeniu. | `0.6` | `0.0` | Opcjonalne |
| `wet.roughness` | Szorstkość powierzchni pokrytej filmem wody, od 0 do 1. | `0.1` | `0.1` | Opcjonalne |
| `wet.mask` | Tekstura maski: R ekspozycja na opad, G podatność na stojącą wodę. | `{"index": 4}` | R = 1, G = 0 | Opcjonalne |
| `runoff.flow` | Kierunek spływu: `"slope"` albo tekstura kierunku. | `"slope"` | — | Wymagane w `runoff` |
| `runoff.speed` | Prędkość strużek w m/s. | `1.1` | `1.0` | Opcjonalne |
| `runoff.density` | Przybliżona liczba strużek na metr w poprzek spływu. | `6.0` | `4.0` | Opcjonalne |
| `runoff.min_slope` | Najmniejsze nachylenie powierzchni w radianach, przy którym powstają strużki. | `0.05` | `0.02` | Opcjonalne |
| `snow.max_slope` | Największe nachylenie powierzchni w radianach, na którym zalega śnieg. | `0.8` | `0.8` | Opcjonalne |
| `snow.mask` | Tekstura maski: R możliwość zalegania śniegu. | `{"index": 5}` | R = 1 | Opcjonalne |

Pola tekstur mają postać `textureInfo` (`index`, opcjonalne `texCoord`) i są próbkowane w przestrzeni liniowej. Obecność `wet`, `runoff` albo `snow` włącza dany efekt.

Zmoczenie `w = weather.wetness × mask.R`. Kolor bazowy RGB jest mnożony przez `1 − 0.6 × w × porosity`, a szorstkość jest interpolowana liniowo od wartości materiału do `wet.roughness` z wagą `w`. Metaliczność nie zmienia się. Fragment z `mask.G` > 0 może pokryć stojąca woda: gładka powierzchnia z normalną geometrii. Przy `weather.wetness` = 1 pokrywa ona cały fragment z `mask.G` = 1. Krzywą wypełniania dobiera renderer.

Strużki płyną wzdłuż kierunku spływu. Ich natężenie wynosi `weather.rain × mask.R`. Przy `flow: "slope"` kierunkiem jest rzut światowego wektora grawitacji na powierzchnię, więc spływ odpowiada położeniu instancji. Tekstura kierunku koduje w RG jednostkowy kierunek w przestrzeni UV jako `0.5 + 0.5 × kierunek`. Na powierzchni o nachyleniu mniejszym niż `min_slope` strużki nie powstają, a zmoczenie działa nadal. Renderer może zwiększać prędkość wraz z nachyleniem.

Śnieg pokrywa fragmenty o nachyleniu nie większym niż `max_slope`, z udziałem `weather.snow_cover × snow.mask.R`. Ciepłe fragmenty (4.11.1) są wyłączone z pokrycia. Wygląd śniegu, kropli i strużek dobiera renderer.

Efekty pogodowe są nakładane w kolejności: zmoczenie → strużki → śnieg. Działają na wynikowych wartościach materiału po animacjach `KHR_animation_pointer` i nie są zapisem właściwości w rozumieniu 4.9.1. Ich stan zależy od kanałów instancji, więc współdzielony materiał podlega regule stanu instancji z 4.9.1.

#### 4.10.3. Odprowadzanie wody

Okap, z którego kapie woda, opisuje `node.extras.drip_line`. Wylot rynny lub rury spustowej opisuje `node.extras.water_outlet`. Powierzchnię zbierającą wodę podaje `catchment_m2` (rzut poziomy w m²). Przepływ wynosi `Q = 20 × x × catchment_m2 / 3 600 000` m³/s, gdzie `x` to wartość kanału `source`.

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

| Klucz w `drip_line` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
| --- | --- | --- | --- | --- |
| `edges` | Odcinki okapu w układzie węzła: końce `a`, `b` i poziomy jednostkowy kierunek spływu `outward`. | jak wyżej | — | Wymagane |
| `catchment_m2` | Powierzchnia dachu odprowadzana przez całą linię. | `42.0` | — | Wymagane |
| `material` | Referencja materiału kropli. | `"effects.drop"` | materiał renderera | Opcjonalne |
| `source` | Kanał [0,1] natężenia. | `"weather.rain"` | `"weather.rain"` | Opcjonalne |

| Klucz w `water_outlet` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
| --- | --- | --- | --- | --- |
| `catchment_m2` | Powierzchnia dachu odprowadzana do wylotu. | `42.0` | — | Wymagane |
| `diameter` | Średnica wylotu w metrach. | `0.08` | `0.08` | Opcjonalne |
| `speed` | Prędkość początkowa wody w m/s. | `0.5` | `0.5` | Opcjonalne |
| `material` | Referencja materiału strumienia. | `"effects.water"` | materiał renderera | Opcjonalne |
| `source` | Kanał [0,1] natężenia. | `"weather.rain"` | `"weather.rain"` | Opcjonalne |

Przepływ linii okapu rozkłada się równomiernie na długość jej odcinków. Krople odrywają się na krawędzi w kierunku `outward`. Okap z rynną nie należy do `drip_line`; wodę z niego odprowadza `water_outlet`. Wylot wypuszcza strumień wzdłuż lokalnego +Y węzła, jak emiter z 4.8. Ruch kropli i strumienia uwzględnia grawitację i `weather.wind`, a ich kontakt z terenem obsługuje świat. Ukrycie węzła przez `KHR_node_visibility` wyłącza odprowadzanie.

#### 4.10.4. Zakres modelu

Model nie opisuje spadającego opadu, rozbryzgów ani śladów na terenie wokół siebie; robi to świat. Model nie zawiera kodu shaderów, także dla wybranego silnika, ani stałego natężenia opadu. Nowy rodzaj reakcji na pogodę wchodzi do profilu jako nowy klucz z parametrami.

### 4.11. Ciepło (DRAFT)

Model może opisać temperaturę własnych powierzchni oraz ciepło oddawane do otoczenia. Temperatury są w stopniach Celsjusza, a temperaturę powietrza `T_air` podaje kanał `weather.temperature`. Model nie symuluje wymiany ciepła: opisuje źródła, a stan otoczenia oblicza świat.

#### 4.11.1. Temperatura powierzchni

Opcjonalne `material.extras.heat` opisuje ciepłe miejsca materiału, np. komin, ścianę kotłowni albo pokrywę silnika:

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

| Klucz w `heat` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
| --- | --- | --- | --- | --- |
| `temperature` | Temperatura powierzchni przy pełnym ogrzaniu, °C. | `45.0` | — | Wymagane |
| `mask` | Tekstura maski: R udział ciepła w danym miejscu. | `{"index": 6}` | R = 1 | Opcjonalne |
| `source` | Kanał [0,1] poziomu ogrzania. | `"building.heating.level"` | — | Opcjonalne |
| `default` | Poziom ogrzania przed pierwszą aktualizacją kanału albo bez `source`. | `1.0` | `1.0` | Opcjonalne |

Temperatura fragmentu wynosi `T = T_air + mask.R × x × (temperature − T_air)`, gdzie `x` to wartość kanału `source`. Maska jest próbkowana w przestrzeni liniowej. Śnieg z 4.10.2 nie zalega na fragmentach cieplejszych niż 0 °C; szerokość przejścia dobiera renderer. Renderer może też zmniejszać zmoczenie ciepłych fragmentów.

#### 4.11.2. Źródła ciepła w otoczeniu

`node.extras.heat_source` opisuje obszar, w którym model zmienia temperaturę otoczenia: gruntu, powietrza i sąsiednich obiektów. Kształt leży w układzie węzła i porusza się razem z nim.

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

| Klucz w `heat_source` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
| --- | --- | --- | --- | --- |
| `shape` | Kształt obszaru: `"sphere"` albo `"box"`. | `"box"` | — | Wymagane |
| `radius` | Promień kuli w metrach. | `2.0` | — | Wymagane dla `sphere` |
| `size` | Pełne wymiary prostopadłościanu wzdłuż osi węzła, w metrach. | `[4.0, 3.0, 5.0]` | — | Wymagane dla `box` |
| `falloff` | Szerokość miękkiej krawędzi w metrach. | `2.5` | `1.0` | Opcjonalne |
| `temperature` | Temperatura wnętrza obszaru przy pełnym ogrzaniu, °C. | `25.0` | — | Wymagane |
| `source` | Kanał [0,1] poziomu ogrzania. | `"building.heating.level"` | — | Opcjonalne |
| `default` | Poziom ogrzania przed pierwszą aktualizacją kanału albo bez `source`. | `1.0` | `1.0` | Opcjonalne |

Waga wpływu wynosi 1 wewnątrz kształtu i maleje płynnie (`smoothstep`) do 0 w odległości `falloff` od jego powierzchni. Lokalna temperatura otoczenia to `T = T_air + Σ waga × x × (temperature − T_air)`, ograniczona do przedziału wyznaczonego przez `T_air` i temperatury źródeł. Temperatura poniżej `T_air` opisuje źródło chłodu. Świat może przybliżać źródła na własnej siatce próbkowania, której rozdzielczość dobiera; wynik wpływa na śnieg i schnięcie w otoczeniu tak jak temperatura powietrza. Ukrycie węzła przez `KHR_node_visibility` wyłącza źródło. Modele dynamiczne używają tych samych pól, a poziom ogrzania podaje symulacja, np. kanałem `engine.heat`.

### 4.12. Kolizje (DRAFT)

Model może zawierać kształty kolizji. Są opcjonalne: model bez nich jest rysowany i symulowany jak dotąd. Kształty używają [OMI_physics_shape](https://github.com/omigroup/gltf-extensions/tree/main/extensions/2.0/OMI_physics_shape) (na poziomie dokumentu: `box`, `sphere`, `capsule`, `cylinder`, `convex`, `trimesh`), umieszczanych przez węzły z [OMI_physics_body](https://github.com/omigroup/gltf-extensions/tree/main/extensions/2.0/OMI_physics_body), których `motion.type` to `static` albo `kinematic`. Węzły kolizji nie mają siatki i nie są rysowane.

`extras.semantic_id` węzła ciała określa jego rolę:

| `semantic_id` | Rola |
|---|---|
| `<obiekt>.collision.body` | Zewnętrzna bryła obiektu, np. jedno pudełko |
| `<obiekt>.collision.interior` | To, z czym zderza się osoba wewnątrz: podłoga, ściany wewnętrzne, przegrody |

`<obiekt>` to rodzaj modelu, np. `vehicle` (zob. katalog [modeli dynamicznych](DRAFT_VEHICLE_FORMAT.md)). Ciało kolizji pod węzłem poruszanym klipem albo napędem proceduralnym (`…opening` drzwi, klapa) porusza się razem z pozą tego węzła.

### 4.13. Dźwięki (DRAFT)

Dźwięki zapisuje [KHR_audio_emitter](https://github.com/KhronosGroup/glTF/pull/2137) (projekt rozszerzenia Khronos, opis: [OMI](https://omigroup.github.io/gltf-extensions/KHR_audio_emitter)). Dane dźwięku (`audio`) są plikami pakietu - OGG Vorbis albo WAV - o adresach URI względnych wobec pliku glTF. Źródło (`sources`) podaje `gain` i `loop`; jego `autoPlay` jest zawsze `false`, bo każdy emiter modelu gra według swojego kanału (`sound_control`). Model używa emiterów `positional`, przypiętych do węzłów przez `node.extensions.KHR_audio_emitter.emitter`; dźwięk bez położenia (tło okolicy) należy do świata.

Emiter `positional` podaje `refDistance`, `maxDistance`, `rolloffFactor` i `distanceModel` (`linear`, `inverse`, `exponential`) w metrach oraz stożek `coneInnerAngle`, `coneOuterAngle` (kąty pełne w radianach) i `coneOuterGain`. Stożek jest skierowany w lokalnym −Z węzła, jak światło `spot`. Emiter bez stożka (oba kąty 2π) gra jednakowo we wszystkich kierunkach.

Przykład dzwonu na peronie:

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

Wymagane `node.extras.sound_control` mówi, kiedy emiter węzła gra, tak jak `light_control` steruje światłem. Emiter `"always"` wyzwala się sam: gra od pojawienia się modelu (źródło z pętlą stale, bez pętli raz), bez kanału. Pozostałe tryby grają według kanału:

| Klucz w `sound_control` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
| --- | --- | --- | --- | --- |
| `source` | Kanał [0,1] głośności emitera. | `"bell.0.ringing"` | — | Wymagane, poza `play` `"always"` i `"never"` |
| `default` | Wartość przed pierwszą aktualizacją kanału. | `0.0` | — | Wymagane przy `source` |
| `play` | Kiedy emiter gra: `"always"` zawsze, `"never"` nigdy, `"nonzero"` dopóki wartość jest większa od 0, `"zero"` dopóki wartość jest równa 0, `"rising"` raz, gdy wartość rośnie od 0, `"falling"` raz, gdy wartość spada do 0. | `"rising"` | `"nonzero"` | Opcjonalne |

Przy `"nonzero"` silnik mnoży `gain` emitera przez wartość kanału; źródło z `loop: true` gra, dopóki wartość jest większa od 0, a źródło bez pętli rusza od początku, gdy wartość rośnie od 0, i gra do końca. `"zero"` działa tak samo, gdy wartość jest równa 0, z pełnym `gain`. `"always"` gra z pełnym `gain` niezależnie od wartości, `"never"` nie gra (emiter wyłączony bez usuwania). Przy `"rising"` i `"falling"` źródło rusza od początku przy danej zmianie i gra do końca, z głośnością wartości po niej (`"falling"`: wartości przed nią). Otwieranie i zamykanie części to dwa emitery na tym samym kanale `part.<id>.position`. Emiter bez `sound_control` jest błędem profilu. Ukrycie węzła przez `KHR_node_visibility` wycisza emiter. Model może używać kanałów świata, np. `weather.rain`.

Grupa świateł modelu (4.6, 4.7) ma kanał `light.<light_id>`: 1, gdy grupa świeci, 0, gdy nie świeci - według jej trybu (`light_mode`, 4.6) - w trybie `"manual"` według `light_control`, a bez kanału stale 1. Jego jedynym autorem jest silnik, który zapala grupę; świat go nie ustawia. Czytają go `sound_control` i `smoke_source`, np. brzęczyk tablicy z `"source": "light.backlight"` i `"play": "rising"` odzywa się, gdy o zmroku zapalają się jej diody.

### 4.14. Części interaktywne (DRAFT)

Część obsługiwana przez człowieka - brama, szlaban, drzwi budynku, klapa, przełącznik - to węzeł z `node.extras.interaction`. Jej identyfikator w instancji podaje profil; w modelu statycznym jest nim `semantic_id` bez pierwszego segmentu, np. `gate.0` z `building.gate.0`. Położenie części opisuje kanał `part.<id>.position` w [0,1], a jej ruch - klip z `playback` w trybie `position` próbkowany tym kanałem (4.9). Przykład extras bramy, przycisku obok niej i klipu ruchu bramy:

```json
{
  "semantic_id": "building.gate.0",
  "interaction": {"caption": "Brama", "states": 2, "time": 6.0}
}
```

```json
{
  "semantic_id": "building.gate_button.0",
  "interaction": {"caption": "Otwórz bramę", "operation": "toggle", "target": "gate.0"}
}
```

```json
{
  "semantic_id": "building.gate.opening",
  "playback": {"mode": "position", "source": "part.gate.0.position", "input": [0.0, 1.0], "time": [0.0, 6.0], "default": 0.0}
}
```

| Pole `interaction` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
| --- | --- | --- | --- | --- |
| `caption` | Pokazywany, gdy wskaźnik jest nad częścią. | `"Brama"` | — | Wymagane |
| `states` | Położenia, przez które przechodzi kanał części, rozłożone równo od 0 do 1. | `3` | `2` | Opcjonalne |
| `operation` | Co robi obsłużenie części: nazwa operacji, którą wykonuje właściciel instancji. | `"open"` | `"toggle"` | Opcjonalne |
| `target` | Identyfikator części, na którą działa operacja. | `"gate.0"` | część sama | Opcjonalne |
| `time` | Czas przejścia kanału z 0 do 1 w sekundach. | `6.0` | `1.0` | Opcjonalne |

Część obsługuje się jednym sposobem: kliknięcie w nią albo polecenie konsoli wysyła właścicielowi instancji operację z jej identyfikatorem. Właścicielem modelu statycznego jest świat, pojazdu - pojazd (profil pojazdów, §5). Operacje ogólne: `toggle` przesuwa kanał celu do następnego stanu (po ostatnim do 0), `open` do 1, `close` do 0; kanał zmienia się w czasie `time`. Właściciel może dodać własne operacje; część o nieznanej mu operacji nie jest obsługiwana. Część zablokowana przez właściciela nie jest obsługiwana.

Kanał `part.<id>.position` ma jednego autora: właściciela instancji. Klip, dźwięk (`sound_control`) i światło (`light_control`) mogą go czytać, np. dźwięk silnika bramy z kanału jej ruchu podanego przez świat.

### 4.15. Części powtarzalne (DRAFT)

Model o zmiennej długości (ścianka peronowa, płot, ekran akustyczny) składa się z modułu powtarzanego wzdłuż osi oraz opcjonalnych części początkowej i końcowej. Model zawiera jedną kopię każdej części, ułożoną tak, jak wygląda przy jednym module: początek, moduł, koniec. Silnik rysuje moduł tyle razy, ile podaje instancja, każdą kolejną kopię o jeden krok dalej, a koniec za ostatnią kopią. Kopii nie zapisuje się w modelu.

| Klucz w `node.extras` | Opisana wartość | Przykład | Domyślna wartość | Wymaganie |
|---|---|---|---|---|
| `repeat` | Rola węzła: `"start"`, `"middle"` (moduł powtarzany) albo `"end"`. | `"middle"` | — | Opcjonalne; jeden węzeł każdej roli |
| `repeat_pitch` | Krok modułu [m]: odległość między kolejnymi kopiami. | `1.0` | — | Wymagane w węźle `"middle"` |
| `repeat_axis` | Oś modelu, wzdłuż której kopie stoją: `"+X"`, `"-X"`, `"+Y"`, `"-Y"`, `"+Z"`, `"-Z"`. | `"+X"` | `"+X"` | Opcjonalne w węźle `"middle"` |
| `repeat_count` | Liczba modułów rysowana, gdy instancja nie podaje własnej. | `10` | `1` | Opcjonalne w węźle `"middle"` |
| `repeat_fit` | Automatyczna długość: liczba modułów wynika z długości tekstu wyświetlacza na środku (4.17), a nie z `repeat_count`. | `true` | `false` | Opcjonalne w węźle `"middle"` |

Krok podaje się jawnie, bo element bywa krótszy od modułu (element 99,5 cm w module 1,0 m). Liczbę modułów każdej instancji podaje świat, który ją stawia (`repeat_count` postawionego modelu); długość edytor przelicza na liczbę modułów. Wymiary i obrys instancji obejmują wszystkie kopie. Węzeł bez `repeat` rysuje się raz, tam gdzie stoi.

### 4.16. Ruch części kanałem (DRAFT)

Część obracaną albo przesuwaną bezpośrednio wartością kanału - wskazówkę zegara, szlaban, koło, zawias - opisuje `node.extras.rotation_control` lub `translation_control`, bez klipu. Przykład wskazówki minutowej:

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

`source` i jednostkowa lokalna `axis` są wymagane. `scale` domyślnie 1, `offset` i `default` domyślnie 0. Kąt `θ = source*scale + offset`. Wynikowa rotacja lokalna to `q_rest * angleAxis(θ, axis)`, z kątem w radianach i regułą prawej dłoni. Opcjonalne `limits: [min,max]` ogranicza θ po przeliczeniu. Kąt może narastać ciągle; renderer redukuje go modulo 2π przy budowie kwaternionu.

`translation_control` ma te same pola. Wynik to `t_rest + axis*(source*scale+offset)` w metrach. Dla złożenia niezależnych ruchów wokół kilku osi autor tworzy kolejne węzły pivotów z osobnymi kanałami.

Kontrola z `time` [s] przesuwa część do nowej wartości kanału w tym czasie na każdą jednostkę drogi; jej opcjonalne `easing` to krzywa funkcji `ease()` Godota, po której idzie ruch: 1 (domyślnie) równym tempem, powyżej 1 łagodny start, od 0 do 1 łagodne hamowanie, ujemne łagodnie z obu stron.

Skala węzłów sterowanych i ich przodków MUST być jednostkowa po eksportowym wypieczeniu. Pivoty, offsety i geometria definiują fizyczne położenie mechanizmu w modelu. Węzeł ma jednego autora ruchu: sterownik albo klip (4.9.1).

### 4.17. Wyświetlacze (DRAFT)

Materiał wyświetlacza - tablicy kierunkowej, ekranu LCD, matrycy LED - pokazuje tekst rysowany przez silnik. Opisuje go `material.extras.display`:

```json
{
  "display": {
    "type": "vehicle.side_display",
    "style": "led_matrix",
    "size": [256, 64]
  }
}
```

| Klucz | Opisana wartość | Wymaganie |
|---|---|---|
| `type` | Co wyświetlacz pokazuje: typ zarejestrowany przez silnik lub wtyczkę, z nazwanymi polami wejściowymi i ich źródłem w świecie. Nazwa albo tablica nazw, od najbardziej szczegółowej (np. `["sdip.wkr", "station.platform_display"]`). | Wymagane |
| `style` | Jak tekst jest rysowany: styl zarejestrowany przez aplikację lub wtyczkę (np. `led_matrix`, `lcd_text`). Nazwa albo tablica nazw, od najbardziej szczegółowej (np. `["dysten.wkr", "platform_board"]`). | Wymagane |
| `size` | Rozdzielczość rysowanej tekstury [px]. | Opcjonalne, domyślnie `[256, 64]` |

Pola typu wypełnia właściciel instancji z kontekstu, w którym ją postawił (pojazd, jego skład i kurs). Kanał tekstowy `display.<pole>` instancji nadpisuje pole, np. ze scenariusza albo w edytorze. Silnik rysuje teksturę jeden raz dla tych samych wartości pól, stylu i rozmiaru i podstawia ją jako `baseColor` kopii materiału, a materiałowi świecącemu (z emisją w glTF) także jako emisję; wagony jednego pociągu dzielą jedną teksturę. Jak lista klas w CSS: silnik bierze pierwszy zarejestrowany typ i pierwszy zarejestrowany styl z listy, który rysuje ten typ. Gdy żaden typ albo żaden styl nie jest znany, tekstura materiału z glTF zostaje jako obraz zastępczy.

Wyświetlacz na materiale powtarzanego środka (4.15) biegnie przez wszystkie kopie. Tekstura ma szerokość `size` razy liczba kopii, a każda kopia pokazuje swój wycinek. Każda ściana czyta wycinki w kolejności, w jakiej biegnie jej współrzędna `u`, więc przód i tył tablicy mają jeden materiał i jeden zestaw pól. Przy `repeat_fit` kopii jest tyle, ile potrzebuje tekst (styl zgłasza potrzebną szerokość); bez niego tekst mieści się w kopiach, których jest `repeat_count`.

Typ `station.name_board` pokazuje nazwę stacji z kontekstu (pole `station`); postawiona w świecie tablica dostaje ją kanałem `display.station`. Silnik rejestruje dla niego styl `name_board`.

Typ `station.platform_display` pokazuje najbliższe odjazdy ze stacji. Świat podaje postawionemu modelowi stację, peron i tor kanałami `display.station`, `display.platform` i `display.track` (kanały postawionego modelu). Pola: `station`, `platform`, `track`, `time` (godzina odjazdu), `number`, `to`, `via`, `delay` (opóźnienie, puste bez opóźnienia) oraz `next` (kolejne odjazdy, każdy w osobnym wierszu).

## 5. Eksport i walidacja

1. Autor przygotowuje geometrię, materiały, światła, pivoty i klipy w narzędziu.
2. Eksport glTF obejmuje światła, animacje i własne właściwości użyte przez profil. Wypiekanie obejmuje wynik więzów i odwrotnej kinematyki (IK).
3. Etap pakowania normalizuje metadane do miejsc określonych w tej specyfikacji, nadaje stabilne identyfikatory i aktualizuje referencje. Ustawienia eksporterów i umiejscowienie własnych właściwości sprawdza się dla używanej wersji narzędzia.
4. Walidator glTF sprawdza standardową strukturę; walidator profilu sprawdza kontrakt modelu.
5. Test importu sprawdza scenę, skalę, emisję, kanał alfa, światła i reprezentatywne próbki klipów. Obsługę każdego użytego rozszerzenia weryfikuje się na eksportowanym pliku.

Walidacja profilu sprawdza:

- nagłówek, wersję, jednostkowy korzeń i rozwiązywalność zasobów;
- zadeklarowane osie: wzajemnie prostopadłe, lewo = góra × przód, jak w układzie profilu;
- unikalność ID oraz typ i cel każdej referencji;
- zakresy wartości w opcjonalnym `geo`;
- typy kanałów, zakresy liczb i pojedynczego autora właściwości;
- przypisanie `light_control` do węzła ze światłem;
- wartość `light_state`, wartość `light_mode` (`"manual"`, `"daylight"`, `"hours"`, `"blink"`), liczbową wartość `light_threshold`, `light_hours` jako dwie liczby od 0 do 24 oraz `light_blink` z dodatnim `period` i `ratio` od 0 do 1;
- `light_shadows` i `light_glare` jako wartości logiczne;
- `rotation_control` i `translation_control` z kanałem `source` i jednostkową `axis`, `limits` jako `[min,max]` z `min <= max`, `time` nieujemnym;
- `display` z `type` i `style` jako niepusta nazwa albo niepusta tablica niepustych nazw oraz `size` jako dwie dodatnie liczby całkowite;
- `repeat` jako `"start"`, `"middle"` albo `"end"`, najwyżej jeden węzeł każdej roli; w węźle `"middle"` dodatnie `repeat_pitch`, `repeat_axis` z listy osi, `repeat_count` jako liczba całkowita co najmniej 1 i `repeat_fit` jako wartość logiczna;
- `light_shape` równe `"area"` tylko w węźle światła `point`, `area_size` jako dwie dodatnie liczby;
- istnienie materiału emitera i dodatnie limity jego życia;
- zakresy pól `material.extras.weather`: `porosity` i `roughness` w [0,1], `min_slope` i `max_slope` w [0,π/2], istnienie wskazanych tekstur;
- niepuste `edges` w `drip_line`, poziome jednostkowe `outward`, dodatnie `catchment_m2` w `drip_line` i `water_outlet`;
- skończone `temperature` w `heat` i `heat_source`, `shape` zgodny z `radius` albo `size` o dodatnich wartościach, nieujemne `falloff`;
- `sound_control` na każdym węźle z emiterem `positional`, z kanałem poza `play` `always` i `never`, `play` jedno z `always`, `never`, `nonzero`, `zero`, `rising`, `falling`, `autoPlay` źródeł `false`, pliki dźwięku OGG Vorbis albo WAV, `refDistance` > 0, `maxDistance` ≥ `refDistance`, kąty stożka w [0,2π], `coneInnerAngle` ≤ `coneOuterAngle`;
- całkowite `states` ≥ 2, dodatnie `time`, `target` wskazujący część z `interaction`, niepuste `caption`;
- deklaracje rozszerzeń, ich ograniczenia i możliwości importera.

Wersja profilu jest niezależna od `asset.version`. `PATCH` doprecyzowuje kontrakt, `MINOR` dodaje opcjonalne możliwości, a `MAJOR` zmienia interpretację danych. W fazie 0.x importer jawnie negocjuje każdą wersję.

## 6. Konwencja autorska i opis obiektu

Extras i rozszerzenia tego profilu w glTF wyeksportowanym z narzędzia autorskiego są konwencją autorską. Edytor czyta je raz, przy imporcie modelu, jako pierwszy opis obiektu. Potem wiążącym znaczeniem obiektu jest jego [`asset.xml`](ASSET_FORMAT.md), a glTF daje tylko geometrię: hierarchię i nazwy węzłów, przekształcenia, siatki, UV, szkielety, materiały PBR, tekstury i klatki kluczowe animacji. Datapack, który czyta gra, powstaje z glTF i `asset.xml`; gra nie czyta żadnego z nich.

## 7. Źródła

- [glTF 2.0](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html).
- [Rejestr rozszerzeń](https://github.com/KhronosGroup/glTF/blob/main/extensions/README.md).
- [Rozszerzenia glTF OMI](https://github.com/omigroup/gltf-extensions) — `OMI_physics_shape`, `OMI_physics_body`, opis `KHR_audio_emitter`.
- [KHR_audio_emitter](https://github.com/KhronosGroup/glTF/pull/2137) — projekt rozszerzenia dźwięku.
- [Eksporter świateł Blendera](https://github.com/blender/blender-addons/blob/main/io_scene_gltf2/blender/exp/gltf2_blender_gather_lights.py) — przykład implementacji konwersji; proces przetwarzania przypina konkretną wersję eksportera.
