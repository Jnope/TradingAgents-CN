目标：
构建团队共用服务，服务后台由java后端（认证+API提供）和llm服务构成；
希望llm服务能做到：
  根据后端配置，定时调用tradingagents内不同分析功能；
  将分析结果存储于指定数据库；
  在接收用户查询时，识别用户意图，如 给出股票xxx最近基本面分析结果，当数据库存在时，返回数据库结果，否则执行分析、存库和返回；
  不同用户对同一股票分析，不会重复分析；
修改tradingagents模块至可由本地claude code等调用的模块，本地调用不存表，和原生一样输出文件；

要求：
判断是否能够实现；
给出本服务需要修改哪些功能；
本服务需要新增哪些功能；
llm服务目前只提供大模型问答和complete接口，需要实现哪些；
llm服务要怎么使用当前项目；

# LLM 服务改造方案分析

## 一、可行性判断：完全可以实现

当前项目已具备 90%+ 的基础设施，核心分析引擎 `TradingAgentsGraph` 本身就是可编程调用的 Python 模块，FastAPI 后端已有完整的任务调度、结果存储、进度推送机制。改造为"Java后端 + LLM服务"架构，主要工作是**拆分、解耦和新增中间层**，而非从零构建。

---

## 二、需要修改的现有功能

### 2.1 tradingagents 核心模块 — 增加本地调用模式

| 文件 | 修改内容 | 说明 |
|------|---------|------|
| `tradingagents/graph/trading_graph.py` | `propagate()` 增加参数 `store_result=True`（默认True） | 当 `store_result=False` 时，跳过 `_log_state()` 写文件之外的所有数据库写入，与原生行为一致仅输出文件 |
| `tradingagents/graph/trading_graph.py` | 构造函数增加参数 `skip_db_init=False` | 当 `skip_db_init=True` 时，跳过 MongoDB 初始化，使模块可在无 DB 环境下独立运行 |
| `tradingagents/config/config_manager.py` | 所有 DB 操作增加 `if not self._skip_db` 守卫 | 使本地调用（如 Claude Code）无需 MongoDB 即可使用 |
| `tradingagents/__init__.py` | 导出 `TradingAgentsGraph` | 当前顶层未导出，本地调用需 `from tradingagents.graph.trading_graph import TradingAgentsGraph`，不够直观 |
| `pyproject.toml` | 入口点 `tradingagents = "main:main"` 需修复 | 当前 `main.py` 没有 `main()` 函数，入口不可用 |

### 2.2 app 服务层 — 拆分与解耦

| 文件 | 修改内容 | 说明 |
|------|---------|------|
| `app/services/simple_analysis_service.py` | 去除对 `app.core.config` / `app.services.config_provider` 的硬依赖 | 改为接受配置参数注入，使 LLM 服务可独立使用分析能力 |
| `app/services/simple_analysis_service.py` | `_run_analysis_sync()` 结果返回结构化数据 | 当前结果散落在多处（MongoDB写入、内存更新、Redis进度），需统一返回 |
| `app/services/analysis_service.py` | 合并或废弃 | 与 SimpleAnalysisService 功能重叠，应统一为一个服务 |
| `app/services/memory_state_manager.py` | 增加可选的 DB 写入开关 | 本地调用模式下不需要内存状态管理 |
| `app/routers/analysis.py` | 认证逻辑改为可插拔 | 当前硬绑定 `get_current_user`（JWT），需支持 Java 后端转发的请求认证（如 API Key / 内部签名） |

---

## 三、需要新增的功能

### 3.1 分析去重服务（核心需求）

```python
# 新文件：app/services/analysis_dedup_service.py
class AnalysisDedupService:
    """分析任务去重服务"""

    def get_or_create_analysis(self, symbol, analysis_date, analysis_type, parameters_hash):
        """
        检查是否已有相同分析：
        1. 查询 analysis_reports 集合，按 symbol + date + type + parameters_hash 匹配
        2. 若存在且未过期（可配置TTL，如当天有效），直接返回已有结果
        3. 若不存在，创建新任务并执行
        4. 若正在执行中（状态 PROCESSING），返回 task_id 供等待
        """

    def generate_parameters_hash(self, parameters: dict) -> str:
        """根据分析参数生成唯一哈希，用于去重判断"""

    def check_analysis_freshness(self, symbol, analysis_type, max_age_hours=24) -> bool:
        """判断已有分析结果是否仍有效"""
```

**关键设计**：
- 去重键 = `symbol + analysis_date + analysis_type + parameters_hash`
- `analysis_reports` 集合需新增索引：`(symbol, analysis_date, analysis_type, parameters_hash)` 唯一索引
- 并发保护：使用 Redis 分布式锁 `analysis_lock:{symbol}:{date}:{type}`，同一股票同一时间只允许一个分析执行
- 有效期策略：可按分析类型配置（如基本面 24h，技术面 4h）

### 3.2 定时分析调度器

```python
# 新文件：app/services/scheduled_analysis_service.py
class ScheduledAnalysisService:
    """定时分析服务 - 由Java后端配置驱动"""

    def create_schedule(self, schedule_config: ScheduleConfig):
        """
        创建定时任务：
        - schedule_config 包含：cron表达式、股票列表、分析类型、参数模板
        - 将配置存入 MongoDB scheduled_analyses 集合
        - 注册到 APScheduler
        """

    def execute_scheduled_analysis(self, schedule_id: str):
        """
        执行定时分析：
        - 读取配置
        - 遍历股票列表，调用 AnalysisDedupService.get_or_create_analysis()
        - 结果自动存储（复用现有存储逻辑）
        """

    def update_schedule(self, schedule_id, config):
        """更新定时配置（由Java后端API调用）"""

    def delete_schedule(self, schedule_id):
        """删除定时任务"""
```

**依赖**：当前 `app/main.py` 已有 APScheduler 集成（用于数据同步），可直接复用。

### 3.3 用户意图识别服务（详细设计）

#### 3.3.1 整体架构

```
用户自然语言查询
       │
       ▼
┌──────────────────────────────────────┐
│         IntentService                │
│                                      │
│  1. 股票实体识别 → resolve_symbol()  │
│  2. 意图分类 → classify_intent()     │
│  3. 参数提取 → extract_params()      │
│                                      │
│  实现方式：LLM function calling      │
│  (一次调用完成 1+2+3)                │
└──────────────────────────────────────┘
       │
       ▼
  IntentResult (结构化)
       │
       ▼
┌──────────────────────────────────────┐
│         查询路由                      │
│                                      │
│  query_analysis  → 去重查库/执行分析  │
│  request_analysis → 直接执行分析      │
│  general_qa      → LLM 通用问答      │
│  unknown         → 追问澄清          │
└──────────────────────────────────────┘
```

