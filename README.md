# FigureCue Open Asset Pack

> 给绘画、建模与动作设计用的开源参考素材：有镜头感、像真人一样自然的姿势（白模、线稿、骨架），以及整套空衣服。CC BY 4.0，可商用，注明出处即可。**[中文介绍 →](README.zh-CN.md)**

Free reference assets for drawing, 3D modelling and motion design, from [FigureCue](https://figurecue.com): **poses** (mannequin, line art, skeleton) and **outfits** (complete garments, no body). Licensed under **CC BY 4.0**: use them commercially, modify and redistribute them, with credit to **FigureCue (https://figurecue.com)**.

![A pose on a staircase seen from above: mannequin, line art, skeleton and an example image made from it](assets/showcase/pose-1.webp)

*Each row: mannequin, line art and skeleton from the pack, then an example image generated from that pose. The example images only show what the poses can produce; they are not included in the pack.*

## Poses that look photographed, not posed

Most pose references are stiff: a figure standing square to the camera, arms out, at eye level. FigureCue poses are built the other way round, from how a person actually looks in a shot:

- **Camera sense.** Every pose has a real viewpoint: looking down a staircase, up at a reaching hand, a three-quarter turn, a close crop. Foreshortening and perspective are part of the reference, not something you have to invent.
- **Lifelike body language.** Weight on one leg, a shoulder dropped against a wall, a hand on a railing, a glance to the side. The small asymmetries that make a figure feel alive are kept.
- **Pose and camera angle as data.** Almost every pose is labelled with its camera view (front, three-quarter, side, high angle, low angle …), and many also with what the body is doing (hand in a pocket, staggered stance, looking at the camera …). The labels ship in the pack index, so you can filter for the shot you need in a spreadsheet, or on [figurecue.com](https://figurecue.com), where every pose has its own page.
- **Three matching versions.** Each pose comes as a clean mannequin render, a line art drawing and an OpenPose skeleton with keypoints, all aligned to the same frame, in female and/or male builds.

| | |
|---|---|
| ![Reaching toward the camera from a low angle](assets/showcase/pose-2.webp) | ![Leaning back against a railing, three-quarter view](assets/showcase/pose-3.webp) |
| Twisting reach toward the lens, low angle | Leaning against a railing, ankles crossed, three-quarter view |
| ![Seated with one hand braced behind, low angle](assets/showcase/pose-4.webp) | ![Leaning on a brick wall with one foot propped behind](assets/showcase/pose-5.webp) |
| Seated knee bend, one hand braced behind, low angle | Leaning on a wall, one foot propped behind, front view |

![Ballet balance on pointe with the knee raised](assets/showcase/pose-6.webp)

## Outfits

Complete outfits shown front-on with no body inside, the garments keeping the shape they have when worn: modern daily wear, formal wear, historical and folk dress, stage and fantasy costumes. Useful as clothing reference or as a starting point for character design.

![Six outfits: Chinese wedding dress, flamenco dress, satin ball gown, outdoor streetwear, Russian folk dress, fantasy armour dress](assets/showcase/outfits.webp)

## Download

Get the pack from [Releases](../../releases). Each release is one ZIP named by its release date (for example `v2026.11.29`), identical to the Open Asset Pack offered on the FigureCue website.

```text
pack/
├── poses/<id>/      one folder per pose
├── outfits/<id>/    one folder per outfit
├── index.csv        every file, one row each (for spreadsheets)
├── index.json       the same index (for scripts)
├── README.md  LICENSE  ATTRIBUTION.md  CHANGELOG.md
```

- **Poses** `poses/<id>/<id>-<type>-<gender>-<framing>`: type is `mannequin`, `lineart` or `skeleton`; gender is `female` or `male`; framing is `original` or `centered`. Mannequin and line art come as WebP and JPG. Skeletons come as a `.webp` image plus `.keypoints.json` (OpenPose BODY_18 layout, image pixel coordinates).
- **Outfits** `outfits/<id>/<id>-1` and, for some outfits, `<id>-2`, each as JPG and WebP, 2:3.

### Finding what you need

The folders are flat by id, so use the index to search by content. Open `index.csv` in any spreadsheet app and filter the columns, for example category `sitting`, camera view `Low-angle view`, gender `female`, type `lineart`; the `path` column tells you where the file is in the pack. Every row also links to its page on the website (`detail_url`).

| Column | Meaning |
|---|---|
| `path`, `id` | file location in the pack; the id is the same as on the website |
| `title_zh`, `title_en` | short title in Chinese and English |
| `family`, `subfamily` | category and subcategory |
| `action_ids`, `action_zh`, `action_en` | poses only: what the body is doing; several values separated by `;` (arrays in `index.json`), blank if not labelled |
| `camera_view_ids`, `camera_view_zh`, `camera_view_en` | poses only: camera view, same format |
| `gender`, `type`, `framing` | poses only: build, version, framing |
| `width`, `height`, `format` | image size and format |
| `sha256` | checksum to confirm a file is complete and unchanged |
| `detail_url` | the pose's or outfit's page on figurecue.com |

`index.json` holds the same rows for scripts and tools.

## Good to know

- All images are AI-generated and checked one by one by a person.
- Some outfits are lingerie or swimwear; mind the context you use them in.
- Historical, folk and stage outfits are drawing references and interpretations. They may differ from the historical record and are not a basis for serious historical or folklore research.

## License and credit

[CC BY 4.0](LICENSE). When you share or publish work that uses these assets, credit FigureCue with the address and the license, and say if you changed the material, for example:

> Assets from FigureCue (https://figurecue.com), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

Full requirements: [ATTRIBUTION.md](ATTRIBUTION.md).
