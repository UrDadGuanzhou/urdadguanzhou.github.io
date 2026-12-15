# Shoulder model provenance and license

`shoulder-upper-body.glb` is an optimized copy of Innerscene's
[`Human base mesh with editable 53-bone rig`](https://www.innerscene.com/tools/library/3d-parts/human-base-mesh-with-editable-53-bone-rig-8e7c8ab1).

- Upstream download: <https://www.innerscene.com/api/library/human-base-mesh-with-editable-53-bone-rig-8e7c8ab1/download>
- Upstream source: Innerscene, built from MakeHuman/MPFB body, rig, and skin assets
- License: [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
- MakeHuman asset license: <https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md>
- Local SHA-256: `2214c31a309fc1a2908b9ad6c94cf4a0e100e33abae33f2435f153509f8f0888`

The upstream GLB was optimized locally with glTF Transform using meshopt
compression and a conservative simplification pass. The resulting file is about
414 KB. Its material is replaced at runtime with the same matte beige teaching
material used by the hand model, and the coral interactive regions are rendered
on the mesh surface.
