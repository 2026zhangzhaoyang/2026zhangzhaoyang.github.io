# 10-30 作业（表格 + 表单两次练习）

这个文件夹放 10-30 讲次的两次作业：表格排版练习、表单控件练习。打开 `index.html` 可以从导航页进任意一个。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 作业导航页，两个练习的入口 |
| `table.html` | 表格练习：`colspan` 横向合并、`rowspan` 纵向合并、表格排版表单 |
| `form.html` | 表单练习，8 个分组，每项之间用 `<br>` 换行 |
| `server.js` | 用 Node 自带 http 模块写的极简静态服务器（端口 8080，默认打开 index.html） |
| `README.md` | 本说明 |

## form.html 练习内容

1. `label` 与 `input` 的两种绑定方式（`for` 指向 `id`、label 包裹 input）
2. `input` 的 type 变体：text、password、email、tel、url、number、date、time、color、range、file、search、hidden
3. `input` 的常用属性：placeholder、value、maxlength、readonly、disabled、required、autofocus
4. `textarea` 多行文本
5. `select`：单选下拉、`optgroup` 分组、`multiple` 多选
6. `radio` 单选（name 相同互斥）
7. `checkbox` 复选（name 相同可多选）
8. 提交类按钮：input 的 submit/reset/button 与 button 标签两种写法

## 本地运行

```bash
# 方式一：Node 静态服务器（默认打开表单页）
node server.js
# http://localhost:8080/          → form.html
# http://localhost:8080/table.html → 表格页

# 方式二：VS Code 里右键 html 文件 → Open with Live Server
```

## 环境

- Node.js v26.15.0（安装在 `C:\Program Files\nodejs`，已写入系统 PATH）
- npm 11.21.3