#### 3.3.2 意图类型定义

| intent_type | 含义 | 示例查询 | 路由动作 |
|-------------|------|---------|---------|
| `query_analysis` | 查询已有分析结果 | "贵州茅台最近基本面分析结果" | 先查缓存，无则触发分析 |
| `request_analysis` | 请求执行新分析 | "帮我分析一下比亚迪" | 直接触发分析（跳过缓存检查） |
| `general_qa` | 通用股市问答 | "什么是市盈率？" | LLM 直接回答 |
| `stock_info` | 查询股票基本信息 | "茅台今天涨了多少" | 查询行情数据 |
| `unknown` | 无法识别 | "你好" | 返回帮助提示或追问 |

#### 3.3.3 数据模型

```python
# app/schemas/intent.py

from pydantic import BaseModel, Field
from typing import Optional
from enum import Enum

class IntentType(str, Enum):
    QUERY_ANALYSIS = "query_analysis"
    REQUEST_ANALYSIS = "request_analysis"
    GENERAL_QA = "general_qa"
    STOCK_INFO = "stock_info"
    UNKNOWN = "unknown"

class AnalysisType(str, Enum):
    FUNDAMENTALS = "fundamentals"
    MARKET = "market"
    NEWS = "news"
    SOCIAL = "social_media"
    FULL = "full"

class IntentResult(BaseModel):
    """意图识别结果"""
    intent_type: IntentType = Field(description="意图类型")
    symbol: Optional[str] = Field(default=None, description="股票代码，如600519")
    symbol_name: Optional[str] = Field(default=None, description="股票名称原文，如贵州茅台")
    analysis_type: Optional[AnalysisType] = Field(default=None, description="分析类型")
    analysis_date: Optional[str] = Field(default=None, description="分析日期，YYYY-MM-DD格式，默认今天")
    freshness_hours: Optional[int] = Field(default=24, description="结果新鲜度要求(小时)")
    confidence: float = Field(default=0.0, description="识别置信度 0-1")
    raw_query: str = Field(description="原始查询文本")

class QueryResponse(BaseModel):
    """查询响应"""
    intent: IntentResult
    status: str = Field(description="cached/processing/answered/clarify")
    data: Optional[dict] = Field(default=None, description="结果数据")
    task_id: Optional[str] = Field(default=None, description="分析任务ID(异步时)")
    message: Optional[str] = Field(default=None, description="提示信息")
```

#### 3.3.4 LLM Function Calling Schema

```python
# app/services/intent_service.py

INTENT_TOOL_SCHEMA = {
    "type": "function",
    "function": {
        "name": "parse_user_intent",
        "description": (
            "解析用户关于股票分析的查询意图。"
            "支持以下意图类型：\n"
            "- query_analysis: 用户想查看某只股票已有的分析结果\n"
            "- request_analysis: 用户要求对某只股票执行新的分析\n"
            "- general_qa: 通用股市/金融知识问答\n"
            "- stock_info: 查询股票行情/基本信息\n"
            "- unknown: 无法识别意图\n\n"
            "注意：\n"
            "- 如果用户提到股票名称而非代码，需同时识别出名称\n"
            "- 如果用户未指定分析类型，默认为 full（全面分析）\n"
            "- 如果用户说'看看'、'查一下'、'结果'，通常是 query_analysis\n"
            "- 如果用户说'分析'、'帮我看看'、'研究一下'，通常是 request_analysis"
        ),
        "parameters": {
            "type": "object",
            "properties": {
                "intent_type": {
                    "type": "string",
                    "enum": ["query_analysis", "request_analysis", "general_qa", "stock_info", "unknown"],
                    "description": "意图类型"
                },
                "symbol": {
                    "type": "string",
                    "description": "股票代码（6位数字），如600519。如果用户只提到名称无法确定代码，留空"
                },
                "symbol_name": {
                    "type": "string",
                    "description": "用户提到的股票名称或简称，如'贵州茅台'、'茅台'、'比亚迪'"
                },
                "analysis_type": {
                    "type": "string",
                    "enum": ["fundamentals", "market", "news", "social_media", "full"],
                    "description": "分析类型。fundamentals=基本面, market=技术面/市场, news=新闻, social_media=社交媒体, full=全面分析"
                },
                "analysis_date": {
                    "type": "string",
                    "description": "分析日期，YYYY-MM-DD格式。如果用户说'最近'或未指定，留空"
                },
                "freshness_hours": {
                    "type": "integer",
                    "description": "结果新鲜度要求(小时)。用户说'最新'建议24，'最近'建议48，未提及建议72"
                },
                "confidence": {
                    "type": "number",
                    "description": "识别置信度 0-1，低于0.5建议返回 unknown"
                }
            },
            "required": ["intent_type", "confidence"]
        }
    }
}
```

#### 3.3.5 核心实现

