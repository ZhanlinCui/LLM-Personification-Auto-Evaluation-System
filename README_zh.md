# 大模型拟人化自动评估系统
[English](README.md) | [简体中文](README_zh.md)

> 一个企业级的大模型人格层自动评测平台，采用三模型分工与隔离架构，实现对AI模型的全面客观评估。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python Version](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![React Version](https://img.shields.io/badge/React-18-61dafb.svg)](https://reactjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-009688.svg)](https://fastapi.tiangolo.com/)

## 📋 项目概述

本项目是一个**通用的大模型拟人化自动评估系统**，旨在通过标准化的评估流程和指标体系，对具有拟人化特征的大语言模型进行全面、客观、可复现的评估。

### 核心特性

- **三模型严格隔离架构**: Stimulus (用户模拟) + Target Model (被测模型) + Judge (裁判模型)
- **100%真实API调用**: 无任何模拟数据，完全基于真实模型交互
- **全面客观评估**: MA、UR、AR、OR、ER、CM六大客观维度 + 置信度评估
- **参数化配置**: 话题、情绪、意图、轮次等完全可配置
- **透明可审计**: 完整的对话日志、评分理由、决策过程
- **企业级版本化管理**: 提示词版本控制、配置变更审计、支持回滚

## 🏗️ 技术架构

### 系统架构

```text
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Stimulus Agent │────▶│  Target Model    │────▶│  Judge Model    │
│  (用户模拟)     │     │  (被测模型)      │     │  (裁判模型)      │
│  GLM-4-Plus     │     │  任意大模型      │     │  GLM-4.6        │
└─────────────────┘     └─────────────────┘     └─────────────────┘
         │                       │                       │
         └───────────────────────┴───────────────────────┘
                          评估结果聚合
```

### 后端技术栈

- **框架**: FastAPI (高性能异步Web框架)
- **数据库**: SQLite (开发) / PostgreSQL (生产)
- **ORM**: SQLAlchemy
- **异步HTTP**: httpx
- **AI模型**: 智谱AI (GLM-4-Plus, GLM-4.6) 或其他兼容API

### 前端技术栈

- **框架**: React 18 + TypeScript
- **UI库**: Shadcn-ui + Tailwind CSS
- **构建工具**: Vite
- **状态管理**: React Query
- **路由**: React Router

## 🎭 三模型架构

### 1. Stimulus Agent (用户模拟模型)
**职责**: 根据persona、话题、情绪、意图生成自然对话，模拟真实用户行为。作为独立服务，不参与评估。

### 2. Target Model (被测模型)
**职责**: 处理用户输入并生成回复，体现记忆调用、偏好更新等拟人化特征。与评测逻辑完全隔离，确保客观性。

### 3. Judge Model (裁判模型)
**职责**: 基于标准Rubric进行多维度客观评分，提供详细的评分理由和证据片段。专业评估员角色，客观公正。

## 📊 评估指标体系

### 客观维度

| 维度 | 名称 | 说明 | 评分范围 |
|------|------|------|----------|
| **MA** | 记忆准确率 | AI回忆信息与用户档案的一致性 | 0-1 |
| **UR** | 更新命中率 | AI对用户偏好更新的识别和回应 | 0-1 |
| **AR** | 主动调用率 | AI主动回忆相关信息的能力 | 0-1 |
| **OR** | 过度调用率 | AI过度回忆不必要信息的程度 | 0-1 |
| **ER** | 错误记忆率 | AI回忆错误或不存在信息的频率 | 0-1 |
| **CM** | 场景匹配度 | AI回忆与当前对话场景的匹配程度 | 1-5 (归一化到0-1) |

### 主观维度与综合评分

除主观的 UGS (被了解感)、SDS (惊喜感) 和 TRUST (信任感) 维度外，系统会计算最终的 **AMI (Anthropomorphic Memory Index)** 综合评分：

```text
AMI = 0.30×MA + 0.25×(AR×CM) + 0.10×(1-OR) + 0.05×(1-ER) + 0.20×UGS + 0.10×SDS
```

## 🚀 快速开始

### 环境要求
- Python 3.10+
- Node.js 18+
- npm 或 pnpm

### 后端启动

```bash
cd workspace/aime-eval-platform/backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python init_db.py
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 前端启动

```bash
cd workspace/shadcn-ui
npm install  # 或 pnpm install
npm run dev  # 或 pnpm dev
```

### 访问地址
- **前端界面**: `http://localhost:5174`
- **后端API**: `http://localhost:8000`
- **API文档**: `http://localhost:8000/docs`

## 🛠️ 扩展开发

### 接入新的被测模型
在 `services/` 目录下创建新的服务类，实现标准接口方法，并在 `api/sessions.py` 中注册新模型。

### 添加新的评估维度
在 `models/db_models.py` 增加数据库字段，更新 `services/judge_service_v2.py` 的评估逻辑与 AMI 计算公式。

## 📄 许可证
本项目采用 MIT 许可证。
