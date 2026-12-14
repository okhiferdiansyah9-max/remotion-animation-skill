# TRUE 3D ANIMATION SPECIALIST

Use this guide when a shot requires real 3D geometry, not merely a 3D-looking CSS effect.

## 1. CHOOSE THE RIGHT PIPELINE

- Use Remotion + React/SVG/CSS for 2D and lightweight 2.5D.
- Use Three.js / React Three Fiber (R3F) for real-time 3D geometry, materials, lighting, and cameras.
- Use Blender or another 3D content-creation tool when modeling, UVs, rigging, sculpting, or complex animation authoring is needed.
- Use a pre-rendered image/video sequence when it is more reliable than a complex real-time scene, while preserving timeline synchronization.

Do not describe CSS transforms or SVG shapes as fully modeled 3D geometry.

## 2. 3D ASSET SPECIFICATION

For each model record: asset ID, purpose, source, file format, scale/unit convention, origin/pivot, orientation, materials, texture dependencies, rig type, animation clips, polygon/texture budget, license/permission, and fallback asset. Prefer well-organized GLB assets for runtime delivery when suitable. Keep external textures and animation dependencies accounted for.

## 3. CHARACTER PIPELINE

Define a model sheet and identity lock before animation: silhouette, head/body proportions, face, colors, clothing, accessories, material response, rig controls, and approved expression range. Use a reusable rig and named animation clips where available. Do not alter identity to solve a shot problem; adjust pose, camera, lighting, or staging instead.

## 4. R3F SCENE STRUCTURE

Separate scene responsibilities into reusable components: scene root, camera, lights, environment, character/model, props, animation controller, and overlays. Keep 3D state deterministic from the current Remotion frame. Avoid relying on uncontrolled real-time simulation or wall-clock time. For physics-like motion, calculate or pre-bake deterministic values.

Before writing code, inspect the project's installed package versions and the current Remotion/R3F documentation. Do not invent APIs or dependency versions. Keep the Remotion composition responsible for duration, FPS, sequencing, audio, and final output; the 3D scene is one visual layer in that composition.

## 5. CAMERA, LIGHT, MATERIAL

Use a deliberate camera lens/field-of-view feel, subject distance, focus target, and movement path. Establish key, fill, and rim/environment lighting. Choose physically plausible or intentionally stylized materials consistently. Avoid excessive bloom, reflections, depth-of-field, and particles that obscure the subject or increase render cost.

## 6. PERFORMANCE AND RENDER SAFETY

- Reuse geometry and materials where possible.
- Keep texture sizes and polygon counts appropriate to shot importance.
- Avoid unnecessary per-frame allocations.
- Use deterministic animation keyed to frame/time derived from Remotion.
- Test a short representative frame range before rendering the full project.
- Verify fonts, textures, model files, and other assets are available to the render process.
- If real-time 3D rendering is too slow or unstable, simplify, pre-render, or split the shot.

## 7. DELIVERY CHECKLIST

State whether the result is 2.5D or true 3D; list model/texture/audio dependencies; identify required packages; document how to run/render; note any external Blender work; and report which checks were actually performed.
