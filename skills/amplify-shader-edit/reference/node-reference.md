# ASE node field reference & worked examples

Companion to [SKILL.md](../SKILL.md). Read only the entries for the node types you are touching.
All facts harvested from this project's ASE install (**v1.9.9.8 / `Version=19908`**) — re-verify against a
real serialized line or the node's `.cs` source if the project's ASE version changes.

## How to read a serialized `Node;` line

```
Node;<FullTypeName>, AmplifyShaderEditor, Version=...;<id>;<x,y>;<node-specific fields...>
```
The tail almost always ends with the **port descriptor list**: a count, then `<TYPE>;<portIndex>` pairs,
first the input ports, then the output ports. Reading that tail off a real line is the fastest way to learn a
node's ports without opening its `.cs`. Wires reference ports by **index**, never by name.

---

## Output / master nodes

### StandardSurfaceOutputNode — Built-in *surface* shaders

Target of `WireConnection;0;<port>;...` (the node id is usually `0`). Input ports:

`0`=Albedo, `1`=Normal, `2`=Emission, `3`=Metallic, `4`=Smoothness, `5`=Occlusion.
(Connecting Emission auto-adds the `"IsEmissive"="true"` tag.)

Custom `Input` struct members the CG side may need, depending on what you wire:
`float2 uv_<Tex>` (per-texture UV), `float4 screenPos`, `float3 viewDir`, `INTERNAL_DATA` (for
`WorldNormalVector`). Surface shaders also generate a shadow-caster pass — world-normal Fresnel needs a
`#ifdef UNITY_PASS_SHADOWCASTER` redefine block (see RimLight example).

### TemplateMultiPassMasterNode — *template* shaders (UI / Unlit / URP / HDRP)

This is the template-paradigm equivalent of StandardSurfaceOutputNode, but it is **not** a fixed-port node.

- The serialized line embeds the **template GUID**, the shader name, and the SubShader/Pass tags
  (e.g. UIEdgeGlow's line carries GUID `0f8ba0101102bb14ebf021ddadce9b49` =
  `Templates/Legacy/Sprites-Default.shader`, plus `Queue=Transparent;...`).
- **Never hand-edit or retype this line.** Clone it verbatim from a real shader built on the *same template*
  and change only the `<id>` and `<x,y>`. The field layout encodes template wiring you cannot reconstruct by hand.
- **Ports are defined by the template, not a table.** The base template file contains `/*ase_*/` injection
  markers; the relevant input ports correspond to its output markers:
  - `/*ase_frag_out:Color;Float4*/` → **fragment Color, port `0`** — becomes `frag`'s returned color. This is
    the one you almost always wire (in UIEdgeGlow: `WireConnection;27;0;81;0`).
  - `/*ase_vert_out:Offset;Float3*/` → **vertex position offset**.
- To discover a master node's ports: resolve its GUID to the base template (`grep -rl <guid> .../Templates`),
  read that template's `/*ase_frag_out*/` / `/*ase_vert_out*/` markers; **or** just read which port the existing
  graph already wires into the master node and match it to the CG `frag`/`vert` output.
- URP/HDRP templates ship here as `.unitypackage` (not imported) — same paradigm, different markers/ports;
  import the matching package before relying on a specific port layout.

### TemplateShaderPropertyNode

