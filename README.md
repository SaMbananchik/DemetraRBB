# DemetraRBB (DemetraReworkByBanan)

> **Unity Editor Toolkit для билдеров SCP:SL 15.0 / Demetra Studio**\
> **Unity Editor Toolkit for SCP:SL 15.0 / Demetra Studio builders**

[🇷🇺 Русский](#-%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9) · [🇬🇧 English](#-english) · [📦 Releases](https://github.com/SaMbananchik/DemetraRBB/releases)

---

## 🇷🇺 Русский

**DemetraRBB** — переработанный и ускоренный инструментарий для сборки схематиков SCP:SL в Unity.\
Формат вывода `.zip` / `.json` полностью совместим с оригинальным **MER / Demetra Studio** (включая поддержку `ClientOnly`).

### Требования

* **Unity 6000.0** (рекомендуется `6000.0.83f1`) или **Unity 2021.3 LTS**.
* Windows 10 / 11 (для работы встроенного `Tools/StudioMedia`).

---

### Способ 1 — Установка с нуля (Полный проект)

Подходит, если у тебя ещё нет проекта `DemetraStudioUnity`.

1. Перейди на страницу **[Releases](https://github.com/SaMbananchik/DemetraRBB/releases)** и скачай самый свежий архив **`DemetraRBB_vX.Y.Z_FullProject.zip`**.
2. Распакуй архив в любую удобную папку (желательно без кириллицы в пути, например `D:\UnityProjects\DemetraRBB_Project`).
3. Открой **Unity Hub** → **Add** → **Add project from disk** и выбери распакованную папку.
4. Открой проект и дождись первичного импорта ассетов.

---

### Способ 2 — Автообновление внутри Unity (в 1 клик)

Если у тебя уже установлена версия **v2.4.0 или выше**:

1. В верхнем меню Unity нажми **`DemetraRBB → Проверить обновления (GitHub)`** (или открой **`DemetraRBB → Hub → Интерфейс`**).
2. Если доступна новая версия — нажми **«Обновить в 1 клик»**.
3. Скрипт сам сделает резервную копию текущей папки `Assets/SLCustomObjects/` в `Temp/DemetraRBB_Backup.zip`, скачает свежий патч и обновит файлы без удаления твоих сцен и `.meta`.
4. При необходимости можно откатиться кнопкой **«Откатить последнее обновление»** во вкладке `Интерфейс`.

---

### Способ 3 — Ручное обновление (Патч)

Подходит, если у тебя уже есть `DemetraStudioUnity` или старая версия `DemetraRBB`, либо нужно накатить хотфикс вручную.

1. **Сохрани сцену** и закрой Unity (или просто сверни, но лучше закрыть).
2. Скачай со страницы **[Releases](https://github.com/SaMbananchik/DemetraRBB/releases)** архив **`DemetraRBB_vX.Y.Z_Patch.zip`**.
3. Открой архив и перенеси папку **`Assets/`** прямо в корень своего проекта (`DemetraStudioUnity/`) **с заменой совпадающих файлов**.

   > ⚠️ **Важно:** **НЕ удаляй** старую папку `Assets/SLCustomObjects/` перед распаковкой! Иначе удалятся `.meta`-файлы и собьются ссылки скриптов на уже готовых сценах.
4. Снова открой проект в Unity и дождись перекомпиляции.

---

### Быстрый старт

* **Компиляция карты:** повесь компонент `Schematic` на корневой объект схематика (масштаб корня `1, 1, 1`) и нажми **`Compile`** в Inspector.
* **Пустые папки:** обычный **`ПКМ → Create Empty`** автоматически компилируется как MER `Empty` — вешать `SLObject` на него не нужно.
* **Быстрый поиск (`Alt + Q`):** мгновенный спавн любых префабов, 70 предметов, 141 модели SL15 и запуск команд.
* **Окно инструментов:** **`DemetraRBB → Hub`** (ускоритель, массивы, кисть, палитра карты, помощник куратора QC и космический ползунок режимов интерфейса).

### Если на старой сцене появился `Missing (Mono Script)`

Нажми в верхнем меню Unity:\
**`DemetraRBB → Инструменты → Починить Missing Scripts на сцене`** или **`Починить и пересобрать все 24 префаба`**.

---

## 🇬🇧 English

**DemetraRBB** is a reworked, faster Unity Editor toolkit for building SCP:SL schematics.\
The exported `.zip` / `.json` format remains 100% compatible with **MER / Demetra Studio** (including `ClientOnly` support).

### Requirements

* **Unity 6000.0** (`6000.0.83f1` recommended) or **Unity 2021.3 LTS**.
* Windows 10 / 11 (required for `Tools/StudioMedia`).

---

### Option 1 — Fresh Installation (Full Project)

Best if you don't have `DemetraStudioUnity` installed yet.

1. Go to **[Releases](https://github.com/SaMbananchik/DemetraRBB/releases)** and download the latest **`DemetraRBB_vX.Y.Z_FullProject.zip`**.
2. Extract the archive to a clean path (e.g. `D:\UnityProjects\DemetraRBB_Project`).
3. Open **Unity Hub** → **Add** → **Add project from disk** and select the extracted folder.
4. Open the project and wait for Unity to finish importing assets.

---

### Option 2 — 1-Click Auto-Update inside Unity

Available if you already have **v2.4.0 or newer**:

1. In Unity's top menu, click **`DemetraRBB → Проверить обновления (GitHub)`** (or open **`DemetraRBB → Hub → Интерфейс`**).
2. If a newer version is available, click **Update**.
3. The updater automatically creates a backup in `Temp/DemetraRBB_Backup.zip`, downloads the latest patch, and extracts it safely over `Assets/SLCustomObjects/` without touching your scenes or `.meta` files.
4. You can roll back anytime using the rollback button in the **Interface** tab.

---

### Option 3 — Manual Update (Patch Only)

Use this if you already have `DemetraStudioUnity`, an older `DemetraRBB` version, or need to apply a hotfix manually.

1. **Save your scene** and close Unity.
2. Download **`DemetraRBB_vX.Y.Z_Patch.zip`** from **[Releases](https://github.com/SaMbananchik/DemetraRBB/releases)**.
3. Extract the **`Assets/`** folder from the archive directly into your Unity project root (`DemetraStudioUnity/`), **overwriting existing files**.

   > ⚠️ **Important:** **DO NOT delete** the existing `Assets/SLCustomObjects/` folder before extracting! Deleting it removes `.meta` files and breaks script references in your scenes.
4. Reopen the project in Unity and wait for script recompilation.

---

### Quick Start

* **Compiling a schematic:** attach the `Schematic` component to your root `GameObject` (keep root scale at `1, 1, 1`) and click **`Compile`** in the Inspector.
* **Empty groups:** standard **`Right-Click → Create Empty`** automatically exports as a MER `Empty` — no `SLObject` component needed.
* **Quick Palette (`Alt + Q`):** instant Spotlight search to spawn any prefab, 70 pickups, 141 SL15 models, or run actions.
* **Main Hub:** open **`DemetraRBB → Hub`** for alignment, arrays, surface brush, map color palette, Curator QC checks, and the Cosmic UI mode slider.

### Troubleshooting `Missing (Mono Script)` on old scenes

In Unity's top menu, run:\
**`DemetraRBB → Инструменты → Починить Missing Scripts на сцене`** or **`Починить и пересобрать все 24 префаба`**.