```python
# app/services/intent_service.py

from langchain_core.messages import HumanMessage, SystemMessage
from tradingagents.graph.trading_graph import create_llm_by_provider

class IntentService:
    """用户意图识别服务"""

    def __init__(self, config_service: ConfigService):
        self._config_service = config_service
        self._intent_llm = None  # 延迟初始化，避免启动时依赖LLM可用

    async def _get_intent_llm(self):
        """获取意图识别用的轻量LLM实例（延迟初始化+缓存）"""
        if self._intent_llm is not None:
            return self._intent_llm

        # 从 ConfigService 获取当前系统配置
        # 复用 quick_think_llm（低延迟低成本），不占用 deep_think_llm 资源
        config = await self._config_service.get_system_config()

        self._intent_llm = create_llm_by_provider(
            provider=config.get("llm_provider", "openai"),
            model=config.get("quick_think_llm", "gpt-4o-mini"),
            api_key=config.get("api_key"),
            base_url=config.get("backend_url"),
            temperature=0.0,  # 意图分类用0温度，确保输出稳定
        ).bind_tools([INTENT_TOOL_SCHEMA], tool_choice="parse_user_intent")
        # tool_choice 强制调用该 function，确保结构化输出

        return self._intent_llm

    async def parse_intent(self, user_query: str) -> IntentResult:
        """解析用户查询意图（主入口）"""

        # Step 1: LLM function calling 识别意图
        llm = await self._get_intent_llm()
        messages = [
            SystemMessage(content=self._build_system_prompt()),
            HumanMessage(content=user_query),
        ]

        try:
            response = await llm.ainvoke(messages)
            tool_call = response.tool_calls[0]
            args = tool_call["args"]
        except Exception as e:
            # LLM调用失败，降级为规则匹配
            args = self._fallback_rule_based(user_query)
            args["confidence"] = 0.3  # 规则匹配置信度较低

        intent = IntentResult(raw_query=user_query, **args)

        # Step 2: 股票名称 → 代码映射（如果LLM只识别出名称）
        if intent.symbol_name and not intent.symbol:
            intent.symbol = await self._resolve_symbol(intent.symbol_name)

        # Step 3: 低置信度时标记为 unknown
        if intent.confidence < 0.5:
            intent.intent_type = IntentType.UNKNOWN

        # Step 4: 填充默认值
        if intent.analysis_date is None:
            intent.analysis_date = datetime.now().strftime("%Y-%m-%d")
        if intent.analysis_type is None and intent.intent_type in (
            IntentType.QUERY_ANALYSIS, IntentType.REQUEST_ANALYSIS
        ):
            intent.analysis_type = AnalysisType.FULL

        return intent

    async def _resolve_symbol(self, name_or_code: str) -> Optional[str]:
        """
        股票名称/简称 → 标准代码映射

        策略：
        1. 如果已经是6位纯数字，直接返回
        2. 否则查询 MongoDB stocks 集合模糊匹配
        """
        import re
        if re.match(r"^\d{6}$", name_or_code):
            return name_or_code

        # 复用现有 stocks 数据（app/routers/stocks.py 已有搜索逻辑）
        db = get_database()
        stock = await db.stocks.find_one(
            {
                "$or": [
                    {"code": name_or_code},
                    {"name": name_or_code},
                    {"short_name": {"$regex": name_or_code, "$options": "i"}},
                ]
            },
            {"code": 1},
        )
        return stock["code"] if stock else None

    def _build_system_prompt(self) -> str:
        """构建意图识别的系统提示词"""
        return (
            "你是一个股票分析意图识别助手。你的任务是解析用户的自然语言查询，"
            "提取出结构化的分析请求信息。\n\n"
            "关键规则：\n"
            "1. 用户提到股票名称时，尽量识别出对应的代码。"
            "常见映射：贵州茅台=600519, 比亚迪=002594, 宁德时代=300750, "
            "中国平安=601318, 招商银行=600036, 腾讯=00700\n"
            "2. '看看结果'、'查一下'、'有没有分析' → query_analysis\n"
            "3. '帮我分析'、'研究一下'、'跑一下' → request_analysis\n"
            "4. 只提知识性问题如'什么是PE' → general_qa\n"
            "5. '今天涨跌'、'现在价格' → stock_info\n"
            "6. 无法确定时设 confidence < 0.5，系统会追问用户\n"
        )

    def _fallback_rule_based(self, query: str) -> dict:
        """
        规则降级：当 LLM 不可用时的简单正则匹配

        仅处理最常见模式，作为兜底方案
        """
        import re

        result = {
            "intent_type": "unknown",
            "symbol": None,
            "symbol_name": None,
            "analysis_type": None,
        }

        # 匹配6位股票代码
        code_match = re.search(r"(\d{6})", query)
        if code_match:
            result["symbol"] = code_match.group(1)

        # 匹配常见关键词
        if any(kw in query for kw in ["分析结果", "查一下", "看看", "有没有"]):
            result["intent_type"] = "query_analysis"
        elif any(kw in query for kw in ["分析", "研究", "跑一下", "评估"]):
            result["intent_type"] = "request_analysis"
        elif any(kw in query for kw in ["什么是", "怎么", "为什么", "解释"]):
            result["intent_type"] = "general_qa"

        # 匹配分析类型
        if "基本面" in query or "财务" in query:
            result["analysis_type"] = "fundamentals"
        elif "技术" in query or "走势" in query or "K线" in query:
            result["analysis_type"] = "market"
        elif "新闻" in query or "消息" in query:
            result["analysis_type"] = "news"

        return result
```

#### 3.3.6 不支持 Function Calling 的降级方案

部分国产模型（如早期通义千问、文心一言）可能不支持 function calling，需要降级：

```python
async def _parse_intent_json_mode(self, user_query: str) -> IntentResult:
    """
    降级方案：使用 JSON Mode 代替 Function Calling

    适用于不支持 tool_calls 但支持 response_format={"type": "json_object"} 的模型
    """
    llm = create_llm_by_provider(
        provider=config["llm_provider"],
        model=config["quick_think_llm"],
        api_key=config["api_key"],
        base_url=config["backend_url"],
        temperature=0.0,
        model_kwargs={"response_format": {"type": "json_object"}},
    )

    prompt = (
        f"请分析以下用户查询的意图，以JSON格式返回。\n"
        f"JSON字段：intent_type, symbol, symbol_name, analysis_type, "
        f"analysis_date, freshness_hours, confidence\n\n"
        f"用户查询：{user_query}\n\n"
        f"intent_type可选值：query_analysis, request_analysis, "
        f"general_qa, stock_info, unknown\n"
        f"analysis_type可选值：fundamentals, market, news, social_media, full"
    )

    response = await llm.ainvoke([HumanMessage(content=prompt)])
    import json
    args = json.loads(response.content)
    return IntentResult(raw_query=user_query, **args)
```

降级策略选择逻辑：
1. 优先尝试 function calling（最可靠，结构化输出有保证）
2. 若模型不支持 tool_calls（抛出异常），切换为 JSON Mode
3. 若 JSON Mode 也不支持，切换为规则匹配 `_fallback_rule_based()`

#### 3.3.7 查询路由实现