References a property **already declared by the template** (e.g. the sprite's `_MainTex`) so the graph can use
it without redeclaring. Tail `...;_MainTex;Shader;False;0;5;SAMPLER2D;0;FLOAT;1;FLOAT;2;FLOAT;3;FLOAT;4` —
output port `0`=SAMPLER2D (feed into a SamplerNode's Tex input).

---

## Property nodes

### RangedFloatNode (a float property)

The six numeric tokens after the final `...;False;` marker are `<value>;0;<min>;<max>;0;1`.
- **`<value>` (1st token) is the actual default** — the easy field to get wrong. (The 4th token is the **max**;
  putting your default there zeroes the real value, and ASE then emits `Range(0, yourNumber) = 0` — e.g. a
  `_ShineWidth` of 0 silently divides by zero.)
- `<min>` = 3rd token, `<max>` = 4th token.
- **`min == max == 0` → a plain `Float` field** (free numeric entry, good for "seconds");
  **`max > min` → a `Range` slider.** Example from UIEdgeGlow: `0.05;0;0;0.15;0;1` = `Range(0,0.15)` defaulting to `0.05`.

### Vector2Node (`AmplifyShaderEditor.Vector2Node`)

Tail `...;False;<defX,defY>;<matX,matY>;0;3;FLOAT2;0;FLOAT;1;FLOAT;2`. First pair = property default, second =
material value (set both the same for a fresh property). Output ports: `0`=XY (float2), `1`=X, `2`=Y.
Can be a `Constant` instead of `Property` (UIEdgeGlow uses `Constant` `_Dir0..3` for the blur tap directions).

### ColorNode

HDR colors carry `;1;[HDR];` (attribute count 1); non-HDR carry `;0;`. Output ports: `0`=RGBA color, `5`=RGB (float3).

---

## Texture / coordinate nodes

### SamplerNode (Texture Sample)

- Albedo/color map: `...;True;0;False;white;Auto;False;Object;...`, output `0`=COLOR.
- Normal map: `...;True;0;True;bump;Auto;True;Object;...`, output `0`=FLOAT3 (already unpacked). CG side uses
  `UnpackNormal(tex2D(...))`.
- **Output ports (v19908):** `0`=RGBA, `1`=R, `2`=G, `3`=B, `4`=A, `5`=RGB(float3). (UIEdgeGlow taps alpha via
  output port `4`: `WireConnection;50;0;40;4`.)
- **Input ports:** `0`=Tex, `1`=UV, `2`=LOD/Bias, `3`/`4`=DDX/DDY, `5`=normal scale, `7`=SamplerState. Clone the
  full v19908 line — it has 8 input ports; do not trust the abbreviated form above for field count.

### TextureCoordinatesNode

Output ports: `0`=UV (float2), `1`=U, `2`=V, `3`=W, `4`=T.

### ScreenPosInputsNode

Tail `Float;False;<mode>;False;0;5;FLOAT4;0;FLOAT;1;FLOAT;2;FLOAT;3;FLOAT;4`. `<mode>` `0`=Normalized
(0..1 screen UV, view-relative), `1`=Raw, `2`=Center. Output ports: `0`=float4, `1`=X, `2`=Y. CG side: declare
`float4 screenPos;` in `Input`, then `screenUV = i.screenPos.xy / i.screenPos.w`.

### ViewDirInputsCoordNode

Tail `Float;False;Tangent;False;0;4;FLOAT3;0;FLOAT;1;FLOAT;2;FLOAT;3` (mode `Tangent`/`World`). Output port
`0` = view direction. CG side: declare `float3 viewDir;` in `Input`.

---

## Math / util nodes

### Unary single-input ops (Abs, Saturate, OneMinus, Fract, …)

Shared tail: `<id>;<x,y>;Inherit;False;1;0;FLOAT;0;False;1;FLOAT;0`. (Fract has no example in this project but is
a `SingleInputOp`, so it follows this pattern exactly.)

### Binary math ops

- Commutative (SimpleAddOpNode, SimpleMultiplyOpNode) support >2 inputs → `...;Inherit;<b>;2;2;0;<type>;...`
  (note the double `2;2`). Multiply/Add variants pick the type of the inputs (`COLOR` vs `FLOAT` vs `FLOAT2`);
  clone the variant that matches your wiring.
- Fixed two-input (SimpleSubtractOpNode, SimpleDivideOpNode) → `...;Inherit;False;2;0;FLOAT;0;False;1;FLOAT;0;False;1;FLOAT;0`
  (single `2`).

### PowerNode

Tail `Inherit;False;False;2;0;FLOAT;0;False;1;FLOAT;0;False;1;FLOAT;0`. Input ports: `0`=base (Value),
`1`=exponent (Pow).

### LerpOp (`AmplifyShaderEditor.LerpOp`, the `lerp` node)

Tail `Inherit;False;3;0;<A>;...;False;1;<B>;...;False;2;FLOAT;<alpha>;False;1;<out>;0`. Input ports:
`0`=A, `1`=B, `2`=Alpha. Output type follows A/B (use the `COLOR` variant for color blends). Chain two for a
3-stop gradient.

### FresnelNode (`AmplifyShaderEditor.FresnelNode`)

Tail `Inherit;True;Standard;WorldNormal;ViewDir;False;False;5;0;FLOAT3;..;False;4;FLOAT3;..;False;1;FLOAT;<bias>;False;2;FLOAT;<scale>;False;3;FLOAT;<power>;False;1;FLOAT;0`.
Formula `bias + scale*pow(1 - dot(N,V), power)`. **Input ports are remapped, not sequential:** `0`=World Normal,
`4`=View Dir, `1`=Bias, `2`=Scale, `3`=Power (wire power via `WireConnection;<id>;3;...`). ⚠️ `WorldNormal` mode
generates `WorldNormalVector(i,float3(0,0,1))`, needing `INTERNAL_DATA` in `Input` plus the shadow-caster
redefine block. **Simpler & avoids all that:** build Fresnel by hand from the tangent view dir —
`ViewDirInputsCoordNode(Tangent) → Normalize → Dot(normalMap) → Saturate → OneMinus → Power(_Power)`. Range is
exactly 0 (head-on) → 1 (grazing), and it picks up the normal map. Used by `Assets/Shader/ChameleonPaint.shader`.

### DotProductOpNode / NormalizeNode

Serialized with `FLOAT3` default ports but adapt to the connected type (feed `FLOAT2` → operate on `FLOAT2`).
Useful for a direction-controllable sweep: `dot(screenUV - 0.5, normalize(_Dir))`.

### TFHCRemapNode (Remap)

5 inputs `value;inMin;inMax;outMin;outMax`, output linear-remapped. **Bake constants into the unwired ports'
defaults** (ports 3/4 = outMin/outMax) so a single node = `lerp(outMin,outMax,value)` with only `value` wired.

### SimpleTimeNode + the fmod trick

SimpleTimeNode outputs `_Time.y * speed` (input port 0 default speed = `1`). So `SimpleTime → Divide(byInterval)
→ Fract` gives `frac(_Time.y / interval)`, a ramp repeating every `interval` seconds.
There is no FMod node here, but `fmod(t, cycle) == frac(t / cycle) * cycle`, buildable from Divide + Fract +
Multiply. For "play for D sec, wait, repeat": `cycle = D + delay`, `sweep = fmod(time,cycle) / D` (0..1 while
playing, `>1` while waiting → gate the effect off).

---

## Escape hatch: loops & raw HLSL

### CustomExpressionNode (`AmplifyShaderEditor.CustomExpressionNode`, under `Misc/`)

The graph has **no loop node** — a `for`/`while` can only live inside this node. It also covers any raw HLSL the
node set can't express.

- **Function vs inline (auto-detected):** if the code contains **`return`**, ASE switches the node to *function
  mode* — it emits a real HLSL function (inputs → arguments, output port type → return type) and calls it from the
  graph. Without `return`, the code is pasted inline as a single expression. So a loop body **must `return`** its result.
- **Ports:** starts with one input `In0` (FLOAT); you add inputs as needed (each becomes a function argument, in
  order). The single output port's type is user-set and becomes the return type. `void` mode exists for side-effect code.
- **Modes** (`CustomExpressionMode`): `Create` (default — inline/function as above), `Call` (call an existing
  function by name), `File` (pull code from a file). Default `Create` is what you want for an inline loop.
- **Hand-authoring is risky here.** No bundled example exists to clone, the multi-line `m_code` is serialized inside
  the single `Node;` line with newlines encoded as line-terminator tokens, and the input count is variable — wrong
  field count breaks the whole graph parse. **Preferred path: have the user paste the HLSL into a Custom Expression
  node in the ASE GUI.** If you must hand-write it, clone the `Node;…CustomExpressionNode,…` line from a shader that
  already has one, change only id/position/code/ports, and field-count-diff against the source line.
- **Equivalence note:** putting the loop here is what lets the *graph* own an N-tap loop instead of it living only in
  CG — it resolves the kind of divergence documented for `UIEdgeGlow.shader` (8-tap CG vs 4-tap graph).

> **⚠️ Performance — always report to the user when a loop/Custom Expression is added.** The body runs **per pixel,
> every iteration**. Texture samples inside the loop are bandwidth-bound and a dynamic `[loop]` can't be unrolled or
> cached. Keep the count a **small compile-time constant** (enables `[unroll]`); avoid loops in UI/sprite/mobile
> shaders with high overdraw; prefer separable/two-pass blurs, mip sampling, or precomputed lookups over brute-force
> kernels; profile on the target device, not the editor.

---

## Worked examples

### Surface → Emission: periodic "shine" sweep

CG:
```hlsl
half shinePhase = frac( _Time.y / _ShineInterval );        // 0->1 every _ShineInterval sec
half shineDist  = abs( i.uv_texcoord.x - shinePhase );     // sweep along U
half shineBand  = saturate( 1.0 - ( shineDist / _ShineWidth ) );
o.Emission = ( shineBand * _ShineColor ).rgb;
```
Graph: `TexCoord.U` and `Fract(SimpleTime / _ShineInterval)` → `Subtract` → `Abs` → `Divide(by _ShineWidth)` →
`OneMinus` → `Saturate` → `Multiply(by _ShineColor)` → StandardSurfaceOutput **Emission (port 2)**.
Full working pairing: `Assets/Shader/ShineObject.shader`.

### Surface → Albedo: view-angle "chameleon" color shift

CG:
```hlsl
float3 normalMap = UnpackNormal( tex2D( _BumpMap, uv_BumpMap ) );
o.Normal = normalMap;
float fresnel = pow( 1.0 - saturate( dot( normalMap, normalize( i.viewDir ) ) ), _FresnelPower ); // 0 face → 1 edge
float f2 = fresnel * 2.0;
float4 colA  = lerp( _ColorFace, _ColorMid,  saturate( f2 ) );        // first half of the sweep
float4 paint = lerp( colA,       _ColorEdge, saturate( f2 - 1.0 ) );  // second half → 3-stop gradient
o.Albedo = paint.rgb;            // with high Metallic, the metallic reflection takes the shifting color
```
Graph: `ViewDir(Tangent) → Normalize → Dot(normalMap) → Saturate → OneMinus → Power(_FresnelPower)` → `*2` →
two `Saturate`/`Subtract(1)` taps → two `LerpOp`s across 3 `ColorNode`s → StandardSurfaceOutput **Albedo
(port 0)**, with `_Metallic`/`_Smoothness` high. Full file: `Assets/Shader/ChameleonPaint.shader`.

### Template → fragment Color: UI sprite edge glow

Built on the **Legacy/Sprites-Default** template; master node is `TemplateMultiPassMasterNode` (id `27`), graph
output wired into its **Color port 0** (`WireConnection;27;0;81;0`). The graph samples the sprite alpha at the
center plus four axis-direction taps (`Vector2` `_Dir0..3` × `_GlowRadius`, added to the base UV, fed to four
`SamplerNode`s, alpha read from output port `4`), averages them, takes signed differences for outer/inner glow,
shapes with `Power(_GlowFalloff)`, scales by `_OuterGlow`/`_InnerGlow`/`_GlowIntensity`, multiplies by the HDR
`_GlowColor`, and adds onto the sprite color. Full file: `Assets/Shader/UIEdgeGlow.shader`.

> **⚠️ Live divergence to know about:** that shader's hand-written `frag` uses an **8-tap** ring blur (axis +
> diagonal) and writes alpha spill (`col.a += outer * ...`), while the **graph only encodes a 4-tap** blur. They
> are deliberately *not* identical. This is exactly the case SKILL.md's "keep CG and graph semantically
> equivalent" rule warns about: if the user opens this in ASE and presses Save, ASE regenerates the 4-tap version
> and the 8-tap quality + alpha spill are **lost**. When you intentionally let CG lead the graph, say so to the
> user so they don't re-save expecting parity.
