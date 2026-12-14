# HYBRID 2D + 3D PIPELINE

Use this guide for the selected `reference_hybrid` production standard. Hybrid means choosing the most effective medium per shot, not forcing every element into 3D.

## 1. SUPPORTED COMBINATIONS

- 2D character composited into a 3D environment.
- 3D character with 2D typography, diagrams, and HUD graphics.
- 2D infographic overlays on 3D scientific or historical scenes.
- Fully 3D establishing/action shots mixed with 2D explanatory shots.
- 2.5D parallax inserts for low-cost transitions or archival-style graphics.

## 2. STYLE BIBLE

Define a shared palette, contrast range, line/edge treatment, material roughness, shadow softness, world scale, camera language, and motion timing. Specify how 2D characters sit in the 3D world: camera-facing billboard, fixed plane, or perspective-aware placement. Define contact shadows/occlusion rules so characters do not appear to float. Match color temperature and exposure across layers.

## 3. SHOT-BY-SHOT MEDIUM SELECTION

For every shot state:
- Primary medium: 2D, 2.5D, true 3D, or live/pre-rendered footage.
- Why this medium is best for the story.
- What is rendered in Remotion and what comes from an external asset.
- Layer order, camera relationship, lighting match, and shadow/occlusion plan.
- Expected render cost and fallback method.

Do not use 3D merely for decoration. Use it when depth, spatial movement, object interaction, or cinematic staging adds value.

## 4. COMPOSITING CONTINUITY

Keep screen direction, horizon, scale, color, shadows, and camera movement coherent across cuts. If a 2D character moves through a 3D set, maintain consistent ground contact, perspective, and occlusion. Use masks/depth passes only when the workflow supports them; otherwise stage the scene to avoid impossible intersections.

## 5. REMOTION IMPLEMENTATION

Treat each shot as a reusable component or pre-rendered asset. Remotion controls shot timing, transitions, typography, captions, narration, and sound. R3F renders actual 3D scenes where required. Do not assume separate renderers automatically share camera, lighting, or depth; explicitly design the compositing boundary.

## 6. FALLBACKS

If real-time 3D is unavailable or too expensive, simplify geometry, use a still with camera movement, pre-render the shot, or switch to 2D/2.5D while preserving the visual intent. Tell the user when a fallback changes the original target.
