---
name: amplify-shader-edit
description: Hand-edit Amplify Shader Editor (ASE) .shader files so they keep working in Unity AND stay editable in the ASE node graph. Use when adding/changing features in a shader made with Amplify Shader Editor (file contains a "/*ASEBEGIN ... ASEEND*/" block and CustomEditor "AmplifyShaderEditor.MaterialInspector"), e.g. adding an effect or property, or wiring something into the output — whether the master node is StandardSurfaceOutput (Built-in surface) or a TemplateMultiPassMasterNode (UI/Unlit/URP/HDRP template) — when you cannot open the ASE GUI yourself.
---

# Editing Amplify Shader Editor (ASE) shaders by hand

An ASE `.shader` has three parts:

1. **Generated CG/HLSL** (`Shader "..." { Properties{...} SubShader{...} }`) — what Unity actually compiles and renders.
2. **`/*ASEBEGIN ... ASEEND*/`** — the serialized **node graph**. This is what the ASE window reads to draw the nodes.
3. **`//CHKSM=...`** — a checksum ASE uses to detect external edits.

## Scope & the two shader paradigms — identify this FIRST

ASE emits **two structurally different** kinds of shader. Decide which one you're in *before* editing, because
almost every downstream detail (master node, output ports, CG shape) differs.

| | **Surface output** | **Template master** |
|---|---|---|
| Master node in graph | `StandardSurfaceOutputNode` (id usually `0`) | `TemplateMultiPassMasterNode` |
| CG structure | `#pragma surface surf …` + `void surf(... o)` | `#pragma vertex/fragment` + `fixed4 frag(...) : SV_Target` |
| Where output goes | `o.Albedo`/`Normal`/`Emission`/… by **fixed port index** | the **fragment Color port → `frag` return** (ports defined by the template) |
| Pipelines | Built-in render pipeline | UI / Unlit / URP / HDRP (template-driven) |
| Examples in this project | `ShineObject.shader`, `ChameleonPaint.shader` | `UIEdgeGlow.shader` (Sprites-Default template) |

**How to tell them apart:** the CG body has `#pragma surface` → surface; the ASEBEGIN block has
`TemplateMultiPassMasterNode` → template.

The fixed port tables in the reference (Albedo=0, Normal=1, …) apply **only to the surface paradigm**. A template
master node's input ports are defined by its *template*, not a universal table — see the reference for how to find them.

## The one rule that matters most

**The node graph (ASEBEGIN block) is ASE's source of truth.** When the user opens the shader in ASE and presses
**Save**, ASE *regenerates the entire CG/HLSL body and the checksum from the graph*. Any hand-written CG that
isn't represented in the graph is lost.

Therefore, to satisfy "keep it editable in Amplify", you must edit **both**:
- the **CG body** (so it renders correctly *now*, before any ASE re-save), and
- the **ASEBEGIN node graph** (so ASE shows the feature and regenerates equivalent code),

