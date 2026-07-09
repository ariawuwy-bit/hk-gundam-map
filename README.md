# 香港高达模型店互动地图 · Hong Kong Gunpla Shop Map

一个单文件、零依赖构建的互动地图，标注了香港各区的高达 / 模型店，方便按区域筛选、搜索并规划逛店路线。

![type](https://img.shields.io/badge/type-static%20HTML-blue) ![license](https://img.shields.io/badge/license-MIT-green)

## 功能

- 🗺️ **互动地图**：基于 [Leaflet](https://leafletjs.com/) + OpenStreetMap，可拖拽、缩放
- 🔍 **搜索**：按店名、区域、类型（PB 限定 / 二手 / 工具 / MG…）实时过滤
- 🏷️ **区域筛选**：深水埗、旺角、油麻地、土瓜湾、湾仔、佐敦、启德
- 📋 **侧栏列表**：点卡片自动定位到地图对应店铺
- 🧭 **推荐路线**：内置一条一日逛店路线
- 🔗 每家店可一键跳转 Google 地图搜索

## 使用

纯静态页面，无需构建、无需服务器。

**方式一：本地直接打开**

```bash
# 直接双击 index.html，或用浏览器打开
open index.html
```

**方式二：GitHub Pages 在线托管**

1. 把仓库推到 GitHub
2. 仓库 Settings → Pages → Source 选 `main` 分支根目录
3. 访问 `https://<你的用户名>.github.io/<仓库名>/`

## 数据说明

- 店铺清单、地址、主营类型来自公开信息整理。
- 经纬度为**手工估算**，用于地图大致定位，**并非精确门牌坐标**；部分店铺营业状态与位置可能变动，出发前建议自行核实（代码中相关条目的 `note` 已标注）。
- 欢迎通过 Issue / PR 补充、纠正店铺信息。

## 技术栈

| 组件 | 用途 |
|---|---|
| [Leaflet 1.9.4](https://leafletjs.com/) | 地图渲染（CDN 引入）|
| OpenStreetMap | 地图瓦片 |
| 原生 HTML / CSS / JS | 无框架、无构建步骤 |

## 贡献

数据难免有遗漏或过时，欢迎提交 Issue 或 Pull Request 更新店铺信息（店名、地址、坐标、主营类型）。

## License

[MIT](LICENSE) © 2026 ariawuwy
