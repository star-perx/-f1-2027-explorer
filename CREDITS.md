# 数据、素材与许可

本文件与 `credits.html` 是同一发布包的署名材料。公开托管时，请同时保留本文件、`credits.html` 和整个 `licenses/` 目录，并确保它们位于网站发布源根目录。

## 地球与赛道

- 世界陆块与国界描边：`world-atlas` 的 `countries-110m.json`，底层数据为 Natural Earth，Public domain。保留 “Made with Natural Earth. Free vector and raster map data @ naturalearthdata.com.” 致谢。说明见 `licenses/natural-earth-terms.md`。
- 地球表面：NASA Visible Earth 的 Blue Marble 影像，来源页为 https://visibleearth.nasa.gov/collection/1484/blue-marble 。桌面文件 `assets/earth/blue-marble-4096.jpg` 来自 three-globe 示例镜像 https://unpkg.com/three-globe/example/img/earth-blue-marble.jpg ；移动文件 `assets/earth/blue-marble-1350.jpg` 由前者等比例缩小并压缩。NASA 来源已明确致谢，本项目不暗示 NASA 背书；使用时遵循 https://www.nasa.gov/nasa-brand-center/images-and-media/ 。
- 赛道中心线与举办地坐标：Tomislav Bacinger and contributors，`bacinger/f1-circuits`，MIT。许可文本见 `licenses/f1-circuits-LICENSE.md`。数据结合项目分站标识整理为本地 GeoJSON，个别当前布局数据经过项目研究校正，不构成 FIA 2027 认证测绘。
- 星空、站点标记、赛季弧线与赛道场景由本地矢量数据和程序生成；地球纹理随站点本地加载，不使用在线影像瓦片、官方照片、F1／FIA Logo 或转播截图。

## 赛历与历史

- 2027 赛历事实：FIA 与 Formula 1 官方页面；来源 URL 随 `data/sources-registry.json` 提供。仅提取事实数据，不复制官方网页设计或图片。
- 历史冠军：Jolpica F1 及其贡献者，原始项目为 https://github.com/jolpica/jolpica-f1 。数据采用 CC BY-NC-SA 4.0，仅非商业使用，署名并相同方式共享。上游条款见 `licenses/jolpica-TERMS.md`，完整许可见 `licenses/CC-BY-NC-SA-4.0.txt`。
- 本项目将 Jolpica 数据按 `circuitId` 整理为按赛道归集的本地 JSON，并在中文可视化界面中展示。整理形成的 `data/history/winners-by-circuit.json` 继续按 CC BY-NC-SA 4.0 提供。上游数据按原样提供，不保证准确性，不暗示 Jolpica 背书。

**公开托管不等于允许商业使用。若要把本包或其中的 Jolpica 历史数据用于商业用途，请先取得相应许可。**

## 主要开源组件

- React：MIT
- Three.js、React Three Fiber、Drei、three-globe：MIT
- topojson-client：ISC
- Lucide 图标：ISC

完整依赖及各自许可见原开发项目的 `app/package.json`、`app/package-lock.json` 与 npm 包内许可文件。本目录是已经构建的静态发布包，不包含 `node_modules` 或完整开发源码。

## 更新义务

新增、替换或修改第三方数据和素材时，请同步更新 `credits.html`、本文件和 `licenses/`，记录作者、原始来源、许可、链接及修改情况；不要仅修改页面而删除许可原文。
