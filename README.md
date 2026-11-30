# 两个人的清单

> 仓库名：`our-list`

两个人一起完成的心愿清单 + 做饭日历。纯前端单页应用，**一个 `index.html` 就是全部**，零依赖、零构建、断网也能用。

<p>
  <img src="docs/preview-list.png" width="300" alt="心愿清单">
  <img src="docs/preview-cook.png" width="300" alt="做饭日历">
</p>

## 功能

**心愿清单（长进度，不是每日打卡）**

- 批量导入：一次粘贴几十条，每行一条，自动识别「分类｜事项」格式并生成/复用分类
- 分类切换：顶部标签一键过滤，分类自动列出已有项
- 一键完成 / 取消：单条点击切换，也可「全部完成」
- 批量删除、逐条编辑
- 自定义打卡本名称、分类名称、增删分类

**做饭日历**

- 点日历任意一天记一顿，同一天可以记多顿（格子上显示 ×2）
- 每顿填「开始 / 结束时间」，自动算这一顿做了多久，实时提示
- 菜名可以不填，直接保存
- 四格统计：本月顿数、累计顿数、下厨天数、累计小时
- 按月翻页，当月记录按日期倒序列出，单条可删

**存档**

- 导出 JSON 存档（含清单、分类、做饭记录与时间）
- 导入存档会替换当前全部数据，导入前有确认提示
- 兼容早期没有时间字段的旧存档

## 直接使用

方式一，双击 `index.html` 用浏览器打开即可（Chrome / Edge / Safari / Firefox）。

方式二，本地起一个静态服务（推荐，兼容性最好）：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署到 GitHub Pages

1. 新建仓库，把本目录文件推到 `main` 分支：

```bash
git init
git add .
git commit -m "init: 两个人的清单"
git remote add origin https://github.com/<你的用户名>/our-list.git
git push -u origin main
```

2. 仓库 **Settings → Pages → Build and deployment**，Source 选 `Deploy from a branch`，Branch 选 `main`、目录选 `/ (root)`，保存。
3. 等一两分钟，访问 `https://<你的用户名>.github.io/our-list/`。

入口固定为 `index.html`，页面里的图片和字体都不依赖本地路径，放在根目录即可直接用。

## 数据说明

- 数据存在浏览器的 `localStorage`（键名 `couple-checkin-v2`），**不上传任何服务器**，换设备或换浏览器不会自动同步。
- 同一份数据只属于同一个域名：`file://` 打开、`localhost:8000`、`github.io` 三者互相独立。想迁移就用「设置 → 导出存档」，在新环境里导入。
- 清理浏览器数据 / 无痕模式会丢数据，建议定期导出存档备份。
- 之前在线版（doubao.link）里的记录，先在那边导出存档，再到新环境导入即可。

## 文件结构

```
.
├── index.html          # 全部代码：内联 CSS/JS，原生 JS，无构建
├── README.md
├── docs/
│   ├── preview-list.png
│   └── preview-cook.png
├── .nojekyll           # 让 GitHub Pages 原样发布，不走 Jekyll
└── .gitignore
```

## 技术说明

- 单文件自包含：CSS 写在 `<style>`，JS 写在 `<script>`，不拆文件、不用框架。
- 字体来自 `miaoda.feishu.cn` 的 Noto Serif SC，加载失败会自动回退到系统宋体/衬线字体，版式不受影响。
- 移动端优先，宽屏下自动收成居中的窄版面。

## 常见问题

- **手机上怎么用**：发布到 GitHub Pages 后，用手机浏览器打开链接，iOS 走「分享 → 添加到主屏幕」，安卓走「浏览器菜单 → 添加到桌面」，之后像 App 一样点开。
- **换手机数据没了**：数据只存本地，换设备前先导出存档，在新设备导入（导入会替换已有数据）。
- **页面提示不允许本地存储**：某些浏览器的无痕模式或 `file://` 限制会禁用 `localStorage`，改动只在本次打开有效；改用本地静态服务（`python3 -m http.server`）或部署到 Pages 即可正常保存。

---

作者：zouhao2004
