---
title: Dive for an Egg Asset Pipeline
date: 2026-12-19
tags: [project, dive-for-an-egg, 3d, blender, animation, low-poly]
status: untested
---

# Dive for an Egg Asset Pipeline

How to make every fish, weapon, pet and wall piece for [[Dive for an Egg Game Design]] as small low-poly meshes generated from Blender scripts, so an AI agent can produce dozens of assets from a few lines of parameters instead of hand-describing each model. The rule is: **one parametric script per asset family, mesh output, palette texture, and animation done by bones in code where possible.** The script below has not been run (no Blender was available when it was written), so the note stays `untested`.

## Rules that save effort and tokens

- **Meshes, not Parts.** Each fish, pet or weapon is one MeshPart exported as GLB. Never build creatures from many Parts ([[Voxel and Brainrot Model Style]]).
- **One script, many assets.** A fish is a list of numbers (length, body height, tail size, fin count, palette). The agent edits a row in a table, not a model description.
- **Low poly but high quality.** 150–600 triangles per fish, 1,000–3,000 per weapon, flat shading, crisp silhouettes, under the 20,000 tri limit. "Highest quality" here means clean topology, consistent palette and good silhouettes, not more triangles.
- **Mutations are colours.** Gold, Diamond, Rainbow and Glowing swap `Color`/`Material` or a `SurfaceAppearance` on the same mesh and add particles. Never export a mesh per mutation.
- **Animate in code, not clips, for fish.** A 4-bone spine animated with a sine wave on each client gives a swim cycle with no animation assets and no replication cost. Only player actions (spear jab, harpoon fire, catch pose) are real Animation clips ([[Animation Implementation in Luau]]).
- **Unit scale:** 1 Blender metre = 1 stud. Import 3D with metre units ([[Modeling for Roblox]]).

## Asset families

| Family | Script parameters | Rig | Animation |
|---|---|---|---|
| Fish (about 40 species) | length, height, width, tail size, dorsal fin on/off, palette | 4-bone spine | Sine swim on client |
| Pets (about 20) | Same as fish or blob body + eyes | 2–4 bones | Idle bob in code |
| Weapons (9) | shaft length, tip type, gun body boxes | None | Handled by the player's tool animation |
| Wall holes and rocks | radius, depth, rim segments | None | Static; rim glow is a Neon ring |
| Eggs (7) | height, pattern stripe colours | None | Wobble tween in code |

## Example: parametric fish script (Blender 4.x/5.x, untested)

Run headless: `blender -b -P make_fish.py -- Clownfin FF8A3D 3 out/Clownfin.glb`.

