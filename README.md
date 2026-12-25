<div align="center">
  <img src="assets/icon128.png" width="96" alt="紫灵起始页图标" />
  <h1>紫灵 · 起始页</h1>
  <p>紫灵的浏览器起始页：搜索聚合、自由首页组件、快捷启动、英语打字与小游戏。</p>
  <p>作者：ziling（<a href="https://github.com/zilingdev">GitHub @zilingdev</a>）</p>
  <p>
    <img src="https://img.shields.io/badge/version-0.2.0-7c5cff?style=flat-square" alt="version" />
    <img src="https://img.shields.io/badge/platform-Chrome%20%7C%20Edge%20%7C%20Firefox-2ea44f?style=flat-square" alt="platform" />
    <img src="https://img.shields.io/badge/license-Proprietary-red?style=flat-square" alt="license" />
  </p>
</div>

![紫灵起始页预览](assets/preview.png)

> 本仓库只发布编译后的浏览器扩展安装包，**不包含源代码**。项目为专有软件，版权归作者 ziling（GitHub：[@zilingdev](https://github.com/zilingdev)）所有，详见 [LICENSE](LICENSE)。

## 下载安装

当前版本 **v0.2.0**，适用于 Chrome、Edge 与 Firefox（Firefox 需 142 及以上版本）。Safari 需要 Apple 开发者签名，暂不提供。

| 浏览器 | 安装包 | 安装方式 |
| --- | --- | --- |
| Chrome | [ziling-start-chrome-0.2.0.zip](https://github.com/zilingdev/ziling-start-releases/releases/latest/download/ziling-start-chrome-0.2.0.zip) | 解压后通过「加载已解压的扩展程序」安装 |
| Edge | [ziling-start-edge-0.2.0.zip](https://github.com/zilingdev/ziling-start-releases/releases/latest/download/ziling-start-edge-0.2.0.zip) | 解压后通过「加载解压缩的扩展」安装 |
| Firefox | [ziling-start-firefox-0.2.0.xpi](https://github.com/zilingdev/ziling-start-releases/releases/latest/download/ziling-start-firefox-0.2.0.xpi) | 临时加载，或关闭签名检查后长期安装 |

### Chrome

1. 下载 `ziling-start-chrome-0.2.0.zip` 并解压到一个固定目录（安装后不要删除或移动该目录）。
2. 在地址栏打开 `chrome://extensions/`。
3. 打开右上角的「开发者模式」。
4. 点击「加载已解压的扩展程序」，选择刚刚解压出的目录。
5. 新建标签页即可使用。若希望新标签页由紫灵起始页接管，可在 Chrome 设置 → 外观中确认已启用扩展的新标签页。

> 更新时，用新版文件覆盖同一目录中的内容，再回到扩展页点击刷新按钮。请保持目录不变，以免浏览器本地数据丢失。

### Edge

1. 下载 `ziling-start-edge-0.2.0.zip` 并解压到一个固定目录，安装后不要删除或移动该目录。
2. 在地址栏打开 `edge://extensions/`。
3. 打开左侧的「开发人员模式」。
4. 点击「加载解压缩的扩展」，选择解压出的目录。
5. 新建标签页即可使用。若仍显示 Edge 默认新标签页，可在扩展详情中开启新标签页接管，或检查 Edge 新标签页设置。

> 更新方式与 Chrome 相同：覆盖同一目录后点击扩展页的刷新按钮。请保持目录不变，以保留本地数据。

### Firefox

**方式一：临时加载（适用于标准版、Beta 等所有版本）**

1. 在地址栏打开 `about:debugging#/runtime/this-firefox`。
2. 点击「临时载入附加组件…」，选择下载的 `ziling-start-firefox-0.2.0.xpi`；若无法识别 `.xpi`，可将其解压后选择其中的 `manifest.json`。
3. 新标签页即可生效。此方式在 Firefox 重启后失效，需要重新临时载入。

**方式二：长期安装（仅适用于 Firefox ESR / 开发者版 / Nightly / Unbranded 版本）**

1. 在地址栏打开 `about:config`，接受风险提示后搜索 `xpinstall.signatures.required`，将其设为 `false`。
2. 打开 `about:addons`，点击右上角齿轮图标，选择「从文件安装附加组件…」，选中 `ziling-start-firefox-0.2.0.xpi`。
3. 重启 Firefox 后扩展仍会保留。

> 标准版与 Beta 版 Firefox 不允许长期安装未签名扩展，这是 Mozilla 的平台限制；请使用方式一临时加载，或换用 ESR / 开发者版 / Nightly。
>
> Firefox 安装后若搜索联想没有出现，请到 `about:addons` → 紫灵起始页 → 权限，允许访问 `api.bing.com` 与 `suggestion.baidu.com`。

### 更新与数据

- **Chrome / Edge**：用新版安装包内容覆盖原解压目录，再在扩展管理页点击刷新。
- **Firefox**：临时加载的扩展在重启后需重新载入新版；长期安装的版本可在 `about:addons` 中移除后安装新版。
- 捷径、便笺、倒数日、偏好设置、英语打字练习进度与小游戏最高分等数据保存在浏览器本地（localStorage / IndexedDB），自定义壁纸仅存于本机，不会上传服务器。可在「偏好设置 → 数据管理」中导出备份（小游戏与英语打字记录不随配置导出）。
- 本扩展不接入自建在线更新服务器；可在「偏好设置 → 关于与更新」中手动检查更新，或开启启动时自动检查（默认开启，每天最多检查一次，仅向 GitHub 请求公开的最新 Release 信息；GitHub API 限流或不可用时回退读取发布仓库 README 中的当前版本号）。发现新版本时可直接前往对应 Release 下载，也可前往 [最新 Release](https://github.com/zilingdev/ziling-start-releases/releases/latest) 手动下载；历史版本可在 [Releases](https://github.com/zilingdev/ziling-start-releases/releases) 页面查看。

## 功能简介

- **搜索聚合**：支持 Bing、百度、Google、DuckDuckGo、B 站、知乎、GitHub、淘宝、小红书等引擎，支持搜索联想、直接输入网址访问、计算器与翻译等结果。
- **首页自由网格与组件市场**：首页为响应式自由网格画布，组件支持拖动、0.5–4 格缩放、自动让位、同尺寸叠放与自动轮换、点击放大与隐藏 / 恢复，不同屏幕宽度独立记忆布局；组件市场集中管理时钟、搜索、一言、天气、日历、3D 月相、便笺、倒数日、英语打字、恐龙快跑与宇宙战机共 11 个组件。天气支持 IP 定位或手动选择城市、当前详细指标与未来 7 天预报；日历支持今日 / 周 / 月 / 年视图、农历、节气、节日、法定假日与调休；3D 月相使用 WebGL 实时渲染真实月面与天平动，可切换「仅显示月球」。
- **紫府与 Dock**：多级收纳夹、自定义图标与文字图标，默认预置「凡修小栈」与「实用工具」两个收纳夹，「实用工具」内含 DeepSeek、豆包、Kimi、DeepL 翻译、百度网盘、QQ 邮箱、高德地图、铁路 12306、淘宝、京东、网易云音乐与微信读书 12 个常用捷径；紫府支持搜索、分页、混合拖拽排序与拖拽归类；Dock 与紫府相互独立，默认不预置「实用工具」，可手动添加 / 移除捷径与收纳夹，支持液态玻璃、iOS 玻璃、清透玻璃与经典四种质感、放大动效与添加按钮显隐。
- **便笺与倒数日**：置顶卡片、拖拽排序、Markdown 风格手札；倒数日支持细节视图与近 12 周倒数热力图。
- **小游戏**：恐龙快跑与宇宙战机两款 Canvas 小游戏，支持键盘、鼠标 / 触屏与标准手柄（含震动反馈），可分别启用或叠放在同一槽位。
- **英语打字**：原生离线组件，内置 Word Atlas 词库（7,206 词）与 8 类考试、CEFR 六级、19 个主题分类，支持看词跟打 / 默写、英美音朗读、合成音效、艾宾浩斯记忆曲线复习、WPM 与错词统计，以及完整键盘操作。
- **壁纸与外观**：内置壁纸、自定义本地图片/视频、图片 URL、渐变、必应每日壁纸（每天自动获取一次，支持手动刷新）、轮播与模糊遮罩；多种主题色与液态玻璃风格；7 套节日限定特效及预览；极简模式只保留壁纸与搜索栏。
- **数据导入导出**：支持导出/导入配置备份，也可从浏览器导出的 HTML 书签文件导入（扩展内可直接读取当前书签），保留多级收纳夹层级并自动去重。
- **更新与入口**：设置页提供 GitHub 发布仓库入口与「关于与更新」区块，可查看当前版本、开关自动检查更新（启动时每天最多检查一次）并手动检查；发现新版本时扩展给出提示与 Release 下载入口，网页版提示刷新页面更新，两端同步支持。

## 权限与隐私

扩展完全在本地运行，无需注册账号，不收集、不出售、不上传任何个人数据，也不包含统计或埋点。

| 权限 | 用途 |
| --- | --- |
| `bookmarks` | 仅在你主动点击「从浏览器导入书签」时读取本地书签用于导入；不会修改书签，也不会把书签上传到任何服务器。 |
| `https://api.bing.com/*`、`https://suggestion.baidu.com/*` | 用于在搜索框输入时获取 Bing / 百度搜索联想词；输入内容仅发送给对应搜索服务。 |

此外，以下网络请求只在你使用对应功能或页面时发生，且直接由页面发往第三方服务：

- 搜索：跳转到你所选搜索引擎的搜索页面；翻译功能跳转到有道词典。
- 天气：使用 IP 定位或你手动选择城市时，请求 `ipwho.is` / `geojs.io` 与 Open-Meteo 获取位置和天气。
- 必应每日壁纸：开启该壁纸来源时请求必应壁纸接口。
- 捷径图标：自动获取网站图标时请求 DuckDuckGo 或 Google 的图标服务。
- 检查更新：开启自动检查或手动点击「检查更新」时，请求 `api.github.com` 获取本仓库最新 Release 的版本信息与发布页地址；若 API 限流或异常，回退请求 `raw.githubusercontent.com` 上本仓库 `main` 分支的 `README.md` 并读取其中的当前版本号；仅用于版本比较与下载跳转，不包含任何个人数据。
- 你自行设置的快捷方式、壁纸直链等：仅访问你填写的地址。

## 文件校验

每个安装包的 SHA-256 校验值记录在 [SHA256SUMS.txt](SHA256SUMS.txt) 中，下载后可自行核对：

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt

# Windows PowerShell（以 Chrome 版为例，结果应与 SHA256SUMS.txt 一致）
Get-FileHash .\packages\ziling-start-chrome-0.2.0.zip -Algorithm SHA256
```

## 常见问题

**为什么不能直接安装 `.crx`？**
Chrome 与 Edge 稳定版限制安装商店之外签名的 `.crx`，因此官方通过 `.zip` 提供解压加载方式，这是平台限制下的正常安装方式。

**Chrome 启动时提示「停用开发者模式扩展」怎么办？**
这是 Chrome 对非商店扩展的常规提示，选择关闭提示或保留扩展即可，不影响使用。

**Firefox 安装时提示附加组件未通过验证？**
说明当前 Firefox 是标准版或 Beta 版，只能通过 `about:debugging` 临时载入；若需长期安装，请使用关闭签名检查的 ESR / 开发者版 / Nightly。

**更新后会丢失数据吗？**
Chrome / Edge 覆盖同一目录后刷新不会丢失本地数据；Firefox 使用同一扩展 ID 更新通常也会保留数据。重要数据建议在「偏好设置 → 数据管理」中备份。

## 版权与许可

```text
Copyright (c) 2026 ziling. All rights reserved.
```

本仓库发布的安装包为专有软件，**不是开源项目**。完整条款见 [LICENSE](LICENSE)，核心要点如下：

- 允许个人免费下载、安装并使用未经修改的官方发布包。
- 未经作者书面许可，**禁止**复制、修改、反编译、二次分发、商业使用，以及移除或篡改版权声明。
- **禁止将本发布包或其任何修改版上传、提交或发布到 Chrome Web Store、Microsoft Edge Add-ons、Firefox Add-ons (AMO) 或任何其他扩展商店、应用商店、下载站或软件平台。**
- 禁止冒充官方作者或官方发布渠道进行传播。

官方发布包内均附带 `LICENSE` 与 `THIRD_PARTY_NOTICES.md`；扩展入口脚本带有版权横幅，`manifest.json` 中保留 `author` 与官网 `homepage_url` 信息。React、framer-motion、Lucide 等第三方开源组件仍遵循各自许可，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

### 作者与官方渠道

- **作者**：ziling（GitHub：[@zilingdev](https://github.com/zilingdev)）
- **官方发布页**：[github.com/zilingdev/ziling-start-releases](https://github.com/zilingdev/ziling-start-releases)
- **官方网站**：[https://ziling.org/](https://ziling.org/)

请仅通过以上官方渠道获取安装包与更新；其他来源的转载或上架均未经作者授权。

本项目为个人非官方作品，与浏览器厂商及任何原作版权方无隶属或合作关系；相关角色与素材版权归原作者及版权方所有。

---

© 2026 ziling（GitHub [@zilingdev](https://github.com/zilingdev)） · 紫灵起始页 (Ziling Start)
