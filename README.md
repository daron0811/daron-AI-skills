# daron-AI-skills

**English** | [繁體中文](README.zh-TW.md)

My personal AI skills vault: a structured repository for multi-model prompt templates.

## Skills

### [amplify-shader-edit](skills/amplify-shader-edit/SKILL.md)

Hand-edit **Amplify Shader Editor (ASE)** `.shader` files so they keep working in Unity **and** stay editable in the ASE node graph — for when you can't open the ASE GUI yourself.

An ASE shader has three coupled parts that must stay in sync:

1. **Generated CG/HLSL** — what Unity actually compiles and renders.
2. **`/*ASEBEGIN ... ASEEND*/`** — the serialized node graph that the ASE window reads.
3. **`//CHKSM=...`** — a checksum ASE uses to detect external edits.

The key rule: the **node graph is ASE's source of truth** — pressing *Save* in ASE regenerates the entire CG body from the graph, so any change must be made to *both* the CG body and the graph and kept semantically equivalent.

**Use it when** adding or changing a feature/property in a shader made with Amplify Shader Editor (the file contains an `/*ASEBEGIN ... ASEEND*/` block and `CustomEditor "AmplifyShaderEditor.MaterialInspector"`), whether the master node is a Built-in `StandardSurfaceOutput` or a `TemplateMultiPassMasterNode` (UI/Unlit/URP/HDRP).

Highlights:
- Identifies the two ASE paradigms (surface output vs. template master) before editing.
- "Clone, never invent" — copy a real serialized node line and change only id/position/name/default, so the field layout always matches ASE's parser.
- Keeps the `Properties` block, CG `uniform`, and graph property node consistent.
- Handles loops/iteration via Custom Expression nodes, and flags the performance cost to the user.
- A detailed [node reference](skills/amplify-shader-edit/reference/node-reference.md) with per-node field facts and worked examples.
