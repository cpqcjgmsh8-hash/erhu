# 二胡艺术数字民族志网站 - 建设计划

## 1. 项目概述

创建一个二胡艺术相关的展示网站，包含两大功能：
- **数字民族志记录**：研究二胡艺术的学术性页面
- **京作二胡制作技艺宣传**：非遗传承相关页面

## 2. 页面结构与跳转关系

```
首页(index.html)
├── 数字民族志(erhu-digital-ethnography.html)
│   ├── 背景意义(background-significance.html)
│   ├── 方法论(methodology.html)
│   ├── 文献综述(literature-review.html)
│   │   └── (研究结果按钮 → 6个子结果页面)
│   └── 传播路径分析(propagation-analysis.html)
│       ├── 关键词主题分析(keyword-analysis.html)
│       └── 认知网络分析(cognitive-network.html)
└── 京作二胡宣传(erhu-promotion.html)
    ├── 技艺介绍(technique-intro.html)
    ├── 传承人介绍(inheritors.html)
    │   ├── 第一次访谈(interview-1.html)
    │   └── 第二次访谈(interview-2.html)
    └── 实践演出(performances.html)
        ├── 第一次演出(performance-1.html)
        ├── 第二次演出(performance-2.html)
        └── 第三次演出(performance-3.html)
```

## 3. 技术方案

### 3.1 文件结构
```
d:\desktop\本基\new platform\code\
├── index.html (首页)
├── css/
│   └── style.css (统一样式)
├── pages/
│   ├── erhu-digital-ethnography.html (数字民族志总页)
│   ├── background-significance.html
│   ├── methodology.html
│   ├── literature-review.html
│   ├── propagation-analysis.html (传播路径总页)
│   ├── keyword-analysis.html
│   ├── cognitive-network.html
│   ├── erhu-promotion.html (宣传总页)
│   ├── technique-intro.html
│   ├── inheritors.html (传承人总页)
│   ├── interview-1.html
│   ├── interview-2.html
│   ├── performances.html (实践演出总页)
│   ├── performance-1.html
│   ├── performance-2.html
│   └── performance-3.html
└── images/ (图片目录，占位符)
```

### 3.2 样式规范

**配色方案**（仿照北京师范大学网站）：
- 主色(深蓝): `#003399` 或 `#1a4d80`
- 白色背景: `#FFFFFF`
- 文字黑色: `#333333`
- 浅灰辅助: `#f5f5f5`

**布局要求**：
- 导航栏：高度低，深蓝色背景，白色文字，悬浮左侧按钮
- 首页：顶部5张滚动图片 → 标题文字 → 各模块超链接
- 内容页：一级标题(深蓝居中) + 二级标题(黑粗居左) + 文字内容
- 所有页面可返回首页

**悬浮导航按钮**（仅2-10页面）：
- 位置：页面左侧，固定悬浮
- 内容：
  - 数字民族志子页面间切换（背景意义、方法论、文献综述、传播路径分析）
  - 宣传子页面间切换（技艺介绍、传承人介绍、实践演出）
- 样式：半透明背景

## 4. 实施步骤

### Step 1: 创建目录结构
- 创建 `css/` 目录
- 创建 `pages/` 目录
- 创建 `images/` 目录

### Step 2: 创建统一样式文件 (style.css)
- 导航栏样式
- 悬浮按钮样式
- 标题样式
- 布局容器样式

### Step 3: 创建首页 (index.html)
- 5张滚动图片占位符
- 文字介绍
- 各模块超链接

### Step 4: 创建数字民族志相关页面
- 页面2-6
- 页面6-1、6-2
- 悬浮导航按钮组1

### Step 5: 创建宣传相关页面
- 页面7-10
- 页面9-1、9-2
- 页面10-1、10-2、10-3
- 悬浮导航按钮组2

## 5. 验证清单
- [ ] 所有页面可正常打开
- [ ] 导航链接正确跳转
- [ ] 样式统一一致
- [ ] 悬浮按钮正常工作
