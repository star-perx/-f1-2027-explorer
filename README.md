# F1 2027 全球赛历三维可视化：GitHub Pages 托管说明书

本目录是已经构建好的静态网站发布包。入口文件为 `index.html`，页面所需的 JavaScript、CSS、图片、赛道、赛历和历史数据均已包含，不需要数据库、后端服务、账号系统或在线构建。

按照下面的“浏览器上传法”操作即可。你不需要安装 Node.js，也不需要使用 Git 命令。

---

## 一、开始前先确认

### 1. 你需要准备

- 一个可正常登录的 GitHub 账号。
- 本目录内的全部文件和子目录。
- 一个尚未使用的仓库名，例如 `f1-2027-explorer`。

### 2. 免费托管的可见性

使用 GitHub Free 时，GitHub Pages 通常需要将仓库设为 **Public（公开）**。公开仓库中的代码、数据以及发布后的网页都能被他人访问，因此不要向本目录加入密码、密钥、私人资料或未公开数据。

### 3. 数据使用边界

本站包含 Jolpica F1 的历史冠军数据，采用 CC BY-NC-SA 4.0，仅限非商业使用。公开托管时，必须同时上传并保留根目录的 `credits.html`、`CREDITS.md` 和整个 `licenses/` 目录；只把这些文件留在你自己的电脑里，并不等于在公开网站上保留了署名与许可。

本包已经提供：

- `credits.html`：访客可直接打开的完整署名页，列出作者、原始来源、许可、链接和本项目的修改说明。
- `CREDITS.md`：与署名页对应的文字记录，便于在 GitHub 仓库中查看。
- `licenses/`：MIT、Jolpica 使用条款、CC BY-NC-SA 4.0 完整许可文本和 Natural Earth 使用说明。

主站“数据与来源”弹层中的“完整署名与许可”会打开 `credits.html`。商业使用前仍需另行取得许可，保留署名不会把非商业数据变成可商业使用的数据。

### 4. 最终会得到的网址

如果把仓库命名为 `f1-2027-explorer`，项目网站地址通常是：

```text
https://你的GitHub用户名.github.io/f1-2027-explorer/
```

请将“你的GitHub用户名”替换为实际用户名，仓库名也要与创建时完全一致。不要提前把示例地址当成已经上线的地址。

---

## 二、创建 GitHub 仓库

1. 打开 https://github.com/ 并登录。
2. 点击页面右上角的 **+**，再点击 **New repository**。
3. 在 **Owner** 中选择你的个人账号。
4. 在 **Repository name** 中输入仓库名，例如：

   ```text
   f1-2027-explorer
   ```

   建议使用小写英文字母、数字和连字符，不要输入空格或中文。

5. 在 **Description** 中可填写：

   ```text
   F1 2027 全球赛历非官方三维数据可视化
   ```

6. 将可见性设为 **Public**。
7. 本包已经带有 `README.md`，创建仓库时可以不勾选 **Add a README**。
8. **.gitignore** 和 **License** 保持默认，不必选择。
9. 点击 **Create repository**。

---

## 三、上传本目录中的网站文件

> 最关键的一点：上传的是 `github-pages` 文件夹**里面的内容**，不是把 `github-pages` 这个外层文件夹本身上传到仓库。上传完成后，仓库第一层必须能直接看到 `index.html`。

1. 进入刚创建的仓库。
2. 如果看到空仓库页面，点击其中的 **uploading an existing file**；如果已经进入普通文件列表，则点击 **Add file → Upload files**。
3. 在电脑上打开本目录，选中其中的全部内容，包括：

   ```text
   index.html
   credits.html
   favicon.svg
   .nojekyll
   assets/
   data/
   licenses/
   README.md
   CREDITS.md
   ```

4. 将这些文件和文件夹拖到 GitHub 的上传区域，或通过 **choose your files** 选择。请保持原有目录结构，不要只上传 `index.html`。
5. 等待所有文件上传完成。在页面下方的提交说明中填写：

   ```text
   Initial static site release
   ```

6. 选择直接提交到 **main** 分支，然后点击 **Commit changes**；部分界面可能显示 **Propose changes**，按页面提示完成提交即可。
7. 回到仓库的 **Code** 页面，检查第一层是否直接存在 `index.html`、`credits.html`、`CREDITS.md`、`assets/`、`data/` 和 `licenses/`。进入 `licenses/`，确认其中至少有 `f1-circuits-LICENSE.md`、`jolpica-TERMS.md`、`CC-BY-NC-SA-4.0.txt`、`natural-earth-terms.md` 和 `README.md`。

### 检查 `.nojekyll` 是否已上传

`.nojekyll` 用来让 GitHub Pages 直接发布现成的静态文件，不再经过默认的 Jekyll 处理。它是空文件，部分上传方式可能不会显示或保留它。

如果仓库根目录没有 `.nojekyll`：

