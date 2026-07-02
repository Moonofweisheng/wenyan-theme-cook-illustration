# wenyan-theme-cook-illustration

> 手绘贴纸风（sticker illustration）的 [文颜（WenYan）](https://github.com/caol64/wenyan) 公众号自定义主题

设计语言移植自 [MyCookLikeHOC](https://github.com/Moonofweisheng/MyCookLikeHOC) 项目里的 `cook-illustration-ui` skill —— 粗墨线边框、块状偏移阴影、暖纸背景、饱和点缀色、粗体中文标题。适合美食、生活、教程类公众号，排出「贴纸手账」般轻松活泼的观感。

## 预览特征

- **粗墨线 + 块状偏移阴影** —— 标题、引用、代码块、表格、图片都是 3~4px 墨线描边配实心偏移阴影，而非模糊阴影
- **暖纸背景** —— `#fff6f7` 暖底 + 淡网格纹理
- **贴纸标题** —— `h1` 黄色整块贴纸居中，`h2` 浅绿贴纸块，`h3/h4` 彩色粗竖条 + 🍳 前缀
- **饱和点缀色** —— 绿 `#83c63f` / 红 `#e45f51` / 蓝 `#3f7df0` / 黄 `#ffd95c`
- **手绘列表** —— 无序列表方形墨点，有序列表黄底圆形编号贴纸
- **重点高亮** —— 加粗文字带黄色荧光笔底纹

## 使用方法

文颜提供两种导入方式：

### 方式一：导入外部 CSS（文颜 2.3+ / Windows 版 2.2+，推荐）

1. 打开文颜，进入主题选择菜单
2. 选择「导入外部主题」，选中本仓库的 [`wenyan-theme-cook-illustration.css`](./wenyan-theme-cook-illustration.css)
3. 自动转换为自定义主题，保存即可

### 方式二：手动创建

1. 主题菜单 →「创建新主题」
2. 将 [`wenyan-theme-cook-illustration.css`](./wenyan-theme-cook-illustration.css) 全部内容粘贴进左侧 CSS 编辑器
3. 右侧实时预览，确认后保存

## ⚠️ 关于 hover 效果

微信公众号会过滤 CSS `animation` 和 `:hover`。本主题的核心观感（墨线、偏移阴影、贴纸块、配色）全部为静态样式，发布后完整保留；任何交互态仅在文颜预览窗口可见，源码中以 `/* 仅预览 */` 标注。

## 移植说明

从 `cook-illustration-ui` skill（uni-app / SCSS token）移植时做了如下适配：

| 维度 | 原设计（uni-app） | 本主题（文颜） |
| --- | --- | --- |
| 根选择器 | `src/App.vue` 全局 token + `.cook-illo-*` 工具类 | 全部收拢到 `#wenyan` 作用域 |
| 单位 | `rpx`（移动端） | `px`（公众号图文） |
| 字体 | 系统字体 | 接入 `--sans-serif-font` / `--monospace-font` 变量 |
| 阴影 | `--cook-shadow-pop` 实心偏移 | 保持实心偏移，不用模糊阴影 |

详见 [AGENTS.md](./AGENTS.md)。

## 致谢与许可

- 设计来源：[MyCookLikeHOC · cook-illustration-ui](https://github.com/Moonofweisheng/MyCookLikeHOC/tree/main/.agents/skills/cook-illustration-ui)
- 目标工具：[文颜 WenYan](https://github.com/caol64/wenyan) by 路边的阿不
- 文颜自定义主题文档：<https://babyno.top/posts/2024/11/wenyan-supports-customized-themes/>

[MIT License](./LICENSE)。
