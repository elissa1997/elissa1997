[![elissa1997 · 池塘边](assets/pond.svg)](https://tool.makedream.site/pond)

## 近期发布

### <img src="assets/projecthub.svg" width="28" height="28" align="absmiddle" alt=""> [ProjectHub](https://github.com/elissa1997/ProjectHub) · 离线项目管理

在同一窗口查看多个 Git 和 SVN 仓库的改动。任务卡片可以关联本地文件，点一下就能打开对应的设计稿或文档。

`Tauri 2` `Vue 3` `Rust` `SQLite`　[下载](https://github.com/elissa1997/ProjectHub/releases/latest)

<details>
<summary>仓库视图与文件同步</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elissa1997/ProjectHub/main/docs/screenshots/code-dark.png">
  <img alt="ProjectHub 的多仓库视图" src="https://raw.githubusercontent.com/elissa1997/ProjectHub/main/docs/screenshots/code-light.png">
</picture>

文件保留在原目录，SQLite 保存任务、标签和文件备注。用资源管理器改动文件时，Rust 端的[目录监听器](https://github.com/elissa1997/ProjectHub/blob/main/src-tauri/src/services/watcher.rs)会合并短时间内的重复事件，再通知界面刷新。

</details>

### <img src="assets/turrets.svg" width="28" height="28" align="absmiddle" alt=""> [MC_Turrets_Mod](https://github.com/elissa1997/MC_Turrets_Mod) · 炮塔模组

为 Minecraft 创造模式加入自动炮塔和可手动操控的双联高炮。两种炮塔都能装在方块的任意一面，转轴、碰撞箱和瞄准方向共用一套[坐标变换](https://github.com/elissa1997/MC_Turrets_Mod/blob/main/src/main/java/site/makedream/creativeturrets/turret/control/MountFrame.java)。

`Java` `Fabric`　[下载](https://github.com/elissa1997/MC_Turrets_Mod/releases/latest)

<details>
<summary>双联高炮的实时音效合成</summary>

双联高炮每 54.5 毫秒开火一次，而 Minecraft 默认每 50 毫秒更新一次。如果音效跟着游戏刻走，连射时偶尔会多停一拍。

[GdfAudioStream](https://github.com/elissa1997/MC_Turrets_Mod/blob/main/src/client/java/site/makedream/creativeturrets/client/audio/GdfAudioStream.java) 在 44.1 kHz 的音频流里按采样点安排每一声炮响，实时合成左右炮管交替开火的声音和回声。

</details>

## 水面模拟

**[池塘边](https://tool.makedream.site/pond)**　`Three.js` `WebGL`<br>
拨动水面时，波纹会推着纸船漂移。着色器根据水面的坡度和曲率，实时改变池底光斑的形状和亮度。

**[水动力实验室](https://tool.makedream.site/shallow-water)**　`WebGPU`<br>
在 128 × 128 的网格上求解浅水方程。水面材质直接读取 GPU 计算的水深和流速，细波沿局部水流方向移动。

> [!TIP]
> 在水动力实验室选择「斜坡岩石」，把显示模式切到「流速」。按 <kbd>Enter</kbd> 造波，就能看到水流在岩石两侧分开。

[水面模拟源码](https://github.com/elissa1997/tool_tdesign_next)　·　[MakeDream 博客](https://blog.makedream.site/)　·　[Fund Market MCP](https://github.com/elissa1997/mcp_fund)
