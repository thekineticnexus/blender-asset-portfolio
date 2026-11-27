# Procedural Game Garments in Blender

A visual case study of the gi and hakama built for the Path of Colossi character pipeline. This is a local asset-development prototype using Blender 5.2, Python, Cycles and FBX.

![Front three-quarter render of the procedural gi and hakama](previews/gi-front.png)

![Rear three-quarter render of the procedural garment](previews/gi-back.png)

## From procedural mesh to game asset

The Python pipeline constructs matching high- and low-resolution garment pieces over a block-proportioned mannequin. It generates the collar, cuffs, pleats and belt geometry, unwraps the low meshes and uses Cycles selected-to-active baking to transfer ambient occlusion and tangent-space normals. The material splits fold shading from base color so the garment can be retinted. The original workflow exports seven low-resolution FBX parts and individual texture maps.

```mermaid
flowchart LR
  A[Procedural garment] --> B[High and low meshes]
  B --> C[UV unwrap and Cycles bake]
  C --> D[Shading overlays and normal maps]
  B --> E[Seven FBX parts]
  D --> F[Blender preview]
  E --> F
```

The main challenge was retaining readable folds on lower-resolution geometry while keeping the material tintable. The renders demonstrate the Blender preview stage. Fit, rigging and deformation in Roblox remain outside this case study.

## Provenance

The project records credit Grok for assistance generating the original Blender script. The project asset ledger records the meshes and renders as project-owned and credits Poly Haven's CC0 Rough Linen for the weave detail. This package contains rendered previews and process documentation. Redistribution rights are reserved for the included project material.