1. 点击 **Add file → Create new file**。
2. 文件名输入 `.nojekyll`。
3. 正文留空。
4. 点击 **Commit changes**，提交到 `main` 分支。

### 许可与署名文件应该怎样公开保留

请按下面的路径放置，不要只上传文件的一部分，也不要把它们移到仓库的其他目录：

```text
仓库根目录/
├── index.html
├── credits.html
├── CREDITS.md
└── licenses/
    ├── README.md
    ├── f1-circuits-LICENSE.md
    ├── jolpica-TERMS.md
    ├── CC-BY-NC-SA-4.0.txt
    └── natural-earth-terms.md
```

具体做法：

1. **首次上传时一起上传。** 在 **Add file → Upload files** 中同时上传 `credits.html`、`CREDITS.md` 和整个 `licenses/` 文件夹。`licenses/` 必须位于仓库第一层，不能放进 `assets/` 或 `data/`。
2. **发现漏传时补传。** 如果根目录缺少 `credits.html` 或 `CREDITS.md`，在仓库根目录再次选择 **Add file → Upload files** 补传；如果缺少许可文件，将整个 `licenses/` 文件夹拖到上传区域，保持其内部文件名不变，然后提交到 `main`。
3. **不要改用单一许可证覆盖全站。** 本包同时包含 MIT、CC BY-NC-SA 4.0、Public domain 和仅提取事实的官方来源。创建仓库时不必选择 GitHub 的 License 模板，也不要自行添加一个声称适用于全部内容的许可证来替代这些文件。
4. **保留可点击的公开入口。** 不要删除主站“数据与来源”弹层中的“完整署名与许可”链接。部署后，署名页应能通过 `https://你的GitHub用户名.github.io/f1-2027-explorer/credits.html` 打开。
5. **检查许可原文也能公开访问。** 部署后分别打开下列地址；能显示对应文本即为路径正确：

   ```text
   https://你的GitHub用户名.github.io/f1-2027-explorer/CREDITS.md
   https://你的GitHub用户名.github.io/f1-2027-explorer/licenses/f1-circuits-LICENSE.md
   https://你的GitHub用户名.github.io/f1-2027-explorer/licenses/jolpica-TERMS.md
   https://你的GitHub用户名.github.io/f1-2027-explorer/licenses/CC-BY-NC-SA-4.0.txt
   https://你的GitHub用户名.github.io/f1-2027-explorer/licenses/natural-earth-terms.md
   ```

6. **修改第三方材料时同步更新署名。** 新增、替换或修改数据与素材时，在 `credits.html` 和 `CREDITS.md` 中记录作者、来源、许可和修改情况，并在 `licenses/` 中加入对应许可原文；不能只删除旧署名或只保留下载链接。
7. **更新网站时不要覆盖丢失。** 如果用新构建文件更新仓库，提交前再次核对上述文件仍存在。自定义域名时，还应继续保留 GitHub 自动生成的 `CNAME`。

---

## 四、开启 GitHub Pages

1. 在仓库顶部点击 **Settings**。
2. 在左侧边栏找到 **Pages**。
3. 在 **Build and deployment** 区域，将 **Source** 设为 **Deploy from a branch**。
4. 在 **Branch** 下选择：
   - 分支：`main`
   - 文件夹：`/(root)`
5. 点击 **Save**。
6. 不要选择 **GitHub Actions** 作为 Source；本说明书使用的是已经构建好的静态文件，直接从分支发布即可。

GitHub 官方说明：从分支发布时，入口文件必须位于所选发布目录的顶层。本包已将 `index.html` 放在顶层，因此选择 `/(root)`。

---

## 五、等待部署并打开网站

1. 点击仓库顶部的 **Actions**。
2. 等待名为 **pages build and deployment** 或类似的 Pages 部署任务完成，状态变为绿色成功。
3. 回到 **Settings → Pages**。
4. 页面顶部出现网站地址后，点击 **Visit site**。

首次部署可能需要几分钟，GitHub 官方文档提示更新有时最多需要约 10 分钟才会反映到网站。若暂时看不到地址，先等待并刷新页面，不要重复创建仓库。

---

## 六、上线后按这份清单验收

请实际打开网站并依次检查：

- [ ] 首页能显示三维地球、24 站赛历和本地数据，不停留在加载页。
- [ ] 搜索、月份／地区筛选和分站选择可用。
- [ ] 点击分站后能进入赛道视图，赛道中心线与信息面板正常显示。
- [ ] 点击“全球视图”能返回，浏览器后退也能工作。
- [ ] “数据与来源”、帮助、全屏和减少动态按钮可用。
- [ ] 在“数据与来源”弹层点击“完整署名与许可”，能打开 `credits.html`，且页面中的本地许可链接没有 404。
- [ ] 直接访问 `.../licenses/CC-BY-NC-SA-4.0.txt` 能看到完整许可文本，直接访问 `.../licenses/f1-circuits-LICENSE.md` 能看到 MIT 版权与许可通知。
- [ ] 公开仓库根目录仍保留 `credits.html`、`CREDITS.md` 和完整 `licenses/` 目录。
- [ ] 手机或浏览器窄窗口下，底部抽屉与赛历可正常操作。
- [ ] 深链可用，例如在网站根地址后添加 `#/circuit/china` 能打开中国站：

  ```text
  https://你的GitHub用户名.github.io/f1-2027-explorer/#/circuit/china
  ```