```python
# make_fish.py: low-poly flat-shaded fish with a 4-bone spine, exported as GLB.
import bpy, sys, math

name, hexcol, length, out = sys.argv[sys.argv.index("--") + 1:][:4]
L = float(length)

def lin(c):  # sRGB hex channel -> linear, so the colour matches in Roblox
    c /= 255
    return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4

bpy.ops.wm.read_factory_settings(use_empty=True)

# Body: 8x5 UV sphere stretched along X (nose at +X)
bpy.ops.mesh.primitive_uv_sphere_add(segments=8, ring_count=5, radius=0.5)
body = bpy.context.object
body.scale = (L, L * 0.22, L * 0.34)
bpy.ops.object.transform_apply(scale=True)

# Tail: 3-sided cone, tip into the body, flattened sideways
bpy.ops.mesh.primitive_cone_add(vertices=3, radius1=L * 0.28, depth=L * 0.32,
                                location=(-L * 0.6, 0, 0), rotation=(0, math.pi / 2, 0))
tail = bpy.context.object
bpy.ops.object.transform_apply(rotation=True)
tail.scale = (1, 0.12, 1)
bpy.ops.object.transform_apply(scale=True)

# Dorsal fin: small flattened cone on top
bpy.ops.mesh.primitive_cone_add(vertices=3, radius1=L * 0.12, depth=L * 0.14,
                                location=(0, 0, L * 0.2))
fin = bpy.context.object
fin.scale = (1.6, 0.12, 1)
bpy.ops.object.transform_apply(scale=True)

for o in (tail, fin):
    o.select_set(True)
bpy.context.view_layer.objects.active = body
body.select_set(True)
bpy.ops.object.join()
fish = bpy.context.object
fish.name = name
for p in fish.data.polygons:
    p.use_smooth = False  # flat shading only

mat = bpy.data.materials.new(name + "_Mat")
mat.use_nodes = True
rgb = [lin(int(hexcol[i:i + 2], 16)) for i in (0, 2, 4)]
mat.node_tree.nodes["Principled BSDF"].inputs["Base Color"].default_value = (*rgb, 1)
fish.data.materials.append(mat)

# Armature: 4 bones from nose (+X) to tail (-X)
bpy.ops.object.armature_add(enter_editmode=True, location=(0, 0, 0))
arm = bpy.context.object
eb = arm.data.edit_bones
eb.remove(eb[0])
xs = [L * 0.5, L * 0.15, -L * 0.2, -L * 0.5, -L * 0.78]
prev = None
for i in range(4):
    b = eb.new(f"Spine{i}")
    b.head, b.tail = (xs[i], 0, 0), (xs[i + 1], 0, 0)
    b.parent, b.use_connect = prev, prev is not None
    prev = b
bpy.ops.object.mode_set(mode="OBJECT")

bpy.ops.object.select_all(action="DESELECT")
fish.select_set(True)
arm.select_set(True)
bpy.context.view_layer.objects.active = arm
bpy.ops.object.parent_set(type="ARMATURE_AUTO")

bpy.ops.export_scene.gltf(filepath=out, export_format="GLB", export_yup=True,
                          export_animations=False, export_apply=True)
print(name, len(fish.data.polygons), "faces ->", out)
```

Batch: keep a `fish.csv` (name, hex, length, stage, rarity) and loop the command over it. The agent changes the CSV, not the script.

## Swim animation in code (client, untested)

The fish rig imports as a MeshPart with `Bone` children named `Spine0`–`Spine3`. Each client wiggles them; the server only moves the fish's root.

```lua
--!strict
local RunService = game:GetService("RunService")
local CollectionService = game:GetService("CollectionService")

local AMP, SPEED, PHASE = math.rad(14), 8, 0.9

RunService.RenderStepped:Connect(function()
	local t = os.clock()
	for _, fish in CollectionService:GetTagged("Fish") do
		for i = 1, 3 do -- Spine0 (head) stays still
			local bone = fish:FindFirstChild("Spine" .. i, true)
			if bone and bone:IsA("Bone") then
				local yaw = AMP * (i / 3) * math.sin(t * SPEED - i * PHASE)
				bone.Transform = CFrame.Angles(0, yaw, 0)
			end
		end
	end
end)
```

Cache the bone list per fish when it is tagged (instead of `FindFirstChild` each frame) and skip fish more than 80 studs from the camera before shipping ([[Code Performance and Optimization]]). The bone axis for yaw depends on how Import 3D orients the rig; check one fish in Studio and swap the angle axis if it bends up and down instead of side to side.

## Checks before batch export

1. Import one fish with Import 3D, confirm scale, colour hex and that the four bones appear.
2. Run the swim code and confirm the bend axis.
3. Confirm triangle count in the Import 3D summary.
4. Only then export the whole CSV.

## References

- [General specifications](https://create.roblox.com/docs/en-us/art/modeling/specifications) — official doc · mesh triangle limit and import rules
- Vault notes: [[Voxel and Brainrot Model Style]] · [[Blender and Other Animation Tools]] · [[Modeling for Roblox]] · [[Characters Pets and Creatures]] · [[Animation Implementation in Luau]]

Links: [[Dive for an Egg MOC]] · [[00 Home]]
