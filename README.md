# 2026-front-final-project

静态网站期末项目 —— **「从零做一个静态网站」教学网站**。

网站本身就是一个纯静态页面：单个 `index.html`，不依赖任何框架、构建工具或后端服务，双击即可在浏览器打开，也可以直接部署到 GitHub Pages / Gitee Pages。

- 在线预览：https://4mu26sd484eev.doubao.link/app/app_17ms0486ccu
- 技术栈：HTML5 + CSS3 + 原生 JavaScript

## 一、网站板块

| 板块 | 说明 |
| --- | --- |
| 顶部导航栏 | 固定吸顶，左侧品牌标识、右侧完成进度与主题切换按钮，底部有一条随滚动变化的阅读进度条 |
| 首屏 Banner | 大标题与副标题、四组数据指标、两个入口按钮（从第 1 章开始 / 直接进练习场） |
| 侧边目录 | 桌面端固定于左侧，当前阅读章节自动高亮；移动端变为可横向滑动的胶囊导航 |
| 教程主体（10 章） | 第 1 章静态网站概念、第 2 章开发准备、第 3 章 HTML 结构、第 4 章 CSS 样式、第 5 章盒子模型、第 6 章布局三件套、第 7 章动手练习场、第 8 章五个常用组件、第 9 章响应式、第 10 章上线发布 |
| 代码块 | 每段代码带文件名标题栏和「复制」按钮，深色代码底，可横向滚动 |
| 盒子模型图示 | 用嵌套 div + 边框 + 标注，直观呈现 content / padding / border / margin 四层结构 |
| 轮播图演示 | 三张渐变卡片，自动播放、左右箭头、底部圆点均可切换，并附完整实现代码 |
| 动手练习场 | 左侧代码编辑区、右侧 iframe 实时预览，输入后自动刷新，另附「恢复初始代码」「换成卡片网格」两个预设 |
| 自检清单 | 8 条交付前检查项，点击即可勾选，状态保存在浏览器本地 |
| 章节完成标记 | 每章「标记完成」按钮，顶栏实时显示已完成章节数，状态持久保存 |
| 页脚 | 项目名称与技术栈说明 |

## 二、技术点

### 布局
- **弹性布局 Flex**：顶部导航栏两端对齐、目录条目对齐、按钮组、统计区、练习场双栏、代码块标题栏、轮播控制按钮定位
- **网格布局 Grid**：页面整体「侧栏 + 内容」两栏骨架、学习路线卡片流、自检清单列表、练习场双栏在窄屏降级为单栏
- **定位布局**：侧边目录 `position: sticky` 吸顶、轮播箭头 `absolute + translateY(-50%)` 垂直居中、回到顶部按钮 `fixed`、阅读进度条 `absolute` 贴底
- 居中方案：Flex 居中、`margin: 0 auto`、`inset: 0 + margin: auto`

### 盒子模型
- 全局 `box-sizing: border-box`，让 `width` 等于视觉宽度
- 通过 `padding`、`border`、`border-radius`、`margin` 控制卡片、代码块、提示条的留白与描边
- 盒子模型示意图用三层嵌套 div 的 border + padding 表现四层结构

### 字体与颜色
- 中文正文 Noto Sans SC，代码 JetBrains Mono，均带完整系统字体 fallback
- 颜色统一用 CSS 自定义属性（`--bg` `--text` `--accent` `--line` 等）管理，支持一键切换浅色 / 深色两套主题
- 渐变色用于品牌标识、标题文字（`background-clip: text`）、轮播卡片
- `color-mix()` 计算混合色，做表格斑马纹、提示卡底色

### 响应式
- `viewport` 元信息 + `@media (max-width: 1000px)` 断点
- 窄屏下：两栏变一栏、目录转为横向滚动胶囊、练习场双栏改单栏、表格字号与内边距收窄、章节标题换行
- 标题字号 `clamp()` 平滑缩放，图片 `max-width: 100%`
- 已在 375px 手机视口实测，无横向滚动条

### 交互（原生 JavaScript）
- 滚动监听：阅读进度条宽度、回到顶部按钮显隐
- `IntersectionObserver`：目录当前章节高亮
- 剪贴板 API + `execCommand` 兜底：代码一键复制
- 状态持久化：章节完成进度、清单勾选、主题偏好写入 `localStorage`（带异常兜底）
- 轮播：`transform: translateX()` 整体平移 + 取余循环 + 定时器自动播放
- 实时预览：`iframe.srcdoc` 注入编辑区代码，输入防抖 320ms 后重渲染，编辑区支持 Tab 缩进

## 三、目录结构

```
2026-front-final-project/
├── index.html    # 全部页面、样式与脚本（单文件自包含）
└── README.md     # 项目说明
```

## 四、本地运行

直接双击 `index.html`，或用 VS Code 的 Live Server 打开。

## 五、部署说明

1. Gitee 仓库开启「仓库镜像管理」，方向选 **Push**，目标填 GitHub 上的 `用户名.github.io` 仓库，私人令牌填 GitHub 的 personal access token（勾选 repo 权限）。
2. GitHub 仓库 `Settings → Pages`，Source 选 **Deploy from a branch**，分支按实际选择（master / main），目录选 `/ (root)`，保存。
3. 等 Actions 里的 `pages build and deployment` 变绿，访问 `https://用户名.github.io`。
4. 日常更新只改 Gitee，推送后 GitHub Pages 会自动重新构建。
