# DESKTOP-SDK

**Generated:** 2026-03-31
**Source:** codeberg.org/euro_Office/desktop-sdk (fork of ONLYOFFICE/desktop-sdk)
**Files:** ~6.6k | **License:** Proprietary (freeware)

## OVERVIEW

C++ desktop integration SDK — bridges the core engine with desktop applications (ONLYOFFICE Desktop Editors).

## STRUCTURE

```
desktop-sdk/
├── CMakeLists.txt           # CMake build config
├── src/                     # Main source (C++ .cc, .h)
├── resources/               # PNG icons/images
└── (various C++ modules)
```

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| Desktop integration APIs | `src/` | C++ headers and implementations |
| Icons/images | `resources/` | ~558 PNG files |
| Build config | `CMakeLists.txt` | Standard CMake |

## CONVENTIONS

- CMake build: `cmake -B build && cmake --build build`
- No linter config — follow existing C++ style
- **Different license** from other repos: proprietary freeware, NOT AGPL

## ANTI-PATTERNS

- NEVER assume AGPL licensing applies here — this is proprietary freeware
- NEVER break ABI compatibility without coordinating with desktop-apps

## NOTES

- Sits between core/ (below) and desktop-apps/ (above) in the dependency chain
- ~3k header files, ~1.9k .cc implementation files
