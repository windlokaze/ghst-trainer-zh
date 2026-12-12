# GHST Trainer 简体中文版（非官方汉化）

> **非官方作品。** 本仓库只是社区修改器 [GHST Trainer](https://github.com/ghstace/ghst-trainer) 的简体中文界面本地化，
> 与原作者 **ghstace**、与 Rockstar Games / Take-Two Interactive 均无任何关联，也不是他们的产品。
> 上游以 **GPL-3.0-or-later** 授权，因此本仓库的修改与补丁同样以 GPL-3.0-or-later 发布（见 [LICENSE](LICENSE)）。

Unofficial Simplified Chinese localisation of GHST Trainer (GPL-3.0-or-later). It changes only the menu text and the
font handling; no feature logic is modified. Not affiliated with the upstream author or with any game publisher.
Single-player use only.

---

## 这是什么

GHST Trainer 是给《GTA VI》民间运行器（VIctory / Darner / LARP 等）使用的单机修改器。它的界面原本是纯英文，
上游没有提供任何语言开关（源码里没有 `lang` / `locale` / 翻译文件的痕迹）。

本仓库提供**补丁形式**的中文界面：把你的官方源码打上补丁后自行编译，即可得到中文菜单。

- 基线版本：**GHST Trainer v0.5.2**（官方 tag）
- 改动位置：仅 `crates/leonida-menu/`（菜单渲染层）
- 翻译条目：**387 条**，覆盖十个标签页的每一个行名与其帮助说明
- 菜单键仍是 **F4**，快捷键仍可写在 `ghst-trainer.ini` 里

![中文菜单离线渲染效果](assets/zh-menu-offline-render.png)

（上图是把菜单离线渲染成图片的效果，不是游戏画面，不含任何游戏资源。）

---

## 版权与合规说明

| 项目 | 处理方式 |
|---|---|
| 许可证 | 上游为 `GPL-3.0-or-later`；本仓库的修改同样以 GPL-3.0-or-later 发布，[LICENSE](LICENSE) 收录许可证全文（未修改） |
| 署名 | 明确标注上游仓库与作者；上游自身对 Mandy / VIper / ViceHook / gta6master / NativeDB 的署名链保留在其仓库的 `NOTICE.md`、`THIRD_PARTY.md` 中 |
| 修改声明 | 遵循上游惯例，每个被改动的文件顶部都加了 `Modified 2026-12-13 for the Simplified Chinese localisation:` 说明，写明改了什么 |
| 完整对应源码 | 补丁本身即完整改动；配合官方 tag 源码即为可复现的对应源码，无需依赖任何私有文件 |
| 游戏内容 | **本仓库不含任何游戏文件**：没有可执行文件、DLL、贴图、模型、音频、原生函数表、存档或游戏截图 |
| 个人信息 | 二进制已扫描确认不含编译机路径与用户名（构建时使用 `--remap-path-prefix`） |

**如果你只想用而不想发布**：直接下载 `bin/ghst-trainer.dll` 也可以，它由上述公开源码编译而来。
从安全角度更推荐自行编译——注入型 DLL 常被杀毒软件误报，自己编译的二进制来源可查。

---

## 改了什么（以及没改什么）

### 改动（4 个文件 + 1 个新增文件）

| 文件 | 改动 |
|---|---|
| `crates/leonida-menu/src/zh.rs` | **新增**：英文界面文字 → 中文的对照表（387 条，按字节序排列，二分查找），以及 `tr()` 与 `chars()` |
| `crates/leonida-menu/src/font.rs` | `Atlas` 增加 `extra` 字段承载中文字形；`glyph()` 先查 ASCII、再查中文；测宽时先过 `zh::tr()`，保证宽度与绘制一致 |
| `crates/leonida-menu/src/gdi.rs` | 把单字符轮廓查询抽成 `raster()`；新增 `cjk()` / `made_cjk()`，用系统中文字体光栅化所需字形 |
| `crates/leonida-menu/src/paint.rs` | `Canvas::text()` 绘制前先过 `zh::tr()`；新增可在 `GHST_ZH_PNG` 下输出 PNG 的测试 |
| `crates/leonida-menu/src/lib.rs` | 注册 `pub mod zh;` |

### 明确没有改

- 任何游戏逻辑、内存写入、钩子、存档读写、联网行为
- 条目 id、`ghst-trainer.ini` 的键与值、日志内容：仍是英文
- 载具 / 武器 / 角色模型名称：保留游戏原名（**所以搜索框里要输入英文**）
- 运行时拼接出来的少部分提示语仍是英文

### 中文字体是怎么来的

上游不附带任何字体，字形在运行时由 GDI 从系统字体取（`CreateFontW` + `GetGlyphOutlineW`）。
原版字库只有 ASCII 32–126，其余一律画成 `?`。补丁增加了按顺序尝试的中文字体：

```
Microsoft YaHei UI → Microsoft YaHei → DengXian → SimHei → SimSun
```

Windows 10 / 11 一般自带其中至少一种。全部取不到时，菜单退回原行为（中文显示为 `?`），不会崩溃。

---

## 构建方法

前置：Rust 工具链（`rustup`，含 `x86_64-pc-windows-msvc` 目标）与 Visual Studio 2022 生成工具（C++ 工作负载 + Windows SDK）。

```bat
git clone --branch v0.5.2 https://github.com/ghstace/ghst-trainer.git
cd ghst-trainer
git apply patch\ghst-trainer-0.5.2-zh.patch
cargo build --release
```

产物为 `target\release\ghst_trainer.dll`，使用时改名为 `ghst-trainer.dll`。

> 建议加上 `--remap-path-prefix` 以免二进制里带上你的本机路径：
> `set CARGO_BUILD_RUSTFLAGS=--remap-path-prefix=%CD%=ghst-trainer-0.5.2`

验证过的环境：Rust 1.98.1（MSVC 宿主）、`cargo build --release` 无错误无警告，
`cargo test --release` 全部通过（含上游原有测试）。

## 安装方法（LARP）

把 DLL 放进与 `series-x.cmd` 同级的 `mods` 目录：

```
<Larp 目录>\mods\ghst-trainer.dll
```

LARP 启动时会自动加载 `mods` 里的 `.dll` / `.asi`。确认加载成功可以看两处日志：

- LARP 的 `logs\play.log.err`：`mod loaded mod_name=ghst-trainer`
- `mods\ghst-trainer.log`：首行 `ghst-trainer 0.5.2 loaded from ...`，并有 `init: ready`

**同一个 `mods` 目录里不要放两份 `ghst-trainer.dll`**（备份请放到 `mods` 之外）。

## 卸载 / 回到英文原版

1. 关闭游戏。
2. 删除 `mods\ghst-trainer.dll`（连 `ghst-trainer.ini`、`ghst-trainer.log` 一起删即为完全卸载）。
3. 想要回英文界面：把上游 Releases 页的官方 `ghst-trainer.dll` 放进 `mods` 即可。
   官方 v0.5.2 的 `ghst-trainer.dll` SHA-256：

   ```
   52693dfcfc5ad6f20c357f32b59b4020ff29f9c08773e33dbef830406aa58bb6
   ```

## 本仓库提供的二进制

`bin/ghst-trainer.dll`（v0.5.2 + 本汉化补丁，MSVC 构建）

```
size   = 1,229,824 bytes
sha256 = 0d6068525c1e3ee15ec6e29456bff65f096afb2ceba981fc2891468b10b6f2e8
```

---

## 使用须知

- **仅单机。** 上游明确为单人用途，不联网；请勿在任何线上模式使用修改器。
- **一次只用一个修改器。** 不要与 ViceHook / ViceMenu、gta6master、Leila 的菜单同时运行，它们会互相抢状态。
- **加钱功能默认开启且会改存档**：上游 v0.5.0 起 `Money (ONLINE/RISKY)` 默认为开。建议在自己的 `ghst-trainer.ini` 里写：

  ```ini
  [risky]
  money = no
  ```

  用之前请备份存档。
- 修改器会写游戏进程内存，杀毒软件可能报毒；从源码自行编译最稳妥。
- 本仓库**不提供**游戏本体、运行器或任何游戏文件，也不对使用后果负责（与上游一样，按“原样”提供，无任何担保）。

## 上游与致谢

- 修改器本体：**ghstace / ghst-trainer** — <https://github.com/ghstace/ghst-trainer>（GPL-3.0-or-later）
- 上游自身的署名与第三方来源链（菜单与游戏操作的原始实现来自 ProjectLeonida/mandy（NotRexed）、viper-community/viper、
  0x000NULL/vicehook、oakboat/gta6master 等，NativeDB 数据为 CC BY 4.0）请见上游仓库的
  [`NOTICE.md`](https://github.com/ghstace/ghst-trainer/blob/master/NOTICE.md) 与
  [`THIRD_PARTY.md`](https://github.com/ghstace/ghst-trainer/blob/master/THIRD_PARTY.md)。
- 翻译：本仓库维护者。（如你希望把它作为上游的多语言支持，欢迎参考 `zh.rs` 的表结构，也欢迎向上游提 i18n。）

## 许可

Copyright (C) 2026 本汉化的修改部分
Copyright (C) 2026 ghstace 及其贡献者（上游代码）

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public
License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later
version. See [LICENSE](LICENSE).
