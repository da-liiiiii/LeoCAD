# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
# Generate Makefile (Linux/macOS)
qmake PREFIX=/usr

# Generate Visual Studio project (Windows)
qmake -tp vc

# Build
make -j$(nproc)           # Linux/macOS
nmake                      # Windows MSVC

# Build with custom parts library path
qmake PREFIX=/usr DEFINES+=LC_DISABLE_UPDATE_CHECK=1 DEFINES+=LC_LDRAW_LIBRARY_PATH=\"/path/to/ldraw\"

# The .pro file creates build output in build/debug or build/release
```

- Requires Qt 5.4+ (supports Qt 6.x, automatically uses `openglwidgets` module for Qt 6)
- C++17 required (`CONFIG += c++17`)
- On Windows MSVC: zlib via QtZlib headers, linker needs `advapi32 shell32 opengl32 user32 gdi32`
- On Linux/macOS: system zlib (`-lz`)
- CI: GitHub Actions (Ubuntu/macOS) and AppVeyor (Windows, Linux, macOS)

## Architecture

LeoCAD is a Qt/OpenGL desktop application for creating virtual LEGO models using the LDraw parts library.

### Source Layout

| Directory | Purpose |
|---|---|
| `common/` | Core application code (models, rendering, UI widgets, library) |
| `qt/` | Platform-specific entry point (`qtmain.cpp`), Qt-specific dialogs |
| `resources/` | Icons, translations (`.ts` files for 8 languages), Qt stylesheets |
| `tools/` | NSIS installer scripts, AppImage/AppRun, icons |
| `docs/` | README, license, man page |

### Core Object Graph

```
lcApplication (singleton, via global gApplication)
  ├── lcPiecesLibrary   — loads parts library from library.bin archive or LDraw directory
  │     ├── PieceInfo (shared per part type)
  │     ├── lcLibraryPrimitive (sub-file geometry, loaded on demand)
  │     └── lcTexture
  └── Project           — the open document
        ├── lcModel[]   — sub-models (LDraw MPD format); first model is the main model
        │     ├── lcPiece[]   — part instances (extends lcObject)
        │     ├── lcCamera[]
        │     ├── lcLight[]
        │     ├── lcGroup[]
        │     └── undo/redo history (lcModelHistoryEntry sequences)
        └── lcInstructions   — building instruction generation
```

- **lcObject** is the abstract base for `lcPiece`, `lcCamera`, `lcLight`
- **lcStep** (`quint32`) is the fundamental timeline unit — each piece has `mStepShow`/`mStepHide` controlling visibility per step
- **lcModel** owns all selection logic, tool operations (move/rotate/insert/erase/paint), and history

### Rendering Pipeline

1. `lcView::OnDraw()` calls `lcModel::GetScene(Scene, Camera, ...)` to populate render meshes
2. `lcScene` collects `lcRenderMesh` entries (world matrix + `lcMesh*` + color + state) and sorts into opaque/translucent
3. `lcScene::Draw(lcContext*)` renders all meshes using OpenGL shader programs
4. `lcContext` wraps OpenGL state management (6 material types: unlit color, textured, fake-lit, etc.)
5. `lcMesh` holds vertex/index GPU buffers with 2 LOD levels, loaded from binary cache files

### View System

- `lcView` is the OpenGL viewport (not a QWidget directly — it is hosted by `lcViewWidget`)
- Static `mViews` vector tracks all live views across all models
- `lcViewManipulator` + `lcViewSphere` handle camera orbit/pan/zoom controls
- Tools are tracked via `lcTrackTool` enum; mouse events map to tool operations on `lcModel`

### Key Dependencies

- Qt modules: Core, Gui, Widgets, OpenGL, Network, Xml, Concurrent, PrintSupport; optionally Gamepad
- OpenGL (desktop or ES); shader programs are inline strings in `lc_context.cpp`
- zlib for archive reading
- LDraw parts library (library.bin) — required at runtime, not bundled in the source repo

### File Format Support

- **Read**: LDraw (.ldr, .dat, .mpd), LDD (.lxf), set inventories
- **Write/Export**: LDraw, 3DS, COLLADA, Wavefront OBJ, CSV, HTML (step images + parts list), POV-Ray, BrickLink

### Important Patterns

- All central singletons accessed through global functions: `gApplication`, `lcGetPiecesLibrary()`, `lcGetActiveProject()`, `lcGetActiveModel()`
- Undo/redo uses a history sequence system — operations wrapped in `BeginHistorySequence()`/`EndHistorySequence()` inside `lcModel`
- The codebase prefixes all custom types with `lc` (classes, enums, globals)
- `quint32` colors are RGBA packed: `LC_RGBA(r,g,b,a)` macro
- Parts library uses async loading via `QtConcurrent` with a mutex-protected queue
