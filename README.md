# bytebot_changed 智能桌面助手系统

## 项目简介

bytebot_changed 是一个跨平台智能助手系统，通过自然语言处理（NLP）理解用户指令，自动执行任务，如日程安排、邮件处理、文档管理等。

## 项目来源与维护说明

本项目（bytebot_changed）基于 GitHub 开源项目 bytebot 的最后可用版本进行二次维护。由于原始项目已长期停止维护（依赖过期、部分接口/启动流程在新环境下不可用等），我们在其基础上进行了修正与增强，并将可运行版本同步维护到我们的 GitHub 仓库（仓库名：bytebot_changed）。

我们在原项目基础上的主要调整（概述）包括：

- 依赖与启动流程梳理：补全/修正运行所需的依赖与启动命令，降低“装不上、跑不起来”的概率。
- 服务可用性修复：对关键接口、路径与配置加载进行修正，使核心服务能够稳定启动与自检。
- 视觉 Agent 结构升级：新增“视觉解析（OmniParser）- 规划（VLM）- 执行（工具/API）”的分层结构，使系统能够完成更复杂的视觉 Agent 任务，并同时支持本地模型推理与各类云端/第三方接口的 API 执行。
- 交互层体验改进：优化前端/交互文案与错误提示，减少用户在异常情况下的操作成本。
- 文档与结构整理：统一项目命名与文档口径，补充快速开始与目录结构说明。

## 系统架构

系统采用微服务架构，支持双模式设计：

- **模式一: 稳定核心服务** - 负责任务调度、外部API集成、核心数据管理
- **模式二: 敏捷交互智能** - 负责自然语言理解、对话管理、用户界面

## 主要功能

- 自然语言指令解析
- 多轮对话管理
- 任务调度与执行
- 外部系统集成（邮件、日历、文档等）
- 知识图谱支持

## 快速开始

### 安装依赖

```bash
pip install -r requirements.txt
```

### 启动服务

```bash
python -m omnitool.omniparserserver.smartdesk_server
```

### API 接口

- `POST /parse/` - 解析图像内容
- `GET /probe/` - 服务健康检查

## 项目结构

```
smartdesk/
├── smartdesk.md              # 设计文档
├── util/
│   ├── smartdesk_parser.py   # 智能解析器
│   ├── utils.py              # 工具函数
│   └── box_annotator.py      # 框标注工具
├── omnitool/
│   └── omniparserserver/
│       └── smartdesk_server.py  # 主服务器
└── eval/                     # 评估模块
```

## 技术栈

- **后端**: FastAPI, Python
- **AI模型**: YOLO, Florence2
- **部署**: Docker, Kubernetes
- **数据库**: PostgreSQL, GraphDB

## 开发团队

- **作者**: 吴佳俊
- **日期**: 2026年11月29日

## 许可证

本项目采用 MIT 许可证。