```python
# app/routers/llm_service.py 中 /llm/query 的处理逻辑

@router.post("/llm/query", response_model=QueryResponse)
async def handle_natural_language_query(request: QueryRequest):
    """自然语言查询入口（意图识别 + 智能路由）"""

    # Step 1: 意图识别
    intent = await intent_service.parse_intent(request.query)

    # Step 2: 按意图路由
    if intent.intent_type == IntentType.QUERY_ANALYSIS:
        # 查询已有结果 → 去重服务检查
        if not intent.symbol:
            return QueryResponse(
                intent=intent, status="clarify",
                message="请提供具体的股票代码或名称"
            )

        cached = await dedup_service.get_cached_result(
            symbol=intent.symbol,
            analysis_type=intent.analysis_type,
            max_age_hours=intent.freshness_hours,
        )
        if cached:
            return QueryResponse(
                intent=intent, status="cached", data=cached,
                message=f"返回{intent.symbol_name or intent.symbol}的"
                        f"{intent.analysis_type.value}分析缓存结果"
            )
        # 无缓存，触发分析
        task = await analysis_service.submit_analysis(
            symbol=intent.symbol,
            analysis_type=intent.analysis_type.value,
        )
        return QueryResponse(
            intent=intent, status="processing", task_id=task.id,
            message="未找到缓存结果，已开始执行分析"
        )

    elif intent.intent_type == IntentType.REQUEST_ANALYSIS:
        # 直接请求分析
        if not intent.symbol:
            return QueryResponse(
                intent=intent, status="clarify",
                message="请提供具体的股票代码或名称"
            )
        task = await analysis_service.submit_analysis(
            symbol=intent.symbol,
            analysis_type=intent.analysis_type.value,
        )
        return QueryResponse(
            intent=intent, status="processing", task_id=task.id,
            message=f"已开始分析{intent.symbol_name or intent.symbol}"
        )

    elif intent.intent_type == IntentType.GENERAL_QA:
        # 通用问答，直接用 LLM 回答
        answer = await chat_service.answer(request.query)
        return QueryResponse(
            intent=intent, status="answered", data={"answer": answer}
        )

    elif intent.intent_type == IntentType.STOCK_INFO:
        # 行情查询
        if not intent.symbol:
            return QueryResponse(
                intent=intent, status="clarify",
                message="请提供具体的股票代码或名称"
            )
        quote = await quotes_service.get_quote(intent.symbol)
        return QueryResponse(
            intent=intent, status="answered", data=quote
        )

    else:  # UNKNOWN
        return QueryResponse(
            intent=intent, status="clarify",
            message="抱歉，我无法理解您的问题。您可以尝试：\n"
                    "- 查看分析结果：'贵州茅台的基本面分析结果'\n"
                    "- 请求新分析：'帮我分析比亚迪'\n"
                    "- 股市知识：'什么是市盈率？'"
        )
```

#### 3.3.8 需要修改的现有文件

| 文件 | 修改内容 |
|------|---------|
| `app/core/config.py` | Settings 新增：`INTENT_MODEL: str = ""`（留空则用 quick_think_llm）、`INTENT_FALLBACK_ENABLED: bool = True` |
| `app/main.py` | 注册 `llm_service` 路由：`app.include_router(llm_router, prefix="/llm", tags=["LLM Service"])` |
| `app/services/simple_analysis_service.py` | `submit_analysis()` 增加 `analysis_type` 参数透传；`_run_analysis_sync()` 返回结构化结果而非散落多处 |
| `app/models/` | 新增 `IntentLog` 模型（可选，用于记录意图识别日志和准确率统计） |

#### 3.3.9 需要新增的文件

| 文件 | 作用 |
|------|------|
| `app/schemas/intent.py` | IntentResult、QueryRequest、QueryResponse 等数据模型 |
| `app/services/intent_service.py` | 意图识别核心服务（LLM function calling + 规则降级 + 股票名映射） |
| `app/routers/llm_service.py` | `/llm/query` 等API路由，含内部认证（区别于用户JWT） |
| `app/services/analysis_dedup_service.py` | 分析去重服务（与意图识别配合的缓存查询层） |

#### 3.3.10 配置项设计

```python
# app/core/config.py 中新增

class Settings(BaseSettings):
    # ... 现有配置 ...

    # 意图识别配置
    INTENT_MODEL: str = Field(
        default="",
        description="意图识别专用模型，留空则使用 quick_think_llm"
    )
    INTENT_FALLBACK_ENABLED: bool = Field(
        default=True,
        description="LLM不可用时是否启用规则匹配降级"
    )
    INTENT_CONFIDENCE_THRESHOLD: float = Field(
        default=0.5,
        description="意图识别置信度阈值，低于此值标记为unknown并追问用户"
    )

    # 内部服务认证
    LLM_SERVICE_API_KEY: str = Field(
        default="",
        description="Java后端调用LLM服务的内部API Key"
    )
```

#### 3.3.11 内部认证机制

```python
# app/routers/llm_service.py

from fastapi import Depends, HTTPException, Header
from app.core.config import settings

async def verify_internal_api_key(x_api_key: str = Header(...)):
    """内部服务认证 — 区别于用户JWT，用于Java后端→LLM服务的内部调用"""
    if x_api_key != settings.LLM_SERVICE_API_KEY:
        raise HTTPException(status_code=401, detail="Invalid internal API key")
    return True

# 所有 /llm/* 路由使用此依赖
router = APIRouter(dependencies=[Depends(verify_internal_api_key)])
```

#### 3.3.12 意图识别示例对照表

| 用户输入 | intent_type | symbol | symbol_name | analysis_type | freshness_hours |
|---------|-------------|--------|-------------|---------------|-----------------|
| "贵州茅台最近基本面分析结果" | query_analysis | 600519 | 贵州茅台 | fundamentals | 48 |
| "帮我分析一下比亚迪" | request_analysis | 002594 | 比亚迪 | full | 24 |
| "600519最新的技术面分析" | query_analysis | 600519 | - | market | 24 |
| "宁德时代新闻分析" | request_analysis | 300750 | 宁德时代 | news | 24 |
| "什么是市盈率" | general_qa | - | - | - | - |
| "茅台今天涨了多少" | stock_info | 600519 | 茅台 | - | - |
| "你好" | unknown | - | - | - | - |
| "对比亚迪和宁德时代做个全面分析" | request_analysis | 002594 | 比亚迪 | full | 24 |
| "看看平安银行有没有新分析" | query_analysis | 000001 | 平安银行 | full | 72 |

#### 3.3.13 与去重服务的协作流程

