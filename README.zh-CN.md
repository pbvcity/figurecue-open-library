# FigureCue 开源素材包

[English](README.md) · 中文

给绘画、建模与动作设计用的开源参考素材，来自 [FigureCue](https://figurecue.com)：**姿势**（白模、线稿、骨架）与**服装**（整套空衣服，不含人体）。以 **CC BY 4.0** 授权：可商用、可修改、可再分发，分享或发布时注明出处 **FigureCue（https://figurecue.com）** 即可。

![俯拍楼梯上的姿势：白模、线稿、骨架，以及据此生成的示例图](assets/showcase/pose-1.webp)

*每一排依次是包里的白模、线稿、骨架，最后一张是用这个姿势生成的示例图。示例图只用来展示生图效果，不包含在素材包里。*

## 像拍出来的姿势，而不是摆出来的

常见的姿势参考往往很僵硬：人正对镜头站着，平视，手脚摆开。FigureCue 的姿势反过来，从一个人在画面里真实的样子出发：

- **有镜头感。** 每个姿势都有真实的机位：俯看楼梯、仰看伸过来的手、四分之三侧身、近景裁切。透视和缩短本身就是参考的一部分，不用自己去编。
- **有真人感。** 重心落在一条腿上，肩膀靠着墙，手搭在栏杆上，眼神瞥向一侧。让人物显得鲜活的那些不对称都保留着。
- **姿势和角度是数据。** 几乎每个姿势都标注了机位（正面、四分之三侧面、侧面、俯拍、仰拍……），不少姿势还标注了身体在做什么（手插兜、前后脚站位、注视镜头……）。这些标注就写在包里的索引表中，用表格筛选就能找到想要的画面；也可以在 [figurecue.com](https://figurecue.com) 上筛选，每个姿势都有自己的页面。
- **三个版本一一对应。** 每个姿势有干净的白模渲染、线稿和 OpenPose 骨架（含关键点），三者画面对齐，提供女性和/或男性体型。

| | |
|---|---|
| ![仰拍向镜头伸手](assets/showcase/pose-2.webp) | ![四分之三侧面背靠栏杆](assets/showcase/pose-3.webp) |
| 转身向镜头伸指，仰拍 | 背靠栏杆交踝，四分之三侧面 |
| ![仰拍单手后撑坐姿](assets/showcase/pose-4.webp) | ![靠砖墙屈膝后踩](assets/showcase/pose-5.webp) |
| 单手后撑屈膝坐，仰拍 | 靠墙屈膝后踩，正面 |

![提膝踮足平衡](assets/showcase/pose-6.webp)

## 服装

整套服装正面展示，不含人体，衣服保持被穿着时的立体形态：现代日常、正装礼服、历史与民族服饰、舞台与幻想服装。可以当服装参考，也可以作为角色设计的起点。

![六套服装：中式婚服、弗拉明戈裙、缎面礼服、户外街头装、俄罗斯民族服装、幻想铠甲裙](assets/showcase/outfits.webp)

## 下载

在 [Releases](../../releases) 下载。每个版本是一个 ZIP，版本号为发行日期（如 `v2026.11.29`），内容与 FigureCue 网站「开源素材包」页提供的完全相同。

```text
开源素材包/
├── poses/<编号>/      每个姿势一个文件夹
├── outfits/<编号>/    每套服装一个文件夹
├── index.csv          逐文件索引（表格用）
├── index.json         同一份索引（程序用）
├── README.md  LICENSE  ATTRIBUTION.md  CHANGELOG.md
```

- **姿势** `poses/<编号>/<编号>-<图种>-<性别>-<构图>`：图种为 `mannequin` 白模、`lineart` 线稿、`skeleton` 骨架；性别为 `female`、`male`；构图为 `original` 原构图、`centered` 居中。白模与线稿各有 WebP 与 JPG；骨架成对提供 `.webp` 图和 `.keypoints.json`（OpenPose BODY_18 布局，坐标为图片像素）。
- **服装** `outfits/<编号>/<编号>-1`，部分服装另有 `<编号>-2`，各有 JPG 与 WebP 两种格式，比例 2:3。

### 怎么找到想要的素材

文件夹按编号平铺，按内容找要靠索引表。用任意表格软件打开 `index.csv`，按列筛选，例如大类 `sitting`、机位「仰拍」、性别 `female`、图种 `lineart`，`path` 列就是文件在包里的位置。每一行都有网站详情页链接（`detail_url`）。

| 列 | 含义 |
|---|---|
| `path`、`id` | 文件在包里的位置；编号与网站一致 |
| `title_zh`、`title_en` | 中英文短标题 |
| `family`、`subfamily` | 大类、小类 |
| `action_ids`、`action_zh`、`action_en` | 仅姿势：身体在做什么；多个值用 `;` 分隔（`index.json` 里为数组），未标注的留空 |
| `camera_view_ids`、`camera_view_zh`、`camera_view_en` | 仅姿势：机位，格式同上 |
| `gender`、`type`、`framing` | 仅姿势：性别、图种、构图 |
| `width`、`height`、`format` | 图片尺寸与格式 |
| `sha256` | 校验值，用来确认文件完整、没被改过 |
| `detail_url` | 该姿势或服装在 figurecue.com 上的详情页 |

`index.json` 内容相同，供脚本和工具使用。

## 需要知道的

- 全部图片由 AI 生成，并经人工逐一审核。
- 部分服装属于内衣、泳装等类别，使用时请注意场合。
- 历史、民族、舞台服装为绘画参考与演绎用途，可能与史实有出入，不是严肃历史或民俗研究的依据。

## 授权与署名

[CC BY 4.0](LICENSE)。分享或发布使用了本素材的作品时，注明出处、网址和授权，做了修改的请说明已修改，例如：

> 素材来自 FigureCue（https://figurecue.com），以 CC BY 4.0 授权（https://creativecommons.org/licenses/by/4.0/）。

完整要求见 [ATTRIBUTION.md](ATTRIBUTION.md)。
