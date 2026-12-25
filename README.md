# ColorStrideBerth

[配布ZIPをダウンロード](./ColorStrideBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Encode the same linear RGBA vertex colors in a smaller GLB without silently quantizing them.**

A bounded offline glTF 2.0 vertex-color storage tool for small procedural game assets. Unlike approximate palette conversion, it preserves the exact decoded float32 RGBA component bits (including the negative-zero bit when it occurs). An alpha component omitted by VEC3 is always +1.0. Normalized U8/U16 is allowed only when its decoded float32 equals the original component; 4-byte alignment enforced, including padded VEC3 integers.

## Run

Python 3.10+, standard library only. No API, paid service or extra installed library for the core.

```sh
python3 color_stride.py examples/case00.glb examples/case00.json compact.glb receipt.json
```

New output and receipt paths only; exit 0 writes compact GLB+receipt, 2 holds with receipt, 3 rejects invalid/unsupported or I/O failure. A write failure may leave incomplete new output; original stays unchanged. Policy example: `{"allowed_modes":{"Mesh1":["U8x4","F32x4"]},"max_bytes":1000000}`. Each mesh's allowed modes are any nonempty subset of U8x3/U8x4/U16x3/U16x4/F32x3/F32x4. Force a single mode to lock representation. To retain explicit alpha, allow only x4. Byte budget is whole GLB including JSON/BIN headers/padding/offset digit lengths; exact minimum, then fewest encoding changes, then deterministic mode sequence. All finite candidate combinations are serialized, ≤6^4=1296. RGB integer VEC3 still consumes 4/8 bytes due to per-element alignment; explicit stride JSON may make VEC4 smaller. Hence don't assume dropping alpha always saves bytes.

## Author an asset

```sh
python3 build_from_json.py author_example/mesh.json authored.glb
python3 color_stride.py authored.glb author_example/policy.json authored-compact.glb authored-receipt.json
```

JSON positions are integer triples, indices are zero-based triangle triples, rgba linear values [0,1] converted once to float32, mode explicit. The JSON entry point creates the canonical supported GLB; source-specific bit patterns from input GLB are preserved by the optimizer. Input GLB is **only canonical encoder subset**; arbitrary Blender/Godot/exporter files are deliberately rejected rather than silently losing features. 1–4 named meshes/nodes, one indexed triangle primitive each, unique integer-coordinate finite positions (up to 240 vertices/720 index entries per mesh), dense COLOR_0, fixed white material with BLEND/doubleSided. No normals/UVs, animation, morphs, transforms, texture, external resources, extensions, interleaved cross-attribute views or extra metadata. Requires every vertex referenced and non-degenerate triangles. Canonical GLB JSON/BIN byte structure checked by rebuild. This is a small procedural interchange example, not universal production glTF optimizer or GPU bandwidth benchmark.

The normalized definition uses division by 255/65535, then float32 round-to-nearest. For each possible mode check every component; if alpha is not exactly +1.0, VEC3 prohibited. For float32 retain raw bits. The resulting theoretical RGBA equivalence is in this defined format model, not a promise of exact rendered pixels or importers preserving higher precision.

## Verified

- 31 synthetic GLBs: 26 approved, 3 byte-budget holds, 2 representation-policy holds. 64 meshes, 4,179 vertices, 1,393 triangles. Approved originals 163,824→141,496 bytes; canonical all-float4 comparator 169,996→141,496 bytes (16.8% reduction from all-float4). All six output encodings exercised, including forced U8x3/U16x3 to cover stride.
- Independent full normalized-code table (65,792 entries), candidate-length oracle based on JSON edits + aligned offsets, separate binary parser: 671 cases, 4,276 combinations, 31,116 RGBA component bit comparisons; 15 invalid cases rejected.
- Actual Blender 4.3.2 and Godot 4.8 imports, each 8,358 vertex rows and 2,786 triangles over source+compact. Each application's original/compact native color values equal bit-for-bit over 16,716 component positions, observed max difference zero. Geometry and topology unchanged. Negative single component change detected by both.
- Importers themselves quantized colors compared to the GLB f32 model: Blender default BYTE_COLOR/CORNER, 19,446 of 33,432 imported component positions differ in f32 bits, max absolute 0.00445742; Godot 13,558 of 33,432, max 0.00391774. These are importer/storage observations, not optimizer loss. No render/pixel, material shader, other version, compression speed or market-demand claim.

Included examples, optimized GLB, JSON receipts, author example, native negative control, evidence JSON, source and tests, MIT and overview PDF.

## Reproduce

Optional native tests require installed Blender and Godot, in PATH. No native app needed for core.

```sh
bash tests/verify_release.sh "$(pwd)/../color-fresh-proof"
```

Regenerates source fixtures/JSON authoring, tests real CLI and independent oracle, checks extracted files, reimports extracted and regenerated GLBs into both applications and compares native receipt. See SOURCES.md.