```
用户查询 "贵州茅台最近基本面分析结果"
         │
         ▼
   IntentService.parse_intent()
         │
         ▼
   IntentResult(
     intent_type=query_analysis,
     symbol=600519,
     analysis_type=fundamentals,
     freshness_hours=48
   )
         │
         ▼
   DedupService.get_cached_result(
     symbol="600519",
     analysis_type="fundamentals",
     max_age_hours=48
   )
         │
    ┌────┴────┐
    │         │
  有缓存    无缓存
    │         │
    ▼         ▼
  返回结果  提交分析任务
  status=   status=
  "cached"  "processing"
              │
              ▼
        AnalysisDedupService
        同时注册去重键
        (防止其他用户重复提交)
              │
              ▼
        SimpleAnalysisService
        .submit_analysis()
              │
              ▼
        TradingAgentsGraph
        .propagate()
              │
              ▼
        结果存库 + 返回
```

#### 3.3.14 实施步骤（意图识别部分）

1. **新建 `app/schemas/intent.py`** — 定义 IntentResult、QueryRequest、QueryResponse 模型
2. **新建 `app/services/intent_service.py`** — 实现 IntentService（function calling + 规则降级 + 股票名映射）
3. **修改 `app/core/config.py`** — 新增意图识别相关配置项
4. **新建 `app/services/analysis_dedup_service.py`** — 实现去重缓存查询
5. **新建 `app/routers/llm_service.py`** — 实现 `/llm/query` 路由及内部认证
6. **修改 `app/main.py`** — 注册 llm_service 路由
7. **修改 `app/services/simple_analysis_service.py`** — 统一结果返回格式，增加 analysis_type 透传
8. **编写测试** — 意图识别单元测试 + 端到端集成测试

### 3.4 LLM 服务 API 层（供 Java 后端调用）

```python
# 新文件：app/routers/llm_service.py
"""LLM服务专用API - 供Java后端内部调用"""

# --- 认证方式：API Key 或内部签名，区别于用户JWT ---

POST /llm/analyze
    """提交分析请求（自动去重）"""
    请求：{symbol, analysis_type, date, parameters}
    响应：{task_id, status, result?}  # 若已有结果直接返回

POST /llm/query
    """自然语言查询（意图识别 + 智能响应）"""
    请求：{query, user_id}
    响应：{intent, data}  # 根据意图返回分析结果或执行分析

GET  /llm/analysis/{symbol}/{analysis_type}
    """查询已有分析结果"""
    响应：{results: [...], has_fresh: bool}

GET  /llm/schedules
    """获取定时分析配置列表"""

POST /llm/schedules
    """创建定时分析配置"""

PUT  /llm/schedules/{schedule_id}
    """更新定时分析配置"""

DELETE /llm/schedules/{schedule_id}
    """删除定时分析配置"""

GET  /llm/tasks/{task_id}
    """查询任务状态"""

POST /llm/complete
    """LLM文本补全（已有接口，保留）"""

POST /llm/chat
    """LLM对话（已有接口，保留）"""
```

### 3.5 分析结果存储方案（详细设计）

#### 3.5.1 现状分析

当前分析结果采用**双写模式**：

| 存储位置 | 内容 | 格式 | 单次大小 |
|----------|------|------|---------|
| 本地文件 `data/analysis_results/{symbol}/{date}/reports/` | 分模块 Markdown 报告 | `.md` 文件 | 20~50KB (多文件) |
| MongoDB `analysis_reports` 集合 | 元数据 + reports Markdown 字典 + decision 结构体 | 单文档 | 20~50KB/条 |

**现有问题**：

1. **MongoDB 文档过大**：`reports` 字典存储原始 Markdown 文本，占文档 80%+ 体积，列表查询时需显式排除
2. **无索引**：`analysis_reports` 集合没有创建任何索引，按 symbol/date 查询全表扫描
3. **数据冗余**：Markdown 内容同时存在于文件和 MongoDB，维护一致性成本高
4. **查询模式不匹配**：意图识别核心查询是"有没有结果+是否过期"，只需元数据，不需要加载 Markdown 内容
5. **回退链路复杂**：结果查询接口设计了 5 级回退（内存→MongoDB→analysis_tasks→本地文件→state提取），增加代码复杂度

#### 3.5.2 方案对比

| 方案 | 描述 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|---------|
| **A: 现状优化** | 加索引，拆分 metadata/content 为两个集合 | 改动最小 | 大文档仍在 MongoDB，浪费 | <1万条，单机 |
| **B: 文件系统+元数据DB** (推荐) | Markdown 存文件，DB 只存结构化元数据 | 查询快、存储自然、改动适中 | 需管理文件与DB一致性 | 当前项目规模 |
| **C: 对象存储(MinIO/S3)+元数据DB** | Markdown 存 MinIO/S3 | 分布式、CDN、容量无限 | 新增基础设施、网络延迟 | 多节点、云原生 |
| **D: PostgreSQL 替代 MongoDB** | 结构化数据入 PG，Markdown 存 TEXT/文件 | ACID、全文检索 | 迁移成本大，项目已深度绑定 MongoDB | 需复杂聚合时 |

#### 3.5.3 推荐方案：文件系统 + 元数据 DB（方案B）

**核心思路**：Markdown 天然适合文件存储，DB 只存轻量元数据用于检索和去重判断。

```
改造前:
  MongoDB 文档 = 元数据 + reports(Markdown字典)    ← 20~50KB/条，一体式
  本地文件     = 分模块 .md 文件                    ← 已有

改造后:
  MongoDB 文档 = 元数据 + content_path              ← <2KB/条，瘦文档
  本地文件     = 分模块 .md 文件                    ← 不变
  查内容流程   = 先查 DB 拿 path → 读文件返回
```

#### 3.5.4 MongoDB 瘦文档结构

