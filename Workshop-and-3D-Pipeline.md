# 🛠️ 3D-Мастерская и гибридный пайплайн Forma + Blender 5.2

<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/main_menu_workshop_button.png" alt="3D Workshop Access" width="100%" />
  <br>
  <em>Интерактивная 3D-Мастерская в Главном меню: 73 каталожные позиции в 4 категориях с ручным осмотром 360°</em>
</p>

В игре собрана библиотека из **81 3D-модели (`.obj`)**, из которых **73** доступны для интерактивного вращения, панорамирования, зума и разбора подсистем прямо в **3D-Мастерской** по 4 разделам (`src/AppMenu.cpp`):
1. **Флот** — `ark_ship`, `ring_ship`, `mining_dreadnought`, `dart`, `shuttle`, `sail`, `lander`, `rover`, `spacex_dragon`, `soyuz` и др.
2. **Колонии** — 20 модульных типов планетарной инфраструктуры (`colony_dome`, `colony_pad`, `colony_factory`, `colony_nuclear`, `colony_hydro`, `colony_parliament` и др.).
3. **Станции и мегаструктуры** — `station`, `station_aurora` (включая `_core`, `_ring`, `_panels`), `telescope` (включая `_body`, `_mirror`), `station_megastructure`, `bridge_interior`, `deep_sentinel`, `recon_drone`, `sos_beacon`, `relic_probe`, `jumpgate`, `warp_core`.
4. **Небесные тела** — `asteroid_1`, `asteroid_2`, `asteroid_3`.

---

## 1. Флагманы на чистом Blender 5.2 Cycles 2K PBR

<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/megastructure_showcase.png" alt="Orbital Megastructure 98k tris" width="100%" />
  <br>
  <em>Орбитальная мегаструктура (98 696 треуг.) и 2K Cycles PBR-карты (V-flip safe BI_RGB BMP)</em>
</p>

* **`ark_ship.obj`** (**132 392 треуг.**) — `tools/build_interstellar_ark.py`
* **`ring_ship.obj`** (**102 094 треуг.**) — `generate_ring_ship.py`
* **`station_megastructure.obj`** (**98 696 треуг.**) и **`bridge_interior.obj`** (**24 044 треуг.**) — `tools/build_megastructure_and_bridge.py`
* **`deep_sentinel.obj`** (**24 148 треуг.**) и **`recon_drone.obj`** (**19 760 треуг.**) — `tools/build_new_space_assets.py`

Все модели проходят `WeightedNormal` + явную триангуляцию `BEAUTY` (для рантайм-загрузчика `ObjModel.cpp`) и получают полный набор из **5 текстур 2048×2048 24-bit BI_RGB BMP**: `_albedo`, `_normal` (tangent space), `_rough`, `_metal` и `_emissive` с переворотом V-оси (`np.flipud`).

---

## 2. Гибридный конвейер: Forma 0.4.5 (Rust/WASM CAD) → Blender 5.2

Для инженерно точных корпусов с фасками, прорезями, болтами, резьбой и гексагональными решётками в проект внедрён двухступенчатый пайплайн:
1. **Forma-Pipe CAD (`tools/forma/*.forma`)**: параметрический B-rep ядерный прогон `forma-3d eval --strict --critique --scene`, гарантирующий замкнутость геометрии (`WT=ok, NM=0, B=0`) и генерирующий многоматериальный `.glb` + 4-ракурсный чертёж (`docs/screens/*_forma_cad.png`).
2. **Blender 5.2 Cycles Bake (`tools/build_*_hybrid.py`)**: импорт `.glb`, разделение на модули и/или очистка glTF-эмиссии, наложение микро-нормалей (ячейки Вороного для Kapton/Solar/Obsidian и шлифованное зерно для сплавов), `MicroBevel` + `WeightedNormal` + `BEAUTY`, запекание 2K карт и экспорт `.obj`.

### Одиночные гибридные модели (`tools/build_sos_beacon_hybrid.py`, `tools/build_trio_hybrid.py`)
* **`sos_beacon.obj`** (14 105 треуг.) — аварийный буй бедствия с титановым ядром, прорезным кожухом, резьбовым блоком РИТЭГ и 3D-эмбоссингом `"SOS"`.
* **`relic_probe.obj`** (14 678 треуг.) — реликтовый зонд со спиральными бронзовыми рёбрами, обсидиановым монолитом и подвешенным квантовым кристаллом.
* **`colony_pad.obj`** (16 770 треуг.) — восьмиугольная стартовая площадка (`min(Z) == 0.000`) с 4 газоотводными траншеями, криомачтами и криотанками.
* **`sail.obj`** (13 650 треуг.) — нанозонд **Starshot** с золотой шестигранной мембраной Kapton и параболическим приёмником лазерного луча.

<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/sos_beacon_showcase.png" alt="SOS Beacon Showcase" width="49%" />
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/sail_showcase.png" alt="Starshot Sail Showcase" width="49%" />
  <br>
  <em>Cycles 2K PBR витрины гибридных моделей: аварийный буй SOS и фотонный парусник Starshot</em>
</p>

### Модульные орбитальные комплексы с общим UV-атласом (`tools/build_modular_hybrid.py`)
Все составные модули упаковываются одновременно в общий бесконфликтный 2K UV-атлас с сохранением осей вращения `LOD0` в `(0, 0, 0)`:
* **Космический телескоп JWST (`telescope.obj` = `telescope_body` + `telescope_mirror`, 6 246 треуг.)**: 5-слойный ромбовидный экран Kapton, кардан DTA и **18 бериллиевых золотых шестиугольных сегментов** с триподом.
* **Станция «Аврора» (`station_aurora.obj` = `_core` + `_ring` + `_panels`, 31 495 треуг.)**: вращающееся 16-шпангоутное жилое кольцо, криосферы, узлы IDA и перфорированные крылья SARJ (`station_aurora_panels` выведены в Мастерскую).

<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/telescope_showcase.png" alt="JWST Telescope Showcase" width="49%" />
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/station_aurora_showcase.png" alt="Aurora Station Showcase" width="49%" />
  <br>
  <em>Модульные комплексы с едиными 2K PBR-атласами: телескоп JWST и станция дальнего рубежа «Аврора»</em>
</p>