- [ ] 打开浏览器开发者工具的 Console 和 Network，未发现资源 404 或持续报错。

如果设备或浏览器不支持 WebGL，页面会进入静态降级模式；这不代表 GitHub Pages 部署失败。

---

## 七、常见问题排查

### 问题 1：打开网址显示 404

依次检查：

1. **Settings → Pages** 是否选择了 **Deploy from a branch**。
2. Branch 是否为 `main`，文件夹是否为 `/(root)`。
3. **Actions** 中最近一次 Pages 部署是否成功。
4. 仓库第一层是否直接存在 `index.html`。
5. 网址中的用户名和仓库名是否完全正确，末尾建议保留 `/`。
6. 是否仍在首次部署等待时间内。

### 问题 2：页面空白，或提示本地数据未能载入

通常是只上传了部分文件，或目录层级错误。确认：

- `assets/` 与 `index.html` 同级。
- `data/` 与 `index.html` 同级。
- `data/calendar-2027.json`、`data/circuits.json` 和 `data/geo/f1-2027-circuits.geojson` 均存在。
- 没有把全部内容多包上一层 `github-pages/` 目录。

### 问题 3：分站深链返回 404

请使用带 `#` 的地址，例如 `.../#/circuit/china`。本站采用 Hash 路由，不要把地址写成不带 `#` 的 `/circuit/china`。

### 问题 4：已经更新文件，但网页没有变化

1. 先看 **Actions** 中最新部署是否完成。
2. 等待几分钟后强制刷新：Windows 可按 `Ctrl + F5`。
3. 换无痕窗口再次检查，以排除浏览器缓存。

### 问题 5：三维地球打不开，但赛历仍能浏览

检查浏览器是否启用了硬件加速和 WebGL，或换最新版 Chrome／Edge 测试。本站提供静态降级，不支持 WebGL 的设备仍可查看赛历与赛道信息。

---

## 八、以后如何更新

本目录是当前版本的构建产物，不建议直接手工修改 `assets/` 中压缩后的 JavaScript。

如果以后修改了原项目的 `app/src/` 或 `app/public/`：

1. 在原项目的 `app/` 目录重新执行生产构建：

   ```bash
   npm run build
   ```

2. 用新生成的 `app/dist/` 内容更新本发布包中的 `index.html`、`assets/`、`data/`、`favicon.svg`、`credits.html`、`CREDITS.md` 和 `licenses/`。
3. 保留本包的 `README.md`、`.nojekyll` 和可能存在的 `CNAME`。署名与许可材料现已放入原项目的 `app/public/`，执行 `npm run build` 会自动复制到 `dist/`；但仍须检查它们确实被上传，不能在上传更新时删除。
4. 将更新后的对应文件上传到同一个 GitHub 仓库并提交。
5. 等 **Actions** 中的 Pages 部署完成，再按第六部分重新验收，包括公开署名页和所有本地许可链接。

资源文件名可能随构建发生变化，因此更新时应上传新的 `index.html` 和新的 `assets/` 文件，不能只替换数据文件。

---

## 九、可选：使用自己的域名

默认 `github.io` 地址已经可以使用，不是必须购买域名。

如果以后需要自定义域名，在 **Settings → Pages → Custom domain** 中填写域名并保存，再按域名服务商要求配置 DNS。从分支发布时，GitHub 会在发布源根目录添加 `CNAME` 文件；之后更新网站时请保留该文件。

---

## 十、目录说明

```text
github-pages/
├── index.html                 网站入口
├── credits.html               可公开访问的完整署名与许可页面
├── favicon.svg                网站图标
├── .nojekyll                  禁用默认 Jekyll 处理
├── assets/                    JavaScript、CSS 与地球纹理
├── data/                      赛历、赛道、地图与历史数据
├── licenses/                  第三方许可原文、条款与索引
│   ├── README.md
│   ├── f1-circuits-LICENSE.md
│   ├── jolpica-TERMS.md
│   ├── CC-BY-NC-SA-4.0.txt
│   └── natural-earth-terms.md
├── CREDITS.md                 数据、素材、修改与组件署名
└── README.md                  本托管说明书
```

## 官方参考资料

- GitHub Pages 简介：https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
- 创建仓库：https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github
- 上传文件：https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
- 配置发布来源：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

界面文字可能随 GitHub 更新而略有变化，以实际页面和上述官方文档为准。
