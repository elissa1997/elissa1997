[![elissa1997 · 池塘边](assets/pond.svg)](https://tool.makedream.site/pond)

## 技术栈

<picture>
  <source media="(max-width: 960px) and (prefers-color-scheme: dark)" srcset="assets/stack/dark-compact.svg">
  <source media="(max-width: 960px)" srcset="assets/stack/light-compact.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack/dark.svg">
  <img width="100%" src="assets/stack/light.svg" alt="JavaScript、TypeScript、Vue.js、Vite、Three.js、WebGPU、Rust、Tauri、Java、Node.js、Prisma、SQLite">
</picture>

[个人主页](https://www.makedream.site/)　·　[博客](https://blog.makedream.site/)　·　[公开项目提交记录 ↗](https://github.com/search?q=author%3Aelissa1997+user%3Aelissa1997+is%3Apublic+-repo%3Aelissa1997%2Felissa1997+sort%3Acommitter-date-desc&type=commits)

<a href="https://github.com/search?q=author%3Aelissa1997+user%3Aelissa1997+is%3Apublic+-repo%3Aelissa1997%2Felissa1997+sort%3Acommitter-date-desc&amp;type=commits">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=elissa1997&amp;days=31&amp;bg_color=101e32&amp;color=a7bed3&amp;line=64d2cd&amp;point=ffc482&amp;area_color=4dc8c0&amp;area=true&amp;hide_border=true&amp;hide_title=true&amp;height=228&amp;radius=14">
    <img width="100%" alt="近 31 天的 GitHub 贡献趋势，点击查看公开项目的提交记录" src="https://github-readme-activity-graph.vercel.app/graph?username=elissa1997&amp;days=31&amp;bg_color=f1f7fb&amp;color=465f78&amp;line=147e88&amp;point=b15d29&amp;area_color=32b4ae&amp;area=true&amp;hide_border=true&amp;hide_title=true&amp;height=228&amp;radius=14">
  </picture>
</a>

## 项目仓库

### <img src="assets/projecthub.svg" width="28" height="28" align="absmiddle" alt=""> [ProjectHub](https://github.com/elissa1997/ProjectHub) · 离线项目管理

在同一窗口查看多个 Git 和 SVN 仓库的改动，从看板上的任务卡片直接打开关联的本地设计稿和文档。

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

自动炮塔和双联高炮可装在 Minecraft 方块的任意一面。转轴、碰撞箱和瞄准方向共用一套[坐标变换](https://github.com/elissa1997/MC_Turrets_Mod/blob/main/src/main/java/site/makedream/creativeturrets/turret/control/MountFrame.java)。

`Java` `Fabric`　[下载模组](https://github.com/elissa1997/MC_Turrets_Mod/releases/latest)

<details>
<summary>双联高炮的实时音效合成</summary>

双联高炮每 54.5 毫秒开火一次，而 Minecraft 默认每 50 毫秒更新一次。如果音效跟着游戏刻走，连射时偶尔会多停一拍。

[GdfAudioStream](https://github.com/elissa1997/MC_Turrets_Mod/blob/main/src/client/java/site/makedream/creativeturrets/client/audio/GdfAudioStream.java) 在 44.1 kHz 的音频流里按采样点安排每一声炮响，实时合成左右炮管交替开火的声音和回声。

</details>

### 其他仓库

| 仓库 | 内容 |
| --- | --- |
| [tool_tdesign_next](https://github.com/elissa1997/tool_tdesign_next) | [池塘边](https://tool.makedream.site/pond) · [水动力实验室](https://tool.makedream.site/shallow-water) |
| [blog_tdesign_next](https://github.com/elissa1997/blog_tdesign_next) | [博客界面](https://blog.makedream.site/) · Vue 3 + TDesign |
| [blog_expressjs_backend](https://github.com/elissa1997/blog_expressjs_backend) | 博客 API · Express + Prisma |
| [mcp_fund](https://github.com/elissa1997/mcp_fund) | 基金净值与指数行情查询 |
| [data-structure](https://github.com/elissa1997/data-structure) | 数据结构的 C 语言实现 |
| [Pi-web](https://github.com/elissa1997/Pi-web) | 树莓派 GPIO 网页控制 |

[全部仓库 ↗](https://github.com/elissa1997?tab=repositories)
