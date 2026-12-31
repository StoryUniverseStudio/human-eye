# Human eye

An adjustable human eye for Blender, with a real iris and cornea, and the line of tears along the lower lid.

![A brown eye and a blue eye](images/preview.jpg)

- **A clear cornea** that stands out over a real, sunken iris
- **Adjustable:** size, cornea and pupil
- **A tear line** for the lower lid, in a second file
- **CC0:** free for anything, with no credit needed

## How to use it

Append the **Human eye** object from `Human eye.blend`. It looks along -Y. The materials are separate: use [Eye materials](https://github.com/StoryUniverseStudio/eye-materials). `Tear line.blend` holds the thin line of water along the lower lid. Its Body setting needs a [Human body](https://github.com/StoryUniverseStudio/human-body).

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), which puts them all together.

## Settings of Human eye

| Setting | What it does | Range |
|---|---|---|
| Diameter | About 24 mm for an adult and 21 mm at age 2 | 14 to 28 mm |
| Cornea width |  | 9 to 14 mm |
| Cornea bulge | How far it stands out beyond the round of the eye | 0.5 to 2 mm |
| Pupil |  | 1.5 to 8 mm |
| Segments | At most 48 at Standard and 20 at Background | 16 to 512 |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |

**Material slots:** Sclera, Cornea, Iris, Pupil material.

## Settings of Tear line

| Setting | What it does | Range |
|---|---|---|
| Body | The Human body to sit on |  |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |
| Width |  | 0.2 to 2 mm |

**Material slots:** Water.

## Common eyes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "adult-eye:Hero"
```

They have plain colours. The real ones are in [Eye materials](https://github.com/StoryUniverseStudio/eye-materials).

| Name | Settings |
|---|---|
| Adult eye | The starting values |
| Newborn eye | Diameter 17 mm, Cornea width 10 mm |
| Wide pupil | Pupil 7 mm |
| Small pupil | Pupil 2 mm |

## Limits

- Turn the eye by turning its object.

## Where it comes from

It was made from general knowledge of the human eye: about 24 mm across, with a cornea about 11.7 mm wide.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.2.0:** adds common eyes under `presets`, and lists Pupil as a setting that moves. The material slots start with plain colours instead of empty. The shape and settings are the same. The script that makes it is now in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring)
- **1.1.0:** Diameter now goes down to 14 mm, for children
- **1.0.0:** first version
