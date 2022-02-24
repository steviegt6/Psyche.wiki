# Modding
_Psyche_'s main purpose is to offer an extensive modding API without the need to modify the program's source code. This philosophy is an extension of _Psych Engine_, with a focus on power and efficiency instead of focusing on offering a simple, primitive API for people that are unfamiliar with programming and scripting.

## Mod Loading Structure
Mods are simply objects that provide a catalyst for content loading. For simplicity's sake, a mod is just in charge of loading additional objects called "content packs", as well as being the basis for the `namespace` of an `Identifier`. This keeps content identification simple, and offloads the job of managing and supplying content so content pack objects. Additionally, this may let a single mod to load multiple different content mods (i.e., a mod can load "vs. My OC" and "vs. Popular Character" at the same time).

Before the game is fully loaded, mod files will be probed and promptly loaded. A hook will be provided for instantiated mod objects, which can then listen to [`DependencyInjector`](dependency-injection)s and [`EventListener`](eventbus-system)s.

While not yet determined how, a mod will supply the game with objects called content packs. These contain core pieces of content, such as weeks and songs. In this design, weeks are simply a way to categorize and transition between songs. Songs will hold much of the self-contained custom logic, such as backdrops, modcharts, and more (backdrops and such will be objects as well).

Additionally, a system for replacing and modifying resources through separate packs is planned.

A flowchart of the loading process:
```
game begins load process
├── mod loading begins
│   ├── mod one is loaded
│   │   ├── load eventbus and depinjection
│   │   └── content packs are provided
│   │       └── weeks and songs are registered
│   ├── mod two is loaded
│   └── ...
├── resources packs are loaded
│   └── any modified songs and weeks are duplicated, with modified data getting replaced. these are then placed in a generated content pack.
├── next load step
└── ...
```