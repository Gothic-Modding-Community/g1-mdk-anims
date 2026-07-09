# _WORK Directory

This directory contains the working data for Gothic 1 animation extraction and organization.

## Directory Structure

```
_WORK/
└── DATA/
    └── ANIMS/
        ├── *.MDS               # Character MDS source files
        ├── MDS_MOBSI/          # MDS source files for mobsis (interactable) objects
        ├── MDS_OVERLAY/        # MDS source files for overlay animations
        ├── ASC_ANIMS/          # Extracted animation ASC files (per-character animations)
        ├── ASC_BODIES/         # Body mesh ASC files for all characters (and armors)
        ├── ASC_MOBSI/          # Extracted ASC source files for mobsis
        │   ├── ANIMATED/       # Animated mesh/source ASC files from MDS_MOBSI
        │   ├── USE/            # Use animation ASC files for animated MOBSI
        │   └── STATIC/         # Static mesh/source ASC MOBSI files
        ├── ASC_MORPHMESH/      # Morph mesh ASC files
        │   ├── AMBIENT/        # Ambient morph meshes (bushes, water effects)
        │   ├── BOWS/           # Bow morph meshes (mesh + shoot animations)
        │   ├── CROSSBOWS/      # Crossbow morph meshes (mesh + shoot animations)
        │   └── HEADS/          # Head morph meshes (blink, emotions, viseme, hair)
        └── _COMPILED/          # Compiled MDL/MDH/MDM/MAN output files
```

### MDS Files

MDS files define models, their mesh references, and animation enums. They are the source
input files that reference ASC files for both mesh geometry and animations.

- **Root `*.MDS`** — Character MDS files (HUMANS.MDS, BABE.MDS, GOBBO.MDS, ORC.MDS, etc.)
- **MDS_MOBSI/** — MDS files for interactable objects (chests, doors, benches, etc.)
- **MDS_OVERLAY/** — MDS files for overlay animations (sprinting, swimming, combat styles, etc.)

### ASC Files

ASC files contain the actual animation data and mesh definitions.

- **ASC_ANIMS/** — Per-character animation ASC files extracted from MDS `ani` entries
- **ASC_BODIES/** — Body mesh ASC files for all characters (armor variants included)
- **ASC_MOBSI/ANIMATED/** — Mesh/source ASC files extracted from `meshAndTree` entries in MDS_MOBSI
- **ASC_MOBSI/USE/** — Use animation ASC files referenced in `ani` entries of MDS_MOBSI
- **ASC_MOBSI/STATIC/** — Static mesh/source ASC files for non-animated MOBSI objects
- **ASC_MORPHMESH/** — Morph mesh ASC files paired with MMS (morph mesh set) companion files
  - **AMBIENT/** — Environmental morph meshes (bushes swaying, water effects)
  - **BOWS/** — Bow meshes with draw/shoot morph animations
  - **CROSSBOWS/** — Crossbow meshes with draw/shoot morph animations
  - **HEADS/** — Head morph meshes (eye blink, facial emotions, viseme, hair variants)

### _COMPILED/

Compiled output files generated from the MDS sources, including MDL, MDH, MDM, and MAN files.
