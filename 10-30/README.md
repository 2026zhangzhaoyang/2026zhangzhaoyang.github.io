# 10-30 表单练习

HTML 表单练习作业：form / label / input 的各种 type 与属性，以及 select、radio、checkbox 的区别。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `form.html` | 练习页面，8 个分组，每项之间用 `<br>` 换行 |
| `server.js` | 用 Node 自带 http 模块写的极简静态服务器（端口 8080） |

## 练习内容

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
# 方式一：Node 静态服务器
node server.js
# 浏览器打开 http://localhost:8080/form.html

# 方式二：VS Code 里右键 form.html → Open with Live Server
```

## 环境

- Node.js v26.15.0（安装在 `C:\Program Files\nodejs`，已写入系统 PATH）
- npm 11.21.3