and keep the two **semantically equivalent**. If you ever *intentionally* let the CG do more than the graph (e.g.
`UIEdgeGlow.shader`'s `frag` runs an 8-tap blur while its graph only encodes 4 taps), **tell the user explicitly**
— a re-save in ASE will silently revert to the graph version.

## Serialization format

Inside the ASEBEGIN block:

```
Version=<editorVersion>
Node;<FullTypeName>, AmplifyShaderEditor, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null;<id>;<x,y>;<node-specific fields...>
...
WireConnection;<targetNodeId>;<targetInputPort>;<sourceNodeId>;<sourceOutputPort>
...
```
then `ASEEND*/` and `//CHKSM=...`.

- `<id>` — a unique integer per node. The StandardSurfaceOutput node is usually `0`.
- `<x,y>` — editor canvas position only; any values are fine.
- Wires reference ports by **index**, not name.

## Golden rule: clone, never invent

Do **not** hand-craft a `Node;...` line from scratch — a wrong **field count** makes ASE fail to parse the whole
graph. This applies double to the `TemplateMultiPassMasterNode` line, which embeds a template GUID + pass config
you cannot reconstruct by hand. Instead:

1. Find a **real** line of the exact node type, preferring the project's own shaders, then the bundled examples:
   ```
   grep -rh "AmplifyShaderEditor.<NodeType>," Assets/Shader Assets/AmplifyShaderEditor/Examples
   ```
   (Use the Grep tool for this in Claude Code.)
2. Copy a matching line and change **only**: the `<id>`, the `<x,y>` position, the property name/label, and the
   default value. For a template master node, change only `<id>` and `<x,y>` — clone from a shader using the *same template*.

This guarantees the field layout is exactly what ASE's parser expects. To confirm a node's input/output ports,
read its source `Assets/AmplifyShaderEditor/Plugins/Editor/Nodes/**/<NodeType>.cs` (look at `CommonInit` /
`AddInputPort` / `AddOutputPort` order), or read the port list at the tail of a serialized line.

## Keep the Properties block in sync

Adding a property touches **three** places — keep them consistent:
1. the `Properties { ... }` block (the inspector entry, with attributes like `[HDR]`, `[PerRendererData]`, `[MaterialToggle]`),
2. the CG **`uniform`** declaration, and
3. a **property node** in the graph (`RangedFloatNode`, `ColorNode`, `Vector2Node`, …), mirroring the same attributes.

## Loops & iteration — there is no loop node

The ASE graph has **no `for`/`while` node**. Any real iteration (an N-tap blur, an accumulation loop, a raymarch,
a fixed-count sampling kernel) must live inside a **Custom Expression node** (`AmplifyShaderEditor.CustomExpressionNode`):
write multi-line HLSL into it, and because the code contains a `return`, ASE treats it as a generated **function**
(its inputs become arguments, its output the return type) and calls it from the graph. This is the *only* way to
keep a loop represented inside the graph rather than as graph-less CG.

- This is exactly the gap behind `UIEdgeGlow.shader`'s documented divergence (8-tap CG vs 4-tap graph): a Custom
  Expression node holding the tap loop would let the graph own the full effect, so an ASE re-save wouldn't degrade it.
- **No bundled example uses this node**, so there is nothing to clone, and its code is serialized inline with
  encoded line-terminators + a variable input count — it is the node most likely to break if hand-written. Prefer to
  **have the user add this one node in the ASE GUI** (paste the HLSL there), or keep the loop in CG and flag the
  divergence; only hand-serialize it as a last resort, after a field-count diff. See the reference entry for details.
- **You must tell the user, when a shader ends up using a loop / Custom Expression node, that it has performance
  cost** and what to watch (see below). Make this part of the hand-off, not an afterthought.

> **⚠️ Performance — report this to the user whenever a loop is introduced.** A loop in the fragment/`surf` stage
> runs **every iteration per pixel**, multiplying cost by fill rate. Texture samples inside a loop are the worst
> offender (bandwidth-bound, and a dynamic `[loop]` can't be cached/unrolled). Guidance to pass on: keep the
> iteration count a **small compile-time constant** (so the compiler can `[unroll]`); avoid loops in UI/sprite or
> mobile shaders where overdraw is high; prefer cheaper structural alternatives (separable/two-pass blur, mip
> sampling, precomputed lookups) over brute-force kernels; and profile on the target device, not the editor.

## Verification you can (and can't) do

- **Can:** diff your new/cloned line's field count against the real line you cloned from; re-check CG↔graph equivalence by hand.
- **Can:** ask the user to let Unity reimport the shader and report any **Console** compile errors (this project
  has a `Library/`, so Unity is installed) — that catches CG mistakes before ASE is ever opened.
- **Can't:** open the ASE GUI yourself to confirm the graph loads/renders. Say so, and ask the user to open the
  shader in ASE, confirm the nodes appear, and press Save (which regenerates clean code + checksum).

## Checksum

A stale `//CHKSM=...` is **non-fatal** — ASE still loads the graph (it may warn "shader was modified externally");
re-saving in ASE regenerates it. Keep the line present; you don't need to recompute it.

## Workflow

1. **Identify the paradigm** (surface vs template — see table above) and **read** the existing shader: property
   names, the master-node line (keep its id/name/CustomEditor), and the highest existing node id.
2. **Design** the node graph for the new feature (sketch nodes + wires) and the equivalent CG.
3. **Write the CG body** changes (Properties entry + `uniform` + `surf`/`frag` logic). Make it compile and render on its own.
4. **Add the nodes**: for each, clone a real example line, give it a fresh unique id, set position/name/default.
5. **Add WireConnections**, verifying every port index against the node's port order (and, for a template master
   node, against the template's injection markers).
6. **Re-check equivalence** between CG body and graph; flag any intentional divergence to the user.
7. **Hand off:** tell the user to reimport (check Console) and open in ASE + Save. Note you can't run the ASE GUI
   yourself. **If the feature uses a loop / Custom Expression node, explicitly report the performance cost and the
   mitigations** (constant iteration count, watch texture samples in loops, UI/mobile fill rate).

## Reference

Per-node field facts (surface + template nodes, math/util nodes) and full worked examples —
**[reference/node-reference.md](reference/node-reference.md)**. Read the entries for the node types you touch.