```python
# analysis_reports 集合 — 改造后文档结构
{
    # --- 标识 ---
    "analysis_id": "600519_20250727_001128",
    "stock_symbol": "600519",
    "stock_name": "贵州茅台",
    "market_type": "A股",

    # --- 分析参数 ---
    "analysis_date": "2025-07-27",
    "analysis_type": "full",              # 新增：分析类型标签
    "analysts": ["market", "fundamentals"],
    "research_depth": 1,
    "parameters_hash": "a1b2c3d4",        # 新增：参数哈希，用于去重

    # --- 结构化结论（小体积，可直接存DB）---
    "decision": {
        "action": "Buy",
        "confidence": 0.8,
        "risk_score": 0.6,
        "target_price": 1500.0,
        "reasoning": "..."
    },
    "recommendation": "买入",
    "confidence_score": 0.8,
    "risk_level": "中等",
    "summary": "文本摘要...",

    # --- 内容存储路径（替代 reports 字典）---
    "content_path": "/data/analysis_results/600519/2025-07-27",
    "report_modules": [                   # 新增：可用模块列表
        "market_report",
        "fundamentals_report",
        "investment_plan",
        "final_trade_decision",
        "bull_researcher",
        "bear_researcher"
    ],
    "total_file_size": 49200,             # 新增：总文件大小(字节)

    # --- 生命周期 ---
    "status": "completed",
    "source": "api",
    "task_id": "...",
    "created_at": ISODate("..."),
    "updated_at": ISODate("..."),
    "expires_at": ISODate("..."),         # 新增：过期时间

    # --- 统计 ---
    "execution_time": 0,
    "tokens_used": 0,
    "model_info": "Unknown",
    "performance_metrics": { ... }
}
```

**体积对比**：
- 改造前：20~50KB/条（含 reports Markdown）
- 改造后：<2KB/条（仅元数据 + decision）
- 缩减 **90%+**

#### 3.5.5 文件存储结构（保持现有不变）

```
data/analysis_results/{stock_symbol}/{date}/
├── reports/
│   ├── market_report.md
│   ├── fundamentals_report.md
│   ├── news_report.md
│   ├── investment_plan.md
│   ├── trader_investment_plan.md
│   └── final_trade_decision.md
├── analysis_metadata.json
└── message_tool.log
```

#### 3.5.6 内容读取服务

```python
# app/services/analysis_content_service.py

import os
from typing import Optional
from fastapi import HTTPException

class AnalysisContentService:
    """分析结果内容读取服务 — 统一文件读取入口"""

    def __init__(self, base_path: str = "data/analysis_results"):
        self.base_path = base_path

    async def get_report_content(
        self, content_path: str, module: str
    ) -> Optional[str]:
        """
        读取单个报告模块的 Markdown 内容

        Args:
            content_path: MongoDB 中存储的路径，如 /data/analysis_results/600519/2025-07-27
            module: 模块名，如 market_report, fundamentals_report
        Returns:
            Markdown 文本内容，文件不存在返回 None
        """
        file_path = os.path.join(content_path, "reports", f"{module}.md")
        if not os.path.exists(file_path):
            return None
        with open(file_path, "r", encoding="utf-8") as f:
            return f.read()

    async def get_all_reports(self, content_path: str) -> dict[str, str]:
        """读取该分析所有报告模块，返回 {module_name: markdown_content} 字典"""
        reports_dir = os.path.join(content_path, "reports")
        if not os.path.exists(reports_dir):
            return {}

        result = {}
        for filename in os.listdir(reports_dir):
            if filename.endswith(".md"):
                module = filename[:-3]  # 去掉 .md
                with open(os.path.join(reports_dir, filename), "r", encoding="utf-8") as f:
                    result[module] = f.read()
        return result

    async def get_report_as_dict(
        self, content_path: str, modules: list[str]
    ) -> dict[str, str]:
        """
        按指定模块列表读取内容，兼容旧接口返回格式

        用于替代原来从 MongoDB reports 字典直接取值的逻辑
        """
        result = {}
        for module in modules:
            content = await self.get_report_content(content_path, module)
            if content:
                result[module] = content
        return result

    def validate_content_path(self, content_path: str) -> bool:
        """校验路径合法，防止路径穿越攻击"""
        real_base = os.path.realpath(self.base_path)
        real_path = os.path.realpath(content_path)
        return real_path.startswith(real_base)
```

#### 3.5.7 存储写入改造

```python
# 修改 app/services/simple_analysis_service.py

# 改造前：_save_analysis_result_web_style() 将 reports 字典写入 MongoDB
# 改造后：reports 字典不再写入 MongoDB，改为只写元数据 + content_path

async def _save_analysis_result_web_style(self, state, task_info, ...):
    """保存分析结果（改造后）"""

    # Step 1: 写本地文件（保持不变）
    content_path = await self._save_modular_reports_to_data_dir(state, ...)

    # Step 2: 提取结构化元数据
    decision = self._extract_decision(state)
    report_modules = self._extract_report_module_names(state)  # 只取key列表

    # Step 3: 写入 MongoDB（瘦文档，不含 Markdown 内容）
    doc = {
        "analysis_id": f"{symbol}_{date_str}_{time_str}",
        "stock_symbol": symbol,
        "stock_name": stock_name,
        "analysis_date": date_str,
        "analysis_type": task_info.get("analysis_type", "full"),
        "parameters_hash": task_info.get("parameters_hash", ""),
        "decision": decision,
        "summary": self._extract_summary(state),
        "recommendation": decision.get("action"),
        "confidence_score": decision.get("confidence"),
        "risk_level": decision.get("risk_level"),
        "content_path": str(content_path),       # 替代 reports 字典
        "report_modules": report_modules,         # 替代 reports 的 key
        "total_file_size": self._calc_total_size(content_path),
        "status": "completed",
        "source": "api",
        "task_id": task_id,
        "expires_at": self._calc_expires_at(task_info),
        # ... 其他元数据字段
    }

    await db.analysis_reports.insert_one(doc)
```

#### 3.5.8 查询接口改造

```python
# 修改 app/routers/reports.py 和 app/routers/analysis.py

# --- 列表查询：无需改动 ---
# 现有列表查询已经排除 reports 字段，改造后文档更小，查询更快

# --- 详情查询：改造 ---
# 改造前：从 MongoDB 文档的 reports 字典取 Markdown
# 改造后：从 MongoDB 取 content_path + report_modules，再读文件

@router.get("/api/reports/{report_id}/detail")
async def get_report_detail(report_id: str):
    # 1. 查 MongoDB 元数据（瘦文档，天然快）
    report_doc = await db.analysis_reports.find_one(...)
    if not report_doc:
        raise HTTPException(404)

    # 2. 读取 Markdown 内容
    content_service = AnalysisContentService()
    content_path = report_doc.get("content_path", "")

    if content_path and content_service.validate_content_path(content_path):
        reports = await content_service.get_all_reports(content_path)
        report_doc["reports"] = reports  # 兼容旧接口格式

    return report_doc

# --- 单模块查询：改造 ---
@router.get("/api/reports/{report_id}/content/{module}")
async def get_report_module(report_id: str, module: str):
    report_doc = await db.analysis_reports.find_one(...)
    content_path = report_doc.get("content_path", "")

    content_service = AnalysisContentService()
    content = await content_service.get_report_content(content_path, module)
    if content is None:
        raise HTTPException(404, f"Module {module} not found")

    return {"module": module, "content": content}
```

