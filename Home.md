# 🌌 Astro-Voyager — Официальная База Знаний

<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/cinematic_intro_v5_1_15_title.png" alt="Astro-Voyager Cinematic 3D Intro" width="100%" />
  <br>
  <em>Кинематографичное 3D-интро Astro-Voyager (v5.1.15 → v5.3.0): симулятор Вселенной, релятивистской астрофизики и межзвёздных экспедиций</em>
</p>

Добро пожаловать в официальную базу знаний **Astro-Voyager** — физически корректного 3D-симулятора Вселенной на **C++17** и **OpenGL 3.3 Core**.

Проект объединяет численное RK4/RKF45-линзирование чёрных дыр Шварцшильда и вращающихся чёрных дыр **Керра ($a/M \le 0.998$)**, сверхсветовой варп-привод Алькубьерре, 24-этапное развитие планетарных колоний с экипажем, динамические события глубокого космоса, интерактивную 3D-Мастерскую (**81 модель** / **73 карточки каталога**) и ветвящуюся кампанию с **8 концовками Мультивселенной**.

---

## 🧭 Разделы Базы Знаний

### 🎮 1. [Руководство пилота и управление](Pilot-Guide-and-Controls)
<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/holo_flight_hud.png" alt="Holo Flight HUD" width="100%" />
  <br>
  <em>Коллиматорный ИЛС, 3D-кокпит с лонжеронами, Zero-UI и 6-вкладочный бортовой терминал</em>
</p>

Полный справочник пилота:
* Управление полётом (`WASD` / `Space` / `Shift` / `Ctrl`), 4 режима камеры (`V`, `Shift+V` для выхода в космос EVA) и поддержка геймпада.
* Единый бортовой терминал (`Tab`, вкладки `1..5`), стыковка (`E`), посадочные опоры (`G`), взаимодействие с событиями (`F`), орбитальный круиз (`R`) и Photo Mode (`F8`).

---

### 🚀 2. [Колонии, экипаж и события глубокого космоса](Colonies-Crew-and-Space-Events)
<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/colony_factory_showcase.png" alt="Colony Surface Infrastructure" width="100%" />
  <br>
  <em>Планетарная застройка колоний по 9 функциональным районам с грунтовым контактом</em>
</p>

Геймплейные системы и синергия **v5.3.0**:
* 24-этапная эволюция колоний, ночные огни поселений (`u_ColonyBeacon`) и ускоренное обслуживание/лечение в космопорту.
* Офицеры экипажа (`PeopleSystem`: Главный инженер, Научный офицер, Штурман, Медик).
* Динамические встречи (`SpaceEventsSystem`: **аварийный буй SOS**, **перехват болида**, **реликтовый зонд**), сбор опасной радиационной/приливной телеметрии и 10-км разведдрон.

---

### 🛠️ 3. [3D-Мастерская и гибридный пайплайн Forma + Blender 5.2](Workshop-and-3D-Pipeline)
<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/ark_ship_showcase.png" alt="Interstellar Ark 2K PBR" width="100%" />
  <br>
  <em>Флагман Interstellar Ark (132 тыс. треуг.) и гибридная линейка Forma B-rep CAD → Blender Cycles 2K PBR</em>
</p>

Архитектура 3D-контента:
* Каталог Мастерской (Флот, Колонии, Станции и мегаструктуры, Небесные тела) и гибридный конвейер `forma-3d --strict` → Blender Cycles 2K BI_RGB BMP.
* Новые модели: **аварийный буй SOS** (`sos_beacon`), **реликтовый зонд** (`relic_probe`), ремастеры **телескопа JWST** (`telescope`), **станции «Аврора»** (`station_aurora`), **фотонника** (`sail`) и **посадочной площадки** (`colony_pad`).

---

### 🔬 4. [Релятивистская оптика, Керр и геометрия пространства-времени](Relativistic-Optics-and-Spacetime)
<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/sgra.png" alt="Sgr A* Lensing" width="100%" />
  <br>
  <em>Трассировка геодезических, спин Керра (a/M ≤ 0.998), эргосфера и доплеровский биминг диска</em>
</p>

* Метрики Шварцшильда и Керра в `shaders/bh.frag`: эргосфера, внутренний ISCO Бардина, эффект Лензе–Тирринга и кросс-проверка уравнением Бине.

---

### 🪐 5. [Астрономический атлас: двойная система OJ 287](OJ-287-Binary-Black-Hole)
<p align="center">
  <img src="https://raw.githubusercontent.com/remageht/astro-voyager/main/docs/screens/oj287.png" alt="OJ 287 Binary Black Hole" width="100%" />
  <br>
  <em>Сверхмассивная двойная система чёрных дыр OJ 287 в Astro-Voyager</em>
</p>

* Физика пары $18.35 \cdot 10^9\,M_\odot$ и $150 \cdot 10^6\,M_\odot$, прецессия $39.1^\circ$ за оборот и пробои аккреционного диска.

---

### 📜 6. [Хроники Вселенной: Мистик, Арсений и 8 финалов](Lore-Mystic-and-Arseny) &nbsp;•&nbsp; 🧠 [Матрица Astro-Zettelkasten](Astro-Zettelkasten-Matrix)
* Лор экспедиции, экипаж (Мия Сато, д-р Елена Ростова, коммандер Марк Хейл, Егорка-6), граф мыслей «Второй мозг» и условия **8 финалов Мультивселенной**.

---

### ⚙️ 7. [Архитектура движка и инженерия](Engine-Architecture)
* Устройство C++17 / OpenGL 3.3 Core ядра, **29/29 юнит-тестов CTest**, статические проверки, валидация шейдеров GLSL и 7 рабочих джоб CI/CD.
