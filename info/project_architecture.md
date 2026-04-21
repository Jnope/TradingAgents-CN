# TradingAgents-CN 项目架构

## 项目概况

**TradingAgents-CN** 是基于开源 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) 的中文增强版，定位为多智能体与大模型股票分析学习平台，支持A股/港股/美股的分析，仅供学习研究用途。

- **版本**: v1.0.0-preview
- **许可证**: 混合许可证（开源部分 Apache 2.0 + 专有部分需商业授权）
- **Python**: 3.10+

## 技术栈

### 后端
- **框架**: FastAPI + Uvicorn
- **数据库**: MongoDB (主存储) + Redis (缓存/队列/实时推送)
- **认证**: JWT (PyJWT + bcrypt)
- **任务调度**: APScheduler (AsyncIOScheduler)
- **异步**: asyncio, motor (async MongoDB driver)
- **SSE/WebSocket**: sse-starlette, FastAPI WebSocket

### 前端
- **框架**: Vue 3 + TypeScript
- **UI库**: Element Plus
- **路由**: Vue Router (history mode)
- **状态管理**: Pinia (stores: app, auth, notifications)
- **HTTP**: Axios (封装在 api/request.ts)
- **进度条**: NProgress

### 部署
- **容器化**: Docker + Docker Compose (支持 amd64 + arm64)
- **反向代理**: Nginx
- **CI/CD**: GitHub Actions

## 核心模块结构

### 1. `tradingagents/` — AI分析核心库（开源部分）
多智能体协作分析引擎，基于 LangGraph 构建：

- **`agents/`** — 智能体定义
  - `analysts/`: 基本面分析师(fundamentals)、市场分析师(market)、新闻分析师(news)、社交媒体分析师(social_media)、A股分析师(china_market)
  - `researchers/`: 看多研究员(bull)、看空研究员(bear)
  - `risk_mgmt/`: 激进辩手(aggressive)、保守辩手(conservative)、中立辩手(neutral)
  - `managers/`: 研究经理(research)、风险经理(risk)
  - `trader/`: 交易决策(trader)
  - `utils/`: 工具集(Toolkit)、状态管理(AgentState/InvestDebateState/RiskDebateState)、记忆系统(FinancialSituationMemory)

- **`graph/`** — LangGraph 工作流
  - `trading_graph.py`: 主图构建，支持多provider LLM创建
  - `setup.py`: 图节点设置(GraphSetup)
  - `conditional_logic.py`: 条件逻辑(ConditionalLogic)
  - `propagation.py`: 传播(Propagator)
  - `reflection.py`: 反思(Reflector)
  - `signal_processing.py`: 信号处理(SignalProcessor)

- **`dataflows/`** — 数据获取层
  - `providers/china/`: A股数据源 — AKShare, Tushare, BaoStock
  - `providers/us/`: 美股数据源 — YFinance, Finnhub, AlphaVantage
  - `providers/hk/`: 港股数据源
  - `news/`: 新闻数据 — 中文财经、Google News、Reddit
  - `cache/`: 多级缓存(文件/DB/MongoDB/自适应)
  - `technical/`: 技术指标(stockstats)

- **`llm_adapters/`** — LLM适配器
  - OpenAI兼容基座(openai_compatible_base)
  - DashScope(阿里通义)适配器
  - Google AI适配器
  - DeepSeek适配器

- **`config/`** — 配置管理
  - 数据库配置(database_config/manager)、MongoDB存储
  - Tushare配置、Provider配置、运行时设置

### 2. `app/` — FastAPI后端（专有部分）
企业级Web API服务：

- **`core/`**: 配置(Settings/Pydantic)、数据库连接、日志、Redis、限流、启动验证
- **`routers/`**: 30+ REST API路由模块（analysis, auth, screening, queue, sse, stocks, favorites, config, reports, database, scheduler, notifications, websocket等）
- **`services/`**: 业务逻辑层
  - 分析服务(analysis_service/simple_analysis_service)
  - 认证(auth_service/user_service)
  - 数据源同步(basics_sync/multi_source_basics_sync)
  - 股票筛选(screening_service/enhanced_screening_service/database_screening_service)
  - 自选股(favorites_service)、标签(tags_service)
  - 队列(queue_service)、通知(notifications_service/websocket_manager)
  - 配置(config_service/config_provider)
  - 行情(quotes_service/quotes_ingestion_service)
  - 报告、财务数据、新闻、社交媒体、缓存、操作日志等
- **`worker/`**: 后台数据同步Worker
  - Tushare/AKShare/BaoStock 各自的同步服务
  - 港股/美股数据服务
  - 分析Worker(analysis_worker)
  - 新闻/财务数据同步
- **`models/`**: 数据模型(MongoDB ODM)
- **`schemas/`**: 请求/响应Schema
- **`middleware/`**: 错误处理、操作日志、请求ID、限流

### 3. `frontend/` — Vue 3前端（专有部分）
页面路由和功能模块：

- `/dashboard` — 仪表板首页
- `/analysis/single` — 单股分析
- `/analysis/batch` — 批量分析
- `/screening` — 股票筛选
- `/favorites` — 自选股管理
- `/stocks/:code` — 个股详情
- `/tasks` — 任务中心(队列/历史)
- `/reports` — 分析报告(含Token统计)
- `/paper` — 模拟交易
- `/learning` — 学习中心(AI基础/提示词/模型/多智能体原理等)
- `/settings` — 设置(配置管理/数据库/缓存/日志/同步/定时任务/使用统计)
- `/login` — 登录页

### 4. 其他重要目录
- `config/` — 配置文件
- `data/` — 数据存储(分析结果/报告)
- `docs/` — 文档(架构/API/部署/开发等)
- `scripts/` — 运维脚本(部署/调试/迁移/验证等)
- `tests/` — 测试(单元/集成/系统)
- `docker/` — Docker相关配置
- `nginx/` — Nginx配置

## 数据流架构

1. **用户请求** → Vue前端 → FastAPI API
2. **分析流程**: API → analysis_service → trading_graph(LangGraph) → 多智能体协作(LLM+数据)
3. **数据获取**: dataflows/providers → AKShare/Tushare/BaoStock/YFinance/Finnhub → MongoDB缓存
4. **实时通知**: 后端 → SSE/WebSocket → 前端
5. **定时同步**: APScheduler → Worker → 数据源API → MongoDB

## 支持的LLM Provider

OpenAI, Anthropic, Google Gemini, DashScope(通义千问), DeepSeek, 及任意OpenAI兼容端点

## 支持的市场和数据源

- **A股**: AKShare(默认), Tushare, BaoStock
- **港股**: 按需获取+缓存模式
- **美股**: YFinance, Finnhub, AlphaVantage (按需获取+缓存模式)
