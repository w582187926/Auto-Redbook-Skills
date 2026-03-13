# Auto-Redbook-Skills - 小红书自动化创作工具

一个功能完整的小红书自动化创作和发布工具，支持AI生成内容、多主题图片卡片生成、浏览器自动化发布等功能。

## ✨ 功能特性

### 🎨 图片卡片生成
- 支持8套精美的内置主题样式
- 自动生成封面图+多张内容卡片
- 支持自定义主题、颜色、字体
- 完美适配小红书1080x1440尺寸要求

### 📝 内容生成
- 支持根据主题自动生成小红书标题和正文
- 自动生成符合小红书风格的文案和标签
- 支持自定义内容结构和风格

### 🚀 自动化发布
- 浏览器自动化发布，无需手动操作
- 支持私密/公开发布设置
- 自动校验标题字数、内容格式
- 支持批量发布

## 📦 安装

### 环境要求
- Python 3.8+
- Node.js 16+ (可选，使用JavaScript版本需要)

### 安装依赖
```bash
# 安装Python依赖
pip install -r requirements.txt

# 安装playwright浏览器
playwright install chromium

# 安装Node.js依赖(可选)
npm install
```

## 🚀 快速开始

### 1. 生成小红书图片卡片
```bash
# 使用Python版本
python scripts/render_xhs.py your_content.md -t playful-geometric -o ./output/

# 使用JavaScript版本
node scripts/render_xhs.js your_content.md -t playful-geometric -o ./output/
```

### 2. 内容格式说明
创建一个markdown文件，格式如下：
```markdown
---
emoji: "⚠️"
title: "笔记标题"
subtitle: "笔记副标题"
---

# 第一部分标题
内容正文...

## 第二部分标题
内容正文...
```

### 3. 支持的主题
- `default` 默认主题
- `playful-geometric` 活泼几何（推荐）
- `neo-brutalism` 新粗野主义
- `botanical` 植物风
- `retro` 复古风
- `professional` 商务风
- `sketch` 手绘风
- `terminal` 终端风

### 4. 自动化发布
```bash
python scripts/publish_xhs.py --content your_content.md --images ./output/ --private
```

参数说明：
- `--content` 笔记内容markdown文件
- `--images` 图片目录
- `--private` 私密发布（可选）

## 📁 目录结构
```
Auto-Redbook-Skills/
├── assets/             # 模板和资源文件
│   ├── cover.html      # 封面模板
│   ├── card.html       # 内容卡片模板
│   ├── styles.css      # 通用样式
│   └── themes/         # 主题样式
├── scripts/            # 核心脚本
│   ├── render_xhs.py   # Python版本图片生成
│   ├── render_xhs.js   # JavaScript版本图片生成
│   └── publish_xhs.py  # 自动化发布脚本
├── README.md           # 使用说明
├── requirements.txt    # Python依赖
├── package.json        # Node.js依赖
└── env.example.txt     # 环境变量示例
```

## 🎯 使用示例

### 生成黑鹿河徒步攻略
```bash
python scripts/render_xhs.py examples/heiluhe.md -t playful-geometric -o ./output/
```

生成的文件：
- `cover.png` 封面图
- `card_1.png` 内容卡片1
- `card_2.png` 内容卡片2
- ...

## ⚙️ 配置说明
复制`env.example.txt`为`.env`，按需配置：
```env
# 小红书Cookie（可选，浏览器自动化发布不需要）
XHS_COOKIE=your_cookie

# 默认配置
DEFAULT_THEME=playful-geometric
DEFAULT_OUTPUT_DIR=./output
```

## 📝 注意事项
1. 小红书标题最多20字，超出会自动截断
2. 浏览器自动化发布需要先登录小红书账号
3. 建议使用私密模式测试发布功能
4. 遵守小红书社区规范，不要发布违规内容

## 🤝 贡献
欢迎提交Issue和PR！

## 📄 许可证
MIT License