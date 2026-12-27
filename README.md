# MHGU_WORLD_RISE_STYLES_YUZU_COMPAT_v1.0.0

**MHGU 世界风格 + 崛起风格 太刀共存整合包**（yuzu 1734 / Forge 2.0.0 / MHGU 1.4.0）

世界风格和崛起风格现在同时出现在同一个「更改风格・狩技」列表中，可以分别选择、装备并保存，不再互相覆盖。

## 下载

前往本仓库的 [Releases](../../releases/latest) 下载：

- **[MHGU_WORLD_RISE_STYLES_YUZU_COMPAT_v1.0.0.zip](../../releases/latest)**（完整整合包）
- `MHGU_WORLD_RISE_STYLES_YUZU_COMPAT_v1.0.0.zip.sha256`（校验值）

整合包 SHA-256：

```text
05FAA21E8B1D6A7FEFA910E2558081A3C34372796179C03899ACF379EF3FF71A
```

> 这是**完整整合包**，不是单独补丁：已经包含世界风格 v1.3、崛起风格 v1.40.0 的完整 NRO 和 ARC 资源，以及新增的 `zz_style_bank.nro`。不需要也不能同时启用原来的单体世界风格/单体崛起风格包。

## 包含内容

- 世界风格太刀 v1.3（幼刀CDD / CDD0321；上游作者 坏実 / Akumi-xu）的 yuzu/Forge 兼容版，使用独立风格标签。
- 崛起风格太刀 v1.40.0-Recomp（Akumi-xu）的完整资源与兼容补丁版 NRO。
- `zz_style_bank.nro`：按当前选择的风格切换共享动作槽和 HDP 命中表。
- 合并后的太刀动作库（玩家 `w07`、武器 `wg07_*`）。
- 中文 UI 字体助手 `forge_cjk_font.nro`。
- 完整中文说明和上游许可证/署名。

## 安装

1. 完全退出 yuzu，备份存档。
2. 将 `MHGU_WORLD_RISE_STYLES` 文件夹解压到：

   ```text
   %APPDATA%\yuzu\load\0100770008DD8000\
   ```

   确认插件路径：

   ```text
   ...\MHGU_WORLD_RISE_STYLES\romfs\nativeNX\plugins\mhw_ls_rebuild.nro
   ...\MHGU_WORLD_RISE_STYLES\romfs\nativeNX\plugins\rise_ls_rebuild.nro
   ...\MHGU_WORLD_RISE_STYLES\romfs\nativeNX\plugins\zz_style_bank.nro
   ```

3. 在 yuzu 附加项中：
   - **启用** `MHGU_WORLD_RISE_STYLES`；
   - **关闭**单体 `MHGU_WORLD_STYLE`；
   - **关闭**单体 `MHRS-Style-Long-Sword-v1.40.0-Recomp-Full`；
   - **关闭**旧的实验组合包；
   - 可继续启用 Free Transmog；
   - 建议关闭 GU-Training（见下方已知问题）。
4. 不要重命名三个风格 NRO。加载顺序必须为 **世界 → 崛起 → zz_style_bank**。
5. 启动游戏，装备太刀，打开道具箱的「更改风格・狩技」：
   - 第 7 行（row 6）：世界风格
   - 第 8 行（row 7）：崛起风格

   当前选中的风格显示 E 标记，两行均可选择/装备。

## 存档标签

- 世界风格：`WORLD_TAG = 0x5755`，套装标记 `0x58`
  - 分裂控制：`0x5753`（选中）/ `0x5754`（未选中）
- 崛起风格：`WORLD_TAG = 0x574c`，套装标记 `0x57`

旧共享标签存档升级后，如果世界风格被识别为崛起，请在风格列表中重新选择一次「世界风格」并保存。

## 运行时说明与已知限制

- `zz_style_bank.nro` 是必需助手。它会在切换风格时替换玩家动作表中 67 个世界/崛起内容不同的共享槽位，并切换 HDP 命中表（世界 139 行 / 崛起 155 行）。
- 武器动作库已合并世界/崛起专属槽位（`wg07_*`）。
- **HTS 判定盒组表**最终共用崛起版 16 组表。运行期切换 HTS 会导致世界风格完全无伤害，因此最终版只切换 HDP；实测世界/崛起均能正常命中和造成伤害。与单装世界风格相比，少数判定盒几何可能有差异。
- **GU-Training 交互**：同时启用 GU-Training 时，全新启动 yuzu 且初始为世界风格，刀/刀鞘模型在收刀时会抽搐；单世界风格 + GU-Training 也能复现。切一次风格（世界 → 崛起 → 世界）可恢复；关闭 GU-Training 后正常。建议使用本包时先关闭 GU-Training。
- 测试范围：yuzu 1734 / Forge 2.0.0 / MHGU 1.4.0 / Windows；未测试实机、联机、水战、其他武器和 Android。

## 相关兼容补丁

- Free Transmog（自由幻化）的 yuzu/Forge 兼容补丁：
  [Code-Icey/Free-Transmog-for-switch](https://github.com/Code-Icey/Free-Transmog-for-switch)

## 署名与许可证

- 世界风格太刀：上游原作 坏実 / Akumi-xu；后续维护与二次开发 幼刀CDD / CDD0321  
  <https://github.com/CDD0321/MHGU-WORLD-STYLE-LONG-SWORD>
- 崛起风格太刀：Akumi-xu  
  <https://github.com/Akumi-xu/MHRS-Style-Long-Sword-for-MHGU-Recomp>
- 本共存整合与运行时助手：Code-Icey
- 许可证：MulanPSL-2.0（见 `LICENSE`、`NOTICE-WorldStyle.md`、`NOTICE-RiseStyle.md`）
- 游戏及其素材权利归 CAPCOM 或相应权利人所有。本仓库不包含游戏本体、存档或 Forge 本体。
