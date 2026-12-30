# HD2 骨骼物理

[下载最新版](https://github.com/CChusky/hd2-native-physics-releases/releases/latest) · [English](README.md)

《绝地潜兵 2》原生骨骼物理插件，**Blender 4.x 和 5.x 共用一个安装包**。可以建链调参、预览运动、逐帧诊断跳变，并把自定义骨骼和物理状态机写进 HD2SDK-CommunityEdition 的 ActivePatch。

- **个人使用免费。** 用插件制作并发布自己的 HD2 Mod 明确允许，不需要额外许可。
- **不需要赞助。** 下载与许可见下。
- 源码在私有仓库；本仓库是官方产品页与发行中心。

![插件面板](screenshots/panel.png)

## 功能

- **原生管线**：`Weight`（半径）、`Param 3`（阻尼）、`Param 4`（回正）、`Param 5`（限角）、
  `Param 6`（外场）、`Mode 0..3`、`RagdollKey`。
- **诊断**：逐帧轨迹、跳变检测、触限统计、穿模试算与偏转建议（保留原摆幅）。
- **导出**：自定义骨骼 + 紧凑物理状态机写入 SDKCE ActivePatch，含网格/UV/材质处理与按部件精简。
- **双语界面**：一份构建同时支持中文与英文，跟随 Blender 界面语言。
- **教程**：中英各 16 页手册 + 4 分 42 秒操作课。

## 截图

| | |
| --- | --- |
| ![同一横杆两条挂带](screenshots/scene-01.png) | ![整链调参](screenshots/scene-02.png) |
| ![诊断](screenshots/scene-03.png) | ![面板](screenshots/panel.png) |

## 游戏内效果

用本插件制作物理的角色，实机截图由作者提供。

| | |
| --- | --- |
| ![角色界面](screenshots/game-01.jpg) | ![狼形角色](screenshots/game-02.jpg) |
| ![街上的龙形角色](screenshots/game-03.jpg) | ![车站旁的龙形角色](screenshots/game-04.jpg) |

[`gameplay.mp4`](gameplay.mp4) —— 37 秒实机录像。

## 演示

[`trailer.mp4`](trailer.mp4) —— 60 秒，英文界面与字幕。完整 4 分 42 秒版本随私有项目分发。

## 教程

- 手册：[中文](https://github.com/CChusky/hd2-native-physics-releases/releases/download/v0.4.0/HD2_Handbook_ZH.pdf) · [English](https://github.com/CChusky/hd2-native-physics-releases/releases/download/v0.4.0/HD2_Handbook_EN.pdf)
- 完整教程包：[中文 v0.4.0](https://github.com/CChusky/hd2-native-physics-releases/releases/download/v0.4.0/HD2_Tutorial_ZH_v0.4.0.zip) · [English v0.4.0](https://github.com/CChusky/hd2-native-physics-releases/releases/download/v0.4.0/HD2_Tutorial_EN_v0.4.0.zip)

每个包内含 16 页手册（PDF + 离线 HTML）、4 分 42 秒配音操作课、两份练习工程。两份是同一模型的两个阶段：起步文件 4 根物理骨，完成版 8 根，手册第 14 页要用完成版。教程包**不含插件本体**，插件请从上面的下载入口获取。教程录制于 0.3.0 界面，0.4.0 无行为变更。

## 下载

在[最新发行页](https://github.com/CChusky/hd2-native-physics-releases/releases/latest)的 Assets 区域选择以 **hd2_native_physics** 开头的 ZIP，保留压缩状态。

发布页会展示个人使用许可；下载即表示接受。

## 编辑动画后再次保存物理

[0.4.14](https://github.com/CChusky/hd2-native-physics-releases/releases/tag/v0.4.14) · 在 SDKCE 保存动画后，重新选择网格，运行「检查部件并读取状态」，再保存物理。请保持原始归档已加载。若导出骨架保留原骨顺序且仅在末尾增加骨骼，插件会保留原有 BlendMask 权重，将新增骨骼的权重设为零。

如果 SDKCE 按骨架引用的较短骨表保存了动画，插件会先核对原档引用、骨名、哈希和顺序，再补上缺少的初始变换。已保存的关键帧会保留，骨数已匹配的动画保持原样。无法核实映射时仍会阻止写入。相关报错和检查报告现已跟随 Blender 界面语言。

## SDKCE 保存 Unit 后检查部件

[0.4.13](https://github.com/CChusky/hd2-native-physics-releases/releases/tag/v0.4.13) 中，保存 Unit 后重新选择网格，点击「检查部件并读取状态」。独立骨架模式下，报告中带 **[SDK]** 的部件使用已保存的绑定表和当前 Blender 权重。「按部件精简」沿挂接节点父链找骨骼，逐条核对真实蒙皮骨，无法确认依赖时保留全量。

未保存的 Unit、已有骨架或状态机引用、交换 ID、自动填充 LOD 和模板编辑仍做完整检查。按住 Shift 点击可强制完整预演。正式写入仍会重建网格，在更新补丁前核对最终激活清单。

## 安装

1. 打开「编辑 → 偏好设置 → 插件」。Blender 4.0–4.1 点「安装」，4.2 及以后从右上角下拉菜单选「从磁盘安装」，选择插件 ZIP。
2. 启用 **HD2 Bone Physics**。
3. 3D 视图按 N，切到 **HD2 Physics** 面板。

0.4.5 修正了蒙皮网格导出时重复应用节点变换造成的拉伸。受影响的网格需要从原场景重新导出，升级插件不会改写已有补丁。本版导出与安装测试使用 Blender 4.3.0 和 SDKCE 3.12.1。

0.4.4 已在 Windows x64 上测试 Blender 4.0.2、4.1.1、4.2.0、4.3.0、4.4.3、4.5.0、5.0.0、5.1.0、5.2.0 和 5.3.0。

建链和预览可独立使用。补丁读写需要 HD2SDK-CommunityEdition。搭配 SDKCE 3.12.1 制作补丁时推荐 **Blender 4.5 LTS 或 5.2**。该版 SDK 在 5.3 隐藏自己的操作面板，在 5.1 提示性能下降。

## 0.4.6 至 0.4.10 更新日志

**0.4.10 已包含 0.4.5 之后的全部改动。** 直接安装最新版并重启 Blender 即可。升级本身不会改写工程里的骨骼设置。

- **0.4.10 · 修复 Tab 切换崩溃**。物理预览播放时，移动骨骼再按 Tab 退出编辑模式，旧版可能访问已失效的骨骼。新版从当前骨架读取骨骼，编辑后重建静置矩阵缓存。原生解算器和重力参数保持不变。
- **0.4.9 · 播放中显示限角**。「显示限角范围」在播放和暂停时都生效，移除了冲突的「播放时隐藏」。勾选「仅选中骨」即可单独查看正在调节的骨链。
- **0.4.8 · 自然下垂**。根据蒙皮权重和骨骼在链中的位置调整朝向，提供轻微、适中、明显三档。建议先用「适中」观察下垂与回摆。再次应用「将选中骨的局部 +X 指向地面」会覆盖下垂朝向。
- **0.4.7 · 保护子骨旋转点**。调整朝向时保留父级和子骨旋转点。仅当连接会带动子骨移动时解除连接，保留父子关系。应用前清理预览残留旋转。
- **0.4.6 · 物理骨朝向工具**。支持一键将选中物理骨的局部 +X 指向世界下方（−Z）。面板分开显示批量操作、单骨微调和整链调整。

## 更新

已有 0.4.3 或更新版本时，点侧栏底部的「检查更新」，从顶部提示安装后重启 Blender。更早的版本需手动安装一次。Blender 4.0–4.1 仅支持手动检查。4.2 及以后需开启「允许在线访问」，插件偏好设置中可关闭启动检查，或开启「自动安装已验证的更新」。

中文界面优先尝试 gh-proxy.com，其他语言优先尝试 GitHub。首选线路失败时切换到另一条。两站可见公开发行请求和访问者的 IP 地址，插件不会上传工程数据。安装前必须从 GitHub 官方取得 SHA-256 校验值。无法验证时可从官方发行页手动下载。旧版备份保存在 Blender 用户目录的 `scripts/hd2_physics_backups` 下。

## 署名（可选）

署名欢迎，但从不强制——许可没有这项要求。愿意标注时可以用这个格式：

**使用工具**
- HD2 Native Physics — 作者：CChusky
- 项目主页：https://github.com/CChusky/hd2-native-physics-releases

## 支持这个项目

两项都完全自愿，是否赞助都不影响使用。

- ⭐ **给仓库点星** —— 让更多 mod 作者找到这个项目。
- ☕ **赞助开发** —— 中文用户走[爱发电](https://ifdian.net/a/CCHusky_6023)，英文用户走
  [Ko-fi](https://ko-fi.com/cchusky7680)。

## 常见问题

**真的免费吗？** 是，个人使用免费，不需要赞助。

**能用它发布自己做的 Mod 吗？** 可以。你的作品（模型、骨骼、物理参数、patch）归你，不需要许可。

**可以再分发插件吗？** 不可以。再分发、重新打包、发布修改版都需要书面许可。

**包含游戏数据吗？** 不包含。构建已排除游戏派生骨表，并附带生成器，可用你自己的游戏数据本地生成。

## 许可

- 插件本体：[个人使用许可 v1.2](PERSONAL_USE_LICENSE.md)
- 本仓库内容（文字、截图、短片）：[CC BY-NC 4.0](SHOWCASE_CONTENT_LICENSE.md)
- [版权](COPYRIGHT.md) · [第三方声明](THIRD_PARTY_NOTICES.md) · [许可摘要](LICENSE.md)

0.3.0 版本保留其历史 CC BY-NC 4.0 授权，未被重新授权。
