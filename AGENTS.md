# AGENTS.md

面向 AI 助手 / 贡献者的维护指南。本仓库是单文件 CSS 主题，无构建步骤。

## 仓库是什么

把 [MyCookLikeHOC](https://github.com/Moonofweisheng/MyCookLikeHOC) 的 `cook-illustration-ui` 设计语言（手绘贴纸风）移植为 [文颜 WenYan](https://github.com/caol64/wenyan) 的公众号自定义主题。

- 交付物只有一个文件：`wenyan-theme-cook-illustration.css`
- 没有依赖、没有打包、没有测试脚本；改完直接在文颜里预览验证

## 设计语言（务必忠实还原）

- **粗墨线边框**：主色 `--cook-ink` `#2f2f2d`，桌面端 3~4px。
- **块状偏移阴影**：用实心偏移阴影（如 `6px 6px 0 var(--cook-ink)`），**不要**用模糊阴影 / 渐变光晕 / 毛玻璃。
- **暖纸背景**：`--cook-bg` `#fff6f7`，配淡网格。
- **饱和点缀色**：绿 `#83c63f`、红 `#e45f51`、蓝 `#3f7df0`、黄 `#ffd95c`，小面积使用。
- **粗体中文标题**：`font-weight: 900`。
- 保持卡片尺寸稳定，不加装饰性渐变球、毛玻璃、大营销 Hero。

## 移植与编码约定

修改 CSS 时务必遵守，否则主题在文颜中无法正确加载：

1. **根选择器一律用 `#wenyan`**
   文颜把文章内容挂在 `#wenyan` 下。所有 token 定义与规则都收拢在 `#wenyan` 作用域内（原设计的全局 token 挂在 uni-app `src/App.vue`）。

2. **只写纯 CSS，单位用 px**
   文颜不支持 SCSS；原设计的 `rpx` 需换算为 `px`（公众号图文场景）。

3. **字体走文颜变量**
   用 `var(--sans-serif-font, <兜底>)` / `var(--monospace-font, <兜底>)`，保留兜底字体。**不支持 web 字体**（`url()` 引入无效）。

4. **图片资源限制**
   文颜只允许：内联 svg（`data:image/svg+xml;utf8,...`）、base64 svg、网络图片（`url(https://...)`）。

5. **hover / animation 只在预览生效**
   微信公众号会过滤，这类规则加 `/* 仅预览 */` 标注，且不能作为排版的必要条件。核心观感必须是静态样式。

## 验证方式

无自动化测试。改动后：

1. 打开文颜 → 主题菜单 →「创建新主题」或「导入外部主题」
2. 粘贴 / 导入 `wenyan-theme-cook-illustration.css`
3. 在右侧预览确认标题、列表、代码块、表格、引用块、图片渲染正常
4. 重点检查：墨线边框、实心偏移阴影、贴纸配色是否都在

## 提交规范

- commit message 使用中文，说明「改了什么样式 / 为什么」
- 保持 CSS 顶部的移植说明注释与 README 中的差异表同步
