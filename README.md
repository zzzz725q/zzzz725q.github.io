# DROP. 潮品发售页
在线网址:https://zzzz725q.github.io/

一个静态的暗黑风潮流电商落地页，基于纯 HTML + CSS 实现（无 JavaScript）。

## 项目结构

```text
final/
├── index.html   # 页面结构与内容
├── style.css    # 样式、布局与动画
└── readma.md    # 项目说明
```

## 页面内容

- 顶部公告栏与吸顶导航
- Hero 主视觉轮播（通过 radio 切换，纯 CSS 实现）
- 跑马灯宣传条
- 新品发售商品区（支持按分类筛选：全部/球鞋/外套/上衣/配饰）
- 发售日历
- 品牌墙
- 购物袋弹层与页脚

## 本地预览

直接用浏览器打开 `index.html` 即可：

```bash
# Windows
start index.html
```

或在编辑器中使用 Live Server 打开。

## 技术说明

- 纯静态页面，无构建依赖
- 使用 CSS 变量统一主题色（暗色底 + 酸性绿强调色）
- 使用 radio + CSS 选择器实现轮播与筛选交互
- 商品/装饰图形主要由 CSS 绘制
