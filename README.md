# easyMarkdown（易码档）

一个单文件、可离线使用的 Markdown 编辑器。打开 `index.html` 即用，无需安装、无需构建。

在线地址：https://dxiangwiki.github.io/easymarkdown/

## 两种写作模式

**单视图（回车后渲染）**

写的时候保持纯文本，一行写完后按 `Enter`，该行立刻渲染成排版效果。

- `Enter`：完成当前行并换到下一行，下一行从空开始
- `Shift + Enter`：在当前行内换行，不提交
- 点击任意已渲染的内容：回到编辑状态
- 空行按 `Backspace`：并回上一行
- `Esc`：提交并退出编辑

**双视图（一边写一边看）**

左侧写 Markdown，右侧实时预览，输入即渲染，适合长文档和表格、代码块这类需要对齐的排版。

## 功能

- 顶栏一键切换：单视图 / 双视图
- 语法说明：内置 12 类常用语法速查，左侧源码、右侧渲染效果对照
- 导入 / 导出 `.md` 文件
- 内容自动保存在浏览器本地（localStorage），刷新不丢
- 浅色 / 深色主题切换，跟随选择记忆
- 底部实时显示行数与字数
- 响应式布局，窄屏下双视图自动上下堆叠

## 技术说明

- 单文件自包含：`marked`（Markdown 解析）与 `DOMPurify`（HTML 净化）已内联，不依赖任何 CDN，断网也能用
- 原生 JavaScript，无框架、无构建步骤
- 渲染结果经过 DOMPurify 净化，避免 Markdown 中嵌入的恶意 HTML 被执行

第三方库许可见文末：

- marked v12.0.2 — MIT
- DOMPurify 3.1.6 — Apache-2.0 / MPL-2.0
