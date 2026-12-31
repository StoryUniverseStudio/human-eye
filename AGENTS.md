# Human eye: notes for AI agents

An adjustable human eye for Blender, with a real iris and cornea, and the line of tears along the lower lid. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Human eye.blend` | The node group `Human eye` |
| `Tear line.blend` | The node group `Tear line` |
| `asset.json` | The version, every setting with its limits, and what it needs |

## Use it from Python

Run this from the repository folder.

```python
import bpy

def load(path, *names):   # links node groups, objects or materials by name
    with bpy.data.libraries.load(path, link=True, relative=False) as (src, dst):
        for kind, name in names: setattr(dst, kind, [name])
    return [getattr(dst, kind)[0] for kind, name in names]

def put(obj, group, **settings):   # adds the group as a modifier and changes settings
    mod = obj.modifiers.new(group.name, "NODES"); mod.node_group = group
    ids = {s.name: s.identifier for s in group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
    for name, value in settings.items(): getattr(mod.properties.inputs, ids[name.replace("_", " ")]).value = value
    return mod

group, = load("Human eye.blend", ("node_groups", "Human eye"))
obj = bpy.data.objects.new("Eye", bpy.data.meshes.new("Eye")); bpy.context.scene.collection.objects.link(obj)
put(obj, group, Pupil=0.005)
```

## What to rely on

- **Origin:** the middle of the eyeball. It looks along -Y.
- **Materials:** `Sclera`, `Cornea`, `Iris` and `Pupil material`. They are empty until you fill them.
- **The lids of Human body** fit this shape when both have the same Diameter, Cornea width and Cornea bulge.
- **Tear line** goes on an empty mesh, with its Body set to the Human body object.

## Change it

The script is `human-eye/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), and `human/README.md` there says what it needs. Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Keep setting, attribute and material names the same, because [Human head](https://github.com/StoryUniverseStudio/human-head) depends on them. Common eyes are `presets` in `asset.json`.
