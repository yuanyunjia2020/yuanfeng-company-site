# 源丰电子 · 企业介绍页

河源源丰电子有限公司企业介绍页的前端演示。纯静态、单文件、零外链依赖，双击 HTML 即可打开，不需要构建、不需要联网。

![深色设备界面首屏](preview-hero.png)

## 页面清单

| 文件 | 说明 |
| --- | --- |
| `index.html` | **深色设备界面（默认）**：深蓝黑底 + 亮青蓝信号色，动态声波、扫描线、取景框、自检读数、监控曲线、流动光点 |
| `index-light.html` | **浅色科技蓝灰（独立保留版）**：同一套网格、等宽字体与技术可视化，底色反白并做了白底适配 |
| `compare.html` | 三套配色对比页，点击缩略图可进入对应版本 |

`index.html` 另支持 URL 参数换肤：`?theme=light`（浅色科技蓝灰）、`?theme=paper`（暖骨白）、`?theme=cool`（水泥冷灰）、`?hero=dark`（深色首屏）。

## 在线预览

仓库以 `main` 分支根目录发布 GitHub Pages：

<https://yuanyunjia2020.github.io/yuanfeng-company-site/>

- `/` → 深色设备界面
- `/index-light.html` → 浅色科技蓝灰
- `/compare.html` → 配色对比

## 本地运行

```bash
cd company-site
python -m http.server 8090
# 浏览器打开 http://127.0.0.1:8090/
```

也可以直接双击 `index.html`。

## 技术说明

- 原生 HTML / CSS / JS，无框架、无 CDN、无字体外链；产品图形与技术可视化均为内联 SVG + CSS 动画
- 配色集中在 `:root` CSS 变量，换肤不动一行布局与文案
- 首屏直接给出产品品类与产品线稿，进页面第一眼即可看懂主营业务
- 响应式：768 / 1024 / 1280 / 1920 均无横向溢出
- 尊重 `prefers-reduced-motion`，系统关闭动效时全部静止

## 说明

本项目为**前端设计演示作品**，不是企业官方网站。公司信息依据公开资料整理，产品形态与参数为示意、未经企业确认，请勿作为商业依据。