#### 3.5.9 MongoDB 索引设计

```python
# app/core/database.py 启动时创建索引

async def create_analysis_indexes():
    """创建 analysis_reports 集合索引"""
    collection = db["analysis_reports"]

    await collection.create_indexes([
        # 主查询索引：按股票+日期+类型查（意图识别核心查询）
        IndexModel(
            [("stock_symbol", 1), ("analysis_date", -1), ("analysis_type", 1)],
            name="idx_symbol_date_type"
        ),
        # 去重唯一索引
        IndexModel(
            [("stock_symbol", 1), ("analysis_date", 1), ("analysis_type", 1),
             ("parameters_hash", 1)],
            name="idx_dedup_unique",
            unique=True
        ),
        # 列表排序索引
        IndexModel(
            [("created_at", -1)],
            name="idx_created_at"
        ),
        # 过期清理索引
        IndexModel(
            [("expires_at", 1)],
            name="idx_expires_at",
            expireAfterSeconds=0    # TTL 索引，自动删除过期文档
        ),
        # 任务关联索引
        IndexModel(
            [("task_id", 1)],
            name="idx_task_id"
        ),
    ])
```

#### 3.5.10 数据迁移

已有 MongoDB 数据（含 reports 字典）需要迁移：

```python
# scripts/migrate_analysis_storage.py

async def migrate():
    """将已有 analysis_reports 中的 reports 字典迁移到文件系统"""
    collection = db["analysis_reports"]

    # 查找所有含 reports 字段的文档
    cursor = collection.find({"reports": {"$exists": True}})
    count = 0

    async for doc in cursor:
        symbol = doc["stock_symbol"]
        date = doc["analysis_date"]
        content_path = f"data/analysis_results/{symbol}/{date}"
        reports = doc.get("reports", {})

        # 写文件
        reports_dir = os.path.join(content_path, "reports")
        os.makedirs(reports_dir, exist_ok=True)

        report_modules = []
        total_size = 0
        for module_name, content in reports.items():
            if isinstance(content, str) and len(content) > 10:
                file_path = os.path.join(reports_dir, f"{module_name}.md")
                with open(file_path, "w", encoding="utf-8") as f:
                    f.write(content)
                report_modules.append(module_name)
                total_size += len(content.encode("utf-8"))

        # 更新 MongoDB 文档：删除 reports 字典，添加新字段
        await collection.update_one(
            {"_id": doc["_id"]},
            {
                "$unset": {"reports": ""},
                "$set": {
                    "content_path": content_path,
                    "report_modules": report_modules,
                    "total_file_size": total_size,
                }
            }
        )
        count += 1

    print(f"迁移完成: {count} 条记录")
```

#### 3.5.11 向方案C（对象存储）平滑升级路径

当前采用方案B（本地文件系统），未来如需分布式部署，可平滑升级：

```python
# 定义抽象存储接口
class ContentStorage(Protocol):
    async def save(self, path: str, content: str) -> str: ...
    async def read(self, path: str) -> Optional[str]: ...
    async def delete(self, path: str) -> bool: ...

# 当前实现：本地文件系统
class LocalFileStorage(ContentStorage): ...

# 未来实现：MinIO/S3
class ObjectStorage(ContentStorage):
    """替换为 boto3/miniio SDK 即可，元数据 DB 无需改动"""
    ...
```

升级时只需：
1. 新增 `ObjectStorage` 实现类
2. 配置项切换 `CONTENT_STORAGE_TYPE=local|minio|s3`
3. `content_path` 字段语义从本地路径变为对象存储 key
4. 迁移脚本将文件上传到对象存储

MongoDB 元数据结构和查询逻辑**完全不需要改动**。

#### 3.5.12 需要修改的文件（存储改造部分）

| 文件 | 修改内容 |
|------|---------|
| `app/services/simple_analysis_service.py` | `_save_analysis_result_web_style()` 不再写入 reports 字典，改为写入 content_path + report_modules |
| `app/routers/reports.py` | 详情查询和模块查询改为从文件读取 Markdown 内容 |
| `app/routers/analysis.py` | `/analysis/tasks/{task_id}/result` 结果查询改为从文件读取 |
| `app/core/database.py` | 启动时创建 analysis_reports 集合索引 |
| `app/core/config.py` | 新增 `ANALYSIS_CONTENT_BASE_PATH`、`CONTENT_STORAGE_TYPE` 配置 |

#### 3.5.13 需要新增的文件（存储改造部分）

| 文件 | 作用 |
|------|------|
| `app/services/analysis_content_service.py` | 统一的文件内容读取服务，含路径校验、模块读取、兼容旧格式 |
| `scripts/migrate_analysis_storage.py` | 已有数据迁移脚本：MongoDB reports → 文件系统 |

### 3.6 数据库新增集合

| 集合名 | 用途 | 关键字段 |
|--------|------|---------|
| `scheduled_analyses` | 定时分析配置 | `schedule_id, cron, symbols, analysis_type, parameters, enabled, created_by` |

`analysis_reports` 集合改造（详见 3.5 节）：
- 删除 `reports` 字典字段（迁移到文件系统）
- 新增 `content_path`: 内容存储路径
- 新增 `report_modules`: 可用报告模块列表
- 新增 `total_file_size`: 总文件大小
- 新增 `parameters_hash`: 分析参数哈希（用于去重）
- 新增 `analysis_type`: 分析类型标签
- 新增 `expires_at`: 结果过期时间（含 TTL 索引自动清理）
- 新增索引（详见 3.5.9）

---

## 四、LLM 服务需要实现的功能

当前 LLM 服务只有大模型问答和 complete 接口，需新增：

### 4.1 必须实现

| 功能 | 优先级 | 说明 |
|------|--------|------|
| **意图识别接口** | P0 | 解析用户自然语言为结构化分析请求，是"查询优先"流程的入口 |
| **分析请求接口** | P0 | 接收结构化分析请求，调用 tradingagents 执行，返回结果 |
| **结果查询接口** | P0 | 按股票/类型/日期查询已有分析结果 |
| **分析去重逻辑** | P0 | 同一股票+日期+参数不重复分析，是核心业务需求 |
| **内部认证机制** | P0 | Java后端调用 LLM 服务的鉴权（API Key / mTLS / JWT内部签名） |

