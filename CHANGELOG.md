# 更新记录 / Changelog

本文件记录 `dsh-doubao-link` 的版本变更。

## 1.0.1 (2026-12-31)

**变更**

- 侧栏中文标签由「豆包网页版」改为「Doubao 网页版」，与 DeepSeek 网页版 / MiMo 网页版 / ChatGLM 网页版 的「英文品牌名 + 网页版」命名保持一致；英文标签仍为 `Doubao Web`，面板标题与中文元数据同步更新。
- 仅调整显示名称，包名 `dsh-doubao-link`、仓库名、模块 id、UI slot id、入口 URL 与 guest 分区均不变。

**分发**

- GitHub：`https://github.com/jyz48prsbr-netizen/dsh-doubao-link`
- npm：`dsh-doubao-link@1.0.1`

## 1.0.0 (2026-12-30)

**首个双渠道发布版本**

- 新增左侧栏「豆包网页版」入口，通过 DSH 桌面壳 `window.dshDesktop.browser` 创建 Electron `<webview>` 内嵌原生豆包网页版 `https://www.doubao.com/chat/`，不消耗 Harness 会话 token。
- 固定独立 guest 分区 `doubao-link`，切换面板或重载后通常保持登录；加载失败或页面退出时提供面板内错误与「重试」。
- 中文五件套、`cordis.patch.yml`、`index.js` / `client.js` 模块身份同步；DSH 兼容声明 `>=0.2.0-rc.1 <0.5.0-0`。
- 同步发布至 GitHub `jyz48prsbr-netizen/dsh-doubao-link` 与 npm `dsh-doubao-link@1.0.0`。

**分发方式**

- GitHub：`https://github.com/jyz48prsbr-netizen/dsh-doubao-link`
- npm：`dsh-doubao-link`
