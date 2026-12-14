# CHARACTER AND OBJECT INTERACTION

Plan interactions as readable cause-and-effect actions.

## 1. ACTION BREAKDOWN

For each interaction specify actor, target object/character, starting pose, intention, contact point, action path, reaction, ending pose, and continuity state.

## 2. STAGING

Keep hands/props visible when the action matters. Use clear anticipation, contact, follow-through, and recovery. Confirm object scale, grip point, orientation, and screen position.

## 3. 2D IMPLEMENTATION

Use reusable pose states and layered limbs/props. Avoid impossible intersections and maintain consistent line weight and perspective.

## 4. 3D IMPLEMENTATION

Use actual rig controls and object transforms available in the project. Use constraints/physics only if supported and deterministic. For complex contact, prefer authored keyframes or pre-baked animation over unstable live simulation.

## 5. CONTINUITY

Track whether an object is held, placed, opened, consumed, damaged, or moved. The next shot must inherit the correct state unless a deliberate cut/time jump is established.
