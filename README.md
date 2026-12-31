# Endministrator Unmasked

An [Endfield Mod Loader](https://github.com/Dr-hydra/Endfield-Mod-Loader) (EML) module for *Arknights: Endfield*. It hides the Endministrator's mask and gives the female Endministrator the unmasked head the game itself uses in story cutscenes.

- Download: [Nexus Mods](https://www.nexusmods.com/arknightendfield/mods/75)
- 中文说明在[下面](#管理员去面罩)。

## Features

- Hides the mask of both the female and the male Endministrator, in the field, in menus and in cutscenes.
- Swaps in the head the story uses when she takes the mask off, for the female Endministrator only: face, brows, eyeliner and lashes, irises, eye-white shading, hair and the bangs shadow. Body and outfit are untouched. The story bangs follow the head; the side and back hair keep the playable model's hair physics.
- Fixes her eyes in the squad screen. In the second squad position her idle animation turns three face-shape bones, and the skin around her eyes then covers them. The mask normally hides this; with the mask off it happens with either head. While the mask is hidden, the module puts those bones back in the squad screen.

Both options are on the module's page in EML and switch live in game. Turning the head swap on also turns mask hiding on; turning mask hiding off also turns the head swap off.

1.5.5 is tested in game on the CN client 1.7.2, built from the same source as a Better Endfield 3.5.4 module. EML's loader is derived from Better Endfield's and takes the same module packages; I have not run the module inside EML myself.

## How it works

- **Mask hiding** hooks the engine implementations of `Transform.SetParent` and `GameObject.SetActive`. When an Endministrator model is attached to its parent, the mask parts (`S_actor_endmin{f,m}_cloth_03/05`, every LOD) are switched off, and later `SetActive(true)` calls on them become `SetActive(false)`. Setting changes are applied on the main thread from a frame pump on `EventSystem.Update`.
- **Head swap** loads the game's own unmasked prefab, `chr_0003_endminfunmasked_postmodel`, from the installed game. Its face and hair meshes and materials are reused unchanged and bound to the playable skeleton through helper bones (local transform = playable bindpose × story bindpose⁻¹), so expressions and blinking still come from the playable model's facial animation. The story hair shares its bones with the playable hair except for three bangs chains; those are attached to the head bone the same way and have no physics of their own. Every part of the story head keeps `Head_Local` as its root bone: the shaders use the root bone's orientation for the shading on the face and the highlight on the hair.
- **Materials during effects**: the game keeps a record of each renderer's own materials and puts them back when an effect such as a teleport ends. The module writes the story materials into that record. Since 1.7.2 there are two of them (`sourceMaterials` and `sourceMaterialsWithPersistent`), and the game reads the second.
- **Squad screen eyes**: the squad screen plays `A_actor_endminf_uiteam_idle_01..04` on her menu model, one per squad position. `uiteam_idle_02` turns `head_dn_jnt`, `head_mid_jnt` and `head_up_jnt` by about 90° and the upper-eyelid controls `eye{Lf,Rt}upeyeControl_jnt` by 178° and 23°; the other clips keep these bones at rest. For a menu model in a squad slot, the module writes these five bones back to the pose recorded when the model was spawned, every frame after `Beyond.TailGameLoop.LateUpdate`, which runs after the animator. Her expression otherwise still comes from the animation.
- **Restoring**: switching an option or the module off puts back only what this module changed.
- **Crash guard**: before a head swap the module writes a marker file and removes it a few seconds after the new head has been drawn. If the game crashes in that window, the next launch only hides the mask. Turning the head swap off and on again retries it. The marker is in `%LOCALAPPDATA%\zhuran24.endmin-unmasked\`.

The source is `src/endmin_mask.c` (mask hiding, module entry points), `src/official_head.inl` (head swap) and `src/squad_eyes.inl` (squad screen eyes).

## Building

Requires clang, lld, wine (for its Windows headers and PE import libraries) and zip.

```bash
./build_eml.sh
```

The package is written to `dist-eml/endmin-unmasked-<version>.zip`: `module.json` at the root, the DLL in `native/windows-x64/`, the settings page in `ui/`. If wine's headers are not in `/usr/include/wine` or its PE import libraries are not in `/usr/lib/wine/x86_64-windows`, set `WINE_INCLUDE` and `WINE_PE_LIB`.

`build.sh` builds the same source as a Better Endfield 3.5.x built-in module (`local.endmin_mask`, configured through an INI section). It is used for development and is not released.

## Testing

`eml/test/run.sh` loads the DLL into a fake third-party host (`eml/test/fake_host.c`) in a throwaway wine prefix under Xvfb. It checks initialisation, configuration, status messages, shutdown and re-initialisation without the game. Run `./build_eml.sh` first; it also needs `xvfb-run`.

## License

AGPL-3.0-only, see [LICENSE](LICENSE). The headers in `third_party/eml-sdk/` are taken unchanged from Endfield Mod Loader, also AGPL-3.0-only ([NOTICE](third_party/eml-sdk/NOTICE.md)).

Written with AI assistance (Claude Code and Codex). The in-game results were checked by the author.

## Credits

- Hypergryph: the story head is the game's own official model from *Arknights: Endfield*. It is loaded from the installed game at runtime; no game assets are included here.
- Dr-hydra, for Better Endfield and Endfield Mod Loader, whose module interface this is built on.
- EFTool, whose HideEndminMask showed how to hide the mask.
- [VMCpp](https://github.com/VMCpp), who found, diagnosed and first fixed the wrong lash materials and face shadow on 1.7.2 ([#1](https://github.com/zhuran24/endmin-unmasked/pull/1)).

---

# 管理员去面罩

《明日方舟：终末地》的 [Endfield Mod Loader](https://github.com/Dr-hydra/Endfield-Mod-Loader)（EML）模块：隐藏管理员的面罩，女管理员另换上游戏自带的无面罩的头，也就是剧情里摘下面罩时用的模型。

下载：[N 网](https://www.nexusmods.com/arknightendfield/mods/75)

## 功能

- 隐藏管理员的面罩，男女管理员都适用，大世界、角色界面和剧情里都生效。
- 换上剧情里老管的头（只做了女管）：脸、眉毛、眼线睫毛、眼珠、眼白阴影、头发和刘海投影都换成剧情版的，身体和衣服不动。剧情版的刘海跟着头动，侧面和后面的头发照旧由可玩模型的头发物理带动。
- 修好编队界面里女管理员的眼睛：她站编队第 2 位时，待机动画会转动三根脸型骨，眼睛周围的皮肤跟着把眼睛盖住。平时有面罩挡着看不出来，摘了面罩换不换头都会这样。隐藏面罩时，模块在编队界面里把这几根骨摆回原位。

两个开关都在 EML 的模块页面里，改了在游戏里马上生效。打开换头会一并打开隐藏面罩，关掉隐藏面罩会一并关掉换头。

1.5.5 在国服 1.7.2 实测过，测的是同一份源码编成的 Better Endfield 3.5.4 模块。EML 的加载器就是从 Better Endfield 拆出来的，认同样的模块包；作者自己还没在 EML 里实际跑过。

## 原理

- **隐藏面罩**：挂 `Transform.SetParent` 和 `GameObject.SetActive` 的引擎实现。管理员模型挂到父节点上时，把面罩部件（`S_actor_endmin{f,m}_cloth_03/05`，各级 LOD）关掉；之后对它们的 `SetActive(true)` 一律改成 `SetActive(false)`。开关变化在主线程处理，挂在 `EventSystem.Update` 的帧泵上。
- **换头**：从装好的游戏里加载自带的无面罩预制体 `chr_0003_endminfunmasked_postmodel`，脸部和头发的网格、材质原样复用，用辅助骨（局部变换 = 可玩 bindpose × 剧情版 bindpose⁻¹）接到可玩骨架上，所以表情和眨眼仍由可玩模型的脸部动画带动。剧情版头发除了三串刘海骨都和可玩模型的头发共用骨骼；刘海骨同样挂在头骨下，没有自己的物理。剧情版头的每个部件都以 `Head_Local` 为根骨骼：着色器按根骨骼的朝向算脸上的阴影和头发的高光。
- **特效里的材质**：游戏给每个渲染器记着它原本的材质，传送这类特效结束时照着装回去，模块把剧情版的材质写进这份记录。1.7.2 起记录有两份（`sourceMaterials` 和 `sourceMaterialsWithPersistent`），游戏认后一份。
- **编队界面的眼睛**：编队界面按站位给她的界面模型放 `A_actor_endminf_uiteam_idle_01..04`。`uiteam_idle_02` 把 `head_dn_jnt`、`head_mid_jnt`、`head_up_jnt` 转了约 90°，上眼皮控制骨 `eye{Lf,Rt}upeyeControl_jnt` 转了 178° 和 23°；另外几段动画里这五根都在静止位置。对站在编队里的界面模型，模块每帧在 `Beyond.TailGameLoop.LateUpdate` 之后（动画已经写完骨），把这五根写回模型刚生成时记下的姿势；其余表情照旧跟动画走。
- **还原**：关掉开关或停用模块时，只把本模块改过的东西换回去。
- **崩溃保险**：换头前写一个标记文件，新头画出来几秒后删掉。游戏在这几秒里崩了的话，下次启动只隐藏面罩；把换头关掉再打开就会重试。标记文件在 `%LOCALAPPDATA%\zhuran24.endmin-unmasked\`。

源码是 `src/endmin_mask.c`（隐藏面罩、模块入口）、`src/official_head.inl`（换头）和 `src/squad_eyes.inl`（编队界面的眼睛）。

## 构建

需要 clang、lld、wine（用它带的 Windows 头文件和 PE 导入库）和 zip。

```bash
./build_eml.sh
```

包输出到 `dist-eml/endmin-unmasked-<版本>.zip`：根目录是 `module.json`，DLL 在 `native/windows-x64/`，设置页在 `ui/`。wine 的头文件不在 `/usr/include/wine`、PE 导入库不在 `/usr/lib/wine/x86_64-windows` 时，用 `WINE_INCLUDE`、`WINE_PE_LIB` 指定。

`build.sh` 把同一份源码编成 Better Endfield 3.5.x 的内置模块（`local.endmin_mask`，配置写在 INI 段里），开发时用，不发布。

## 测试

`eml/test/run.sh` 在一次性的 wine 前缀和 Xvfb 里，用假的第三方宿主（`eml/test/fake_host.c`）加载 DLL，不进游戏，测初始化、改配置、要状态、停用和重新初始化。先跑 `./build_eml.sh`，另外需要 `xvfb-run`。

## 许可

AGPL-3.0-only，见 [LICENSE](LICENSE)。`third_party/eml-sdk/` 里的头文件原样取自 Endfield Mod Loader，同样是 AGPL-3.0-only（[来源说明](third_party/eml-sdk/NOTICE.md)）。

代码和说明由 AI（Claude Code、Codex）协助编写，游戏里的效果由作者实测确认。

## 致谢

- 鹰角网络（Hypergryph）：剧情版的头是游戏自带的官方模型，运行时从装好的游戏里加载，本仓库不含任何游戏资源。
- Dr-hydra：Better Endfield 和 Endfield Mod Loader，这个模块用的就是它们的模块接口。
- EFTool：隐藏面罩的做法最早来自它的 HideEndminMask。
- [VMCpp](https://github.com/VMCpp)：发现、查明并最先修了 1.7.2 上睫毛材质和脸部阴影的问题（[#1](https://github.com/zhuran24/endmin-unmasked/pull/1)）。