### 4.2 需要实现

| 功能 | 优先级 | 说明 |
|------|--------|------|
| **定时调度接口** | P1 | CRUD 定时分析配置，由 APScheduler 驱动执行 |
| **任务状态推送** | P1 | 长时间分析任务的状态回调（可复用现有 SSE/WebSocket） |
| **结果过期策略** | P1 | 不同分析类型的结果有效期管理 |

### 4.3 可后续实现

| 功能 | 优先级 | 说明 |
|------|--------|------|
| **分析结果摘要生成** | P2 | 用 LLM 对长报告生成摘要，方便快速查看 |
| **多用户并发控制** | P2 | 区分不同用户的分析配额和优先级 |
| **分析历史对比** | P2 | 同一股票不同时间的分析结果对比 |

---

## 五、LLM 服务如何使用当前项目

### 5.1 架构关系

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│  Java 后端   │────>│  LLM 服务(Python) │────>│  tradingagents 核心  │
│ (认证+API)   │<────│  (FastAPI)        │<────│  (TradingAgentsGraph)│
└─────────────┘     └──────────────────┘     └─────────────────────┘
      │                    │                          │
      │                    ├── app/services/          │
      │                    │   ├── analysis_dedup     │
      │                    │   ├── intent_service     │
      │                    │   ├── scheduled_analysis  │
      │                    │   └── simple_analysis     │
      │                    │                          │
      │                    ├── app/routers/            │
      │                    │   └── llm_service         │
      │                    │                          ▼
      │                    │                   MongoDB + Redis
      │                    │
      ▼                    ▼
   用户请求            内部调用
```

### 5.2 两种部署模式

#### 模式A：集成部署（推荐，改动最小）

LLM 服务复用当前 FastAPI 应用，新增 `/llm/*` 路由组：

```python
# app/main.py 中新增
from app.routers.llm_service import router as llm_router
app.include_router(llm_router, prefix="/llm", tags=["LLM Service"])
```

- Java 后端通过内部网络调用 LLM 服务的 `/llm/*` 接口
- 共享 MongoDB / Redis 实例
- 共享 APScheduler 实例
- 优势：零额外部署成本，代码复用最大化

#### 模式B：独立部署

将 LLM 服务拆为独立 FastAPI 进程：

```python
# llm_service/app.py
from fastapi import FastAPI
from tradingagents.graph.trading_graph import TradingAgentsGraph

app = FastAPI(title="TradingAgents LLM Service")

# 直接导入并使用 tradingagents 核心模块
# 以及 app/services/ 中的服务（去除对 app.core 的硬依赖后）
```

- 适用于 LLM 服务需要独立扩缩容的场景
- 需要解决跨进程的 MongoDB/Redis 共享
- 需要处理与主 app 的代码依赖解耦

### 5.3 本地 Claude Code 调用模式

```python
# 本地使用，无需数据库、无需Web服务
from tradingagents import TradingAgentsGraph

config = {
    "llm_provider": "openai",
    "deep_think_llm": "gpt-4o",
    "quick_think_llm": "gpt-4o-mini",
    "backend_url": "https://api.openai.com/v1",
}

ta = TradingAgentsGraph(
    debug=True,
    config=config,
    store_result=False,    # 新增：不存数据库
    skip_db_init=True,     # 新增：跳过DB初始化
)

final_state, decision = ta.propagate("600519", "2024-05-10")
# 结果仅输出到 eval_results/ 目录下的文件，与原生行为一致
print(decision)
```

### 5.4 Java 后端调用 LLM 服务流程

```
1. 用户在Java前端发起查询："贵州茅台最近基本面怎么样？"

2. Java后端 → POST /llm/query
   {query: "贵州茅台最近基本面怎么样？", user_id: "xxx"}

3. LLM服务意图识别 →
   intent_type: "query_analysis"
   symbol: "600519", analysis_type: "fundamentals"

4. 查询去重缓存 →
   场景A: 已有当天有效结果 → 直接返回
   场景B: 无有效结果 → 创建分析任务，执行后存库返回
   场景C: 正在执行中 → 返回 task_id，Java后端轮询或等待回调

5. 返回结果给Java后端 → Java后端返回给用户
```

---

## 六、实施建议

### 阶段1：核心改造 + 存储重构
1. 修改 `TradingAgentsGraph` 增加 `store_result` / `skip_db_init` 参数
2. **存储重构**：修改 `_save_analysis_result_web_style()` 瘦文档改造，Markdown 不再写入 MongoDB
3. **存储重构**：新建 `app/services/analysis_content_service.py` 统一文件读取服务
4. **存储重构**：修改 `reports.py` 和 `analysis.py` 查询接口改为从文件读取内容
5. **存储重构**：`app/core/database.py` 创建 analysis_reports 索引
6. **存储重构**：编写 `scripts/migrate_analysis_storage.py` 数据迁移脚本
7. 修复 `tradingagents/__init__.py` 导出和入口点

### 阶段2：意图识别（详见 3.3 节详细设计）
8. 新建 `app/schemas/intent.py` — IntentResult/QueryRequest/QueryResponse 数据模型
9. 新建 `app/services/intent_service.py` — IntentService（LLM function calling + 规则降级 + 股票名映射）
10. 修改 `app/core/config.py` — 新增意图识别配置项 + 存储配置项
11. 新建 `app/services/analysis_dedup_service.py` — 去重缓存查询（依赖瘦文档+索引）
12. 新建 `app/routers/llm_service.py` — `/llm/query` 路由 + 内部认证
13. 修改 `app/main.py` — 注册 llm_service 路由
14. 修改 `app/services/simple_analysis_service.py` — 统一结果返回 + analysis_type 透传
15. 编写意图识别单元测试 + 端到端集成测试

### 阶段3：定时调度
16. 实现 `ScheduledAnalysisService`（定时分析）
17. 新增 `/llm/schedules` 接口
18. 配置 Java 后端与 LLM 服务的内部认证

### 阶段4：优化完善（持续）
19. 合并 `AnalysisService` / `SimpleAnalysisService`
20. 完善结果过期策略（TTL 索引 + 定时清理）
21. 增加分析摘要生成
22. 压力测试与并发优化
23. 视需要升级存储为对象存储（MinIO/S3，详见 3.5.11）
