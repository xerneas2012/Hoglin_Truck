# Hoglin Truck — Blender source handoff

This guide makes the existing source file and three presentation renders easier to review and hand off. It does not claim that the scene has been independently opened or technically audited.

## Repository inventory

| Path | Role |
|---|---|
| `hoglintruck.blend` | Primary editable Blender project |
| `renders/front_view.png` | Front presentation reference |
| `renders/side_view.png` | Side presentation reference |
| `renders/rear_view.png` | Rear presentation reference |

The project README lists Blender **4.x**. The exact minor version used to author the file, and compatibility with other versions, have not been independently verified.

## Safe review workflow

1. Download the source file and keep an untouched backup.
2. Open a working copy in Blender 4.x. Record the exact Blender version used for review.
3. Note any warnings or missing linked resources before making changes.
4. Use the Outliner to review the scene hierarchy and identify the main vehicle objects.
5. Inspect the model in Solid and Material Preview. Use Rendered view only after checking that required lights and resources are available.
6. Compare the scene against the existing front, side, and rear renders. Treat those renders as visual references, not proof that every scene element is configured correctly.
7. Before editing or exporting, review object transforms, origins, normals, modifiers, material assignments, UVs, camera framing, and output resolution.
8. If the scene depends on external textures or other files, identify those dependencies and pack or document them before handing the project to another machine.
9. Save changes to a new working file. Keep the original repository source unchanged until the revised file has been reviewed.

## Review checklist

- [ ] Source file opens without a blocking error.
- [ ] Blender version used for review is recorded.
- [ ] No missing external files or linked libraries remain unexplained.
- [ ] Main scene objects and collection names are understandable.
- [ ] Model transforms, origins, and normals have been reviewed.
- [ ] Modifiers and material assignments have been reviewed.
- [ ] UVs and texture dependencies have been reviewed where applicable.
- [ ] Front, side, and rear views are consistent with the committed renders.
- [ ] A fresh preview render has been produced after any geometry or material changes.
- [ ] The reviewed working file is saved separately from the original.

## Handoff record

| Field | Value |
|---|---|
| Blender version | [record exact version] |
| Review date | [record date] |
| Reviewer | [record reviewer] |
| Missing resources | Pass / Fail / Not applicable |
| Scene review | Pass / Fail / Incomplete |
| Preview render review | Pass / Fail / Incomplete |
| Working file | [record filename or commit] |
| Notes | [record outstanding issues] |

## Current limitations

The repository currently provides one editable `.blend` file and three static renders. It does not currently document animation, rigging, a game-engine export, texture dependencies, or a tested export pipeline. Do not assume those deliverables exist until they have been inspected and added.
