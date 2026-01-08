# CourseAssistant - 智能课堂笔记助手

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-lightgrey.svg)](https://github.com)

> 专为澳洲大学中国留学生设计的智能课堂笔记助手，支持实时英中对照转录、AI智能摘要和多格式导出。

---

## ✨ 核心功能

- **🎙️ 实时语音识别**: 基于OpenAI Whisper，准确识别课堂英语
- **🌏 中英对照翻译**: 实时翻译并双语显示，消除语言障碍
- **🤖 AI智能摘要**: 自动生成课程大纲、提取知识点
- **🎵 录音回放编辑**: 音频与文字时间轴同步，支持注释和高亮
- **📤 多格式导出**: 支持PDF、Word、Markdown、HTML格式
- **💾 本地存储**: 数据完全本地化，保护隐私

---

## 🖼️ 应用截图

_开发中..._

---

## 📋 系统要求

### 最低配置
- **操作系统**: Windows 10/11 或 macOS 11+
- **处理器**: Intel Core i5 或同等性能
- **内存**: 8GB RAM
- **磁盘空间**: 500MB可用空间
- **网络**: 需要互联网连接(用于API调用)

### 推荐配置
- **内存**: 16GB RAM
- **麦克风**: 外置麦克风(线下课堂)
- **网络**: 稳定的高速网络连接

---

## 🚀 快速开始

### 1. 安装

#### Windows
```bash
# 下载安装包
# CourseAssistant-Setup-1.0.0.exe

# 双击安装
```

#### macOS
```bash
# 下载DMG文件
# CourseAssistant-1.0.0.dmg

# 拖拽到Applications文件夹
```

### 2. 配置API密钥

首次启动需要配置以下API密钥:

1. **OpenAI API Key** (必需)
   - 访问 [OpenAI Platform](https://platform.openai.com/api-keys)
   - 创建新的API密钥
   - 在应用设置中填入

2. **DeepL API Key** (必需)
   - 访问 [DeepL API](https://www.deepl.com/pro-api)
   - 注册免费或付费账户
   - 在应用设置中填入

### 3. 开始使用

```
1. 新建课程 → 输入课程代码和名称
2. 新建课堂笔记 → 选择音频源(系统音频/麦克风)
3. 点击录制 → 实时查看双语字幕
4. 课堂结束 → 自动生成摘要
5. 编辑完善 → 导出笔记
```

---

## 🛠️ 开发指南

### 技术栈
- **框架**: Electron 28 + React 18 + TypeScript 5
- **UI**: Ant Design 5 + Tailwind CSS
- **状态管理**: Zustand
- **数据库**: SQLite (better-sqlite3 + Drizzle ORM)
- **构建工具**: Vite + electron-builder

### 本地开发

#### 前置要求
- Node.js 20.x
- pnpm 8.x (推荐)

#### 克隆项目
```bash
git clone https://github.com/yourusername/courseassistant.git
cd courseassistant
```

#### 安装依赖
```bash
pnpm install
```

#### 环境配置
```bash
# 复制环境变量模板
cp .env.example .env

# 编辑.env文件，填入你的API密钥
OPENAI_API_KEY=sk-xxxxx
DEEPL_API_KEY=xxxxx
```

#### 运行开发服务器
```bash
# 启动Vite开发服务器 + Electron
pnpm dev
```

#### 构建应用
```bash
# 构建生产版本
pnpm build

# 打包应用
pnpm package

# 构建并打包(Windows)
pnpm build:win

# 构建并打包(macOS)
pnpm build:mac
```

---

## 📁 项目结构

```
courseAssistant/
├── electron/              # Electron主进程
│   ├── main.ts           # 主进程入口
│   ├── preload.ts        # 预加载脚本
│   ├── services/         # 后端服务
│   │   ├── AudioService.ts
│   │   ├── WhisperService.ts
│   │   ├── TranslateService.ts
│   │   ├── AIService.ts
│   │   └── ExportService.ts
│   └── database/         # 数据库
│       ├── schema.ts
│       └── db.ts
├── src/                  # React前端
│   ├── pages/           # 页面组件
│   ├── components/      # 通用组件
│   ├── stores/          # Zustand状态
│   ├── hooks/           # 自定义Hooks
│   └── utils/           # 工具函数
├── public/              # 静态资源
├── docs/                # 文档
│   ├── 需求文档.md
│   └── 技术架构文档.md
└── package.json
```

---

## 🧪 测试

```bash
# 运行单元测试
pnpm test

# 运行测试(带覆盖率)
pnpm test:coverage

# E2E测试
pnpm test:e2e
```

---

## 📊 API成本估算

基于每周5节课，每节1.5小时的使用量:

| 服务 | 月度成本 |
|------|---------|
| OpenAI Whisper API | ~$10.80 |
| DeepL Translation | ~$25.00 |
| OpenAI GPT-4o | ~$0.40 |
| **总计** | **~$36.20** |

**成本优化建议**:
- 使用本地缓存减少重复翻译
- 批量处理API请求
- 使用GPT-4o-mini替代GPT-4o(摘要功能)

---

## 🔒 隐私和安全

- ✅ 所有录音和笔记数据完全本地存储
- ✅ API密钥加密存储在本地
- ✅ 不上传任何课程内容到第三方服务器
- ✅ 仅通过官方API进行语音识别和翻译
- ⚠️ 请遵守所在大学的录音政策和版权规定

---

## 🗺️ 开发路线图

### v1.0 (当前)
- [x] 实时语音识别和翻译
- [x] 录音回放和编辑
- [x] AI智能摘要
- [x] 多格式导出

### v1.1 (计划中)
- [ ] 图片/PPT OCR识别
- [ ] 移动端同步查看
- [ ] 多语言支持(日语、韩语)
- [ ] 自定义翻译术语库

### v2.0 (未来)
- [ ] AI学习助手(问答、测验)
- [ ] 云端同步(可选)
- [ ] 团队协作功能
- [ ] 社区分享平台

---

## 🤝 贡献指南

欢迎贡献代码! 请遵循以下步骤:

1. Fork本仓库
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开Pull Request

请确保:
- 代码通过ESLint检查
- 添加必要的测试
- 更新相关文档

---

## 📝 许可证

本项目采用 [MIT License](LICENSE) 许可证。

---

## 💬 联系方式

- **问题反馈**: [GitHub Issues](https://github.com/yourusername/courseassistant/issues)
- **功能建议**: [GitHub Discussions](https://github.com/yourusername/courseassistant/discussions)
- **电子邮件**: support@courseassistant.com

---

## 🙏 致谢

- [OpenAI Whisper](https://openai.com/research/whisper) - 语音识别技术
- [DeepL](https://www.deepl.com/) - 翻译服务
- [Electron](https://www.electronjs.org/) - 跨平台桌面应用框架
- [React](https://react.dev/) - UI框架

---

**Made with ❤️ for international students in Australia**
