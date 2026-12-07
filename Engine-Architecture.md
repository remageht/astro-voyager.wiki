# ⚙️ Архитектура Движка и Инженерия

<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/warp_tunnel_hero.png" alt="Warp Tunnel Shaders" width="100%" />
  <br>
  <em>Процедурные релятивистские GLSL-шейдеры варп-туннеля и 3D-рендеринга</em>
</p>

**Astro-Voyager** написан на чистом **C++17** и **OpenGL 3.3 Core Profile** без тяжёлых сторонних игровых движков.

---

## 1. Модульное устройство (`src/` и `shaders/`)

### Физика и математическое ядро (Headless / CLI совместимо)
Слой компилируется и тестируется без оконного контекста GLFW:
* `Geodesic.cpp`, `WarpGeodesic.cpp`, `WarpMetric.cpp` — численное интегрирование нулевых геодезических и метрики пузыря Алькубьерре (RK4 / RKF45).
* `Binet.cpp` — аналитико-численный эталон уравнения Бине для валидации трассировки лучей.
* `Kerr.cpp` / `Kerr.h` — уравнения Картера, радиус горизонта $r_+$ и фотонные орбиты Бардина для вращающихся чёрных дыр Керра.
* `SolarSystem.cpp`, `AtmosphereSystem.cpp` — орбитальная механика, рельеф планет, гиперзвуковой нагрев и Рэлей-Ми атмосфера.
* `Catalog.cpp` / `res/catalog.json` — синхронный каталог станций и небесных тел.

### Игровые системы
* `ColonySystem.cpp` — 24 этапа эволюции колоний по 9 функциональным районам, расчёты прочности/щитов и множителя сервиса космопортов `colonySupportServiceMultiplier()`.
* `PeopleSystem.cpp` — реестр офицеров (`ShipCrewRoster`), профессии, опыт, усталость/мораль и восстановление на орбите космопорта `recoverAtSpaceport()`.
* `SpaceEventsSystem.cpp` — динамические встречи (`SosBeacon`, `RogueAsteroid`, `RelicProbe`), гравитационное отклонение болидов и персистентность событий.
* `LandingSystem.cpp` — физика посадочного шасси и автономный **10 км разведдрон**.
* `Zettelkasten.cpp` — ментальный граф мыслей («Второй мозг») и узлы Великого Синтеза.
* `Expedition.cpp`, `StoryJournal.cpp`, `EpilogueSystem.cpp`, `MissionSystem.cpp` — 7-главная кампания, контракты и генератор **8 концовок**.
* `SaveGame.cpp` — JSON-профили сохранения/загрузки и миграции схем.

---

### Графический конвейер OpenGL 3.3 Core (`ASTROVOYAGER_ENABLE_GL=ON`)
<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/ring_ship_turntable.png" alt="Ring Ship Turntable PBR" width="100%" />
  <br>
  <em>Конвейер визуализации геометрии корпуса, IBL-освещения и 5-картового 2K PBR (ship.frag)</em>
</p>

* `SceneManager.cpp` и `SceneRenderSkySolar.cpp` — 3-уровневый дистанционный LOD станций, док-иерархии с дифференциальным вращением (кольца центрифуг, крылья SARJ, кардан телескопа JWST, варп-катушки), ночные огни колоний `u_ColonyBeacon`.
* `ObjModel.cpp` — загрузчик триангулированных `.obj` (`v/vt/vn`) и 24-bit BI_RGB BMP наборов из 5 PBR-карт (`_albedo`, `_normal`, `_rough`, `_metal`, `_emissive`), включая общий атлас `shareTexturesFrom()` для модульных комплексов.
* `shaders/bh.frag` — трассировка лучей чёрных дыр с адаптивным шагом, эргосферой и прекомпиляцией Лензе–Тирринга (`u_KerrSpin`, `u_KerrPrecomp`).
* `shaders/planet.frag` — процедурные биомы экзопланет (`Hercules-b`, Титан, Европа), блики океана `oceanGlintGGX`, кильватерный след `u_Wake` и ночные поселения колоний.
* `PostFX.cpp` — Bright-Pass Downsample (13-tap Jimenez с Karis-filter), Upsample Tent Blur (9-tap), анаморфные блики (`post_streak.frag`), FXAA и тональная компрессия ACES.
* `CockpitRenderer.cpp`, `AppFlightHud.cpp`, `AppMenu.cpp` — диегетический 3D-кокпит, 6-вкладочный терминал и 3D-Мастерская.

---

## 2. Тестирование и CI/CD

В репозитории действуют строгие автоматические ворота качества:
* **Юнит-тесты (CTest)**: **29/29** тестовых целей (`test_interaction`, `test_kerr`, `test_rkf45`, `test_warp_geodesic`, `test_colony`, `test_colony_orbit`, `test_people`, `test_space_events`, `test_landing`, `test_epilogue`, `test_zettelkasten`, `test_intro_cinematic`, `test_save` и др.).
* **Статические проверки**: `tests/test_static_checks.ps1` контролирует целостность каталогов, соответствие шейдеров, валидность C++/PowerShell-инвариантов и наличие сгенерированных CAD/Blender PBR-ассетов при подключённом пакете ресурсов.
* **Валидация шейдеров**: проверка всех `.vert` и `.frag` файлов через `glslangValidator`.
* **GitHub Actions CI**: 7 рабочих джоб — Windows (`windows-latest` + `build-windows-gl` portable zip/exe), Linux (`ubuntu-24.04` + `build-appimage` AppImage/tar.gz), macOS (`macos-latest` + `build-macos-gl`), а также `docker`.
