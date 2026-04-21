# 分析功能 Skills 化实现方案

## 一、当前问题分析

### 1.1 硬编码现状

当前各种分析功能（基本面/技术面/新闻/社交媒体/A股）采用硬编码实现，新增分析类型需要修改 **5+ 个文件**：

| 文件 | 硬编码内容 | 新增分析师需改 |
|------|-----------|---------------|
| `tradingagents/agents/analysts/xxx_analyst.py` | 分析师工厂函数 | 新建文件 |
| `tradingagents/agents/__init__.py` | 手动 import 每个分析师 | 添加 import |
| `tradingagents/agents/utils/agent_states.py` | `AgentState` 静态字段（`xxx_report` + `xxx_tool_call_count`） | 添加字段 |
| `tradingagents/graph/setup.py` | `if "market" in selected_analysts` 硬编码 4 种分析师 | 添加 if 分支 |
| `tradingagents/graph/conditional_logic.py` | 4 个 `should_continue_xxx` 方法（逻辑几乎相同） | 添加方法 |
| `tradingagents/graph/propagation.py` | `create_initial_state()` 硬编码初始化 4 个空报告 | 添加字段初始化 |
| `tradingagents/graph/trading_graph.py` | `_create_tool_nodes()` 硬编码每种分析师的工具列表 | 添加工具映射 |

**典型问题**：`china_market_analyst.py` 已存在但未集成到图中，因为集成需要改动上述所有文件。

### 1.2 重复代码

`conditional_logic.py` 中 4 个 `should_continue_xxx` 方法逻辑完全相同，仅字段名不同：

```python
def should_continue_market(self, state):
    # 检查 market_report 长度 > 100 → 结束
    # 检查 market_tool_call_count >= 3 → 强制结束
    # 检查 tool_calls → 执行工具
    # 默认 → 结束

def should_continue_news(self, state):
    # 检查 news_report 长度 > 100 → 结束
    # 检查 news_tool_call_count >= 3 → 强制结束
    # 检查 tool_calls → 执行工具
    # 默认 → 结束
# ... fundamentals, social 同理
```

### 1.3 扩展困难

当前架构的扩展成本：

| 操作 | 需修改文件数 | 涉及改动 |
|------|------------|---------|
| 新增一种分析师 | 6~7 | 新建文件 + 修改6个文件 |
| 修改分析师工具列表 | 1 | trading_graph.py |
| 修改分析师执行逻辑 | 1 | 对应 analyst 文件 |
| 调整分析师执行顺序 | 0 | selected_analysts 列表顺序（已可配置） |

---

## 二、Skills 化是否适合

### 2.1 适合的原因

1. **分析师天然是独立技能**：每个分析师有独立的输入/输出/工具/提示词，符合"技能"定义
2. **已有部分可配置性**：`selected_analysts` 参数已支持选择子集，说明架构已经朝此方向演进
3. **扩展需求明确**：A 股分析师未集成、未来可能新增宏观分析师、行业分析师等
4. **数据源层已有类似设计**：`DataSourceManager` 已实现动态路由和故障转移，分析师层也应如此
5. **项目已有插件设计文档**：`docs/tech_reviews/2025-10-19-plugin-architecture-and-governance.md` 处于 Phase 0

### 2.2 不适合的原因与应对

| 顾虑 | 应对 |
|------|------|
| LangGraph State 要求静态 Schema | 可用 `pydantic.create_model` 动态构建，已验证可行 |
| 改动范围大，可能影响稳定性 | 分阶段改造，先抽象基类，再逐步迁移 |
| 辩论/风控节点与分析师耦合 | 辩论和风控独立于分析师，不纳入 Skills 体系 |
| 工具绑定与分析师强关联 | 工具列表作为 Skill 元数据的一部分声明 |

### 2.3 结论：适合，但需分阶段

---

## 三、Skills 体系设计

### 3.1 核心概念

```
Skill = 分析师能力的自描述单元
  ├─ 元数据：名称、类型、描述、图标
  ├─ 声明：需要的工具、产生的状态字段、最大调用次数
  ├─ 实现：创建 LLM 节点、执行分析逻辑
  └─ 注册：自动注册到全局 Registry
```

### 3.2 架构总览

```
┌─────────────────────────────────────────────────────┐
│                  SkillRegistry                       │
│  (全局注册表，__init_subclass__ 自动注册)              │
│                                                     │
│  "market"       → MarketAnalystSkill                │
│  "fundamentals" → FundamentalsAnalystSkill          │
│  "news"         → NewsAnalystSkill                  │
│  "social"       → SocialMediaAnalystSkill           │
│  "china_market" → ChinaMarketAnalystSkill           │
│  "macro"        → MacroAnalystSkill     (未来扩展)   │
│  ...                                                │
└──────────────┬──────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────┐
│              StateBuilder                            │
│  (动态构建 AgentState)                               │
│                                                     │
│  1. 遍历 Registry，收集所有 Skill 的 output_fields   │
│  2. 用 pydantic.create_model 动态生成 AgentState     │
│  3. 与 LangGraph StateGraph 完全兼容                 │
└──────────────┬──────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────┐
│              DynamicGraphBuilder                     │
│  (替代硬编码的 GraphSetup)                            │
│                                                     │
│  1. 根据 selected_analysts 从 Registry 获取 Skill    │
│  2. 动态注册节点、工具节点、条件边                     │
│  3. 通用条件逻辑工厂，消除重复代码                     │
└─────────────────────────────────────────────────────┘
```

### 3.3 Skill 基类定义

```python
# tradingagents/agents/skill_base.py

from abc import ABC, abstractmethod
from typing import Any, Callable, Optional
from langchain_core.language_models import BaseChatModel


class AnalystSkill(ABC):
    """
    分析师技能基类

    所有分析师技能必须继承此类，通过 __init_subclass__ 自动注册到全局注册表。
    新增分析师只需创建一个继承此类的文件，无需修改其他任何文件。

    示例:
        class MyAnalyst(AnalystSkill):
            name = "my_analyst"
            display_name = "My Analyst"
            ...
    """

    # ---- 类级别的注册表 ----
    _registry: dict[str, type["AnalystSkill"]] = {}

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        # 只注册具体子类（跳过抽象类和未设置 name 的类）
        if not getattr(cls, '__abstractmethods__', None) and hasattr(cls, 'name'):
            # 允许子类覆盖 name，否则用类名小写
            skill_name = cls.name if cls.name != AnalystSkill.name else cls.__name__.lower()
            AnalystSkill._registry[skill_name] = cls

    # ---- 子类必须声明的元数据 ----

    name: str = ""                    # 技能唯一标识，如 "market"
    display_name: str = ""            # 显示名称，如 "Market Analyst"
    description: str = ""             # 技能描述，如 "技术面/市场数据分析"
    report_field: str = ""            # State 中报告字段名，如 "market_report"
    tool_call_count_field: str = ""   # State 中工具调用计数字段名
    max_tool_calls: int = 3           # 最大工具调用次数

    # ---- 子类必须实现的接口 ----

    @classmethod
    @abstractmethod
    def output_fields(cls) -> dict[str, tuple[type, Any, Callable]]:
        """
        声明此 Skill 在 AgentState 中需要哪些字段

        Returns:
            {field_name: (类型, 默认值, reducer函数)}
            reducer 函数签名: (old_value, new_value) -> merged_value

        示例:
            return {
                "market_report": (str, "", lambda old, new: new if new else old),
                "market_tool_call_count": (int, 0, lambda old, new: new),
            }
        """
        pass

    @classmethod
    @abstractmethod
    def get_tools(cls, toolkit) -> list:
        """
        返回此 Skill 需要的工具列表

        Args:
            toolkit: Toolkit 实例，提供 get_stock_*_unified 等方法

        Returns:
            工具函数列表，如 [toolkit.get_stock_market_data_unified, ...]
        """
        pass

    @classmethod
    @abstractmethod
    def create_analyst_node(cls, llm: BaseChatModel, toolkit) -> Callable:
        """
        创建分析师的 LangGraph 节点函数

        Args:
            llm: LLM 实例（通常为 quick_thinking_llm）
            toolkit: Toolkit 实例

        Returns:
            可作为 graph.add_node() 参数的函数
        """
        pass

    @classmethod
    def get_prompt_template(cls) -> str:
        """
        返回分析师的提示词模板（可选覆盖）

        默认使用通用模板，子类可覆盖以自定义
        """
        return ""

    # ---- 注册表操作 ----

    @classmethod
    def get_registry(cls) -> dict[str, type["AnalystSkill"]]:
        """获取所有已注册的 Skill"""
        return dict(cls._registry)

    @classmethod
    def get_skill(cls, name: str) -> Optional[type["AnalystSkill"]]:
        """按名称获取 Skill 类"""
        return cls._registry.get(name)

    @classmethod
    def get_available_skills(cls) -> list[str]:
        """获取所有可用的 Skill 名称列表"""
        return list(cls._registry.keys())
```

### 3.4 现有分析师迁移为 Skill

以市场分析师为例，展示改造前后对比：

**改造前**（`tradingagents/agents/analysts/market_analyst.py`）：

```python
def create_market_analyst(llm, toolkit):
    def market_analyst(state):
        # 硬编码工具列表
        tools = [toolkit.get_stock_market_data_unified, ...]
        llm_with_tools = llm.bind_tools(tools)
        # 硬编码提示词
        prompt = "..."
        # 运行并更新状态
        ...
    return market_analyst
```

**改造后**：

```python
# tradingagents/agents/analysts/market_analyst.py

from tradingagents.agents.skill_base import AnalystSkill


class MarketAnalystSkill(AnalystSkill):
    """市场/技术面分析师"""

    name = "market"
    display_name = "Market Analyst"
    description = "技术面和市场数据分析，包括价格走势、技术指标、交易量等"
    report_field = "market_report"
    tool_call_count_field = "market_tool_call_count"
    max_tool_calls = 3

    @classmethod
    def output_fields(cls):
        return {
            "market_report": (str, "", lambda old, new: new if new else old),
            "market_tool_call_count": (int, 0, lambda old, new: new),
        }

    @classmethod
    def get_tools(cls, toolkit):
        return [
            toolkit.get_stock_market_data_unified,
            toolkit.get_YFin_data_online,
            toolkit.get_stockstats_indicators_report_online,
            toolkit.get_YFin_data,
            toolkit.get_stockstats_indicators_report,
        ]

    @classmethod
    def create_analyst_node(cls, llm, toolkit):
        """创建市场分析师节点（复用原有 create_market_analyst 逻辑）"""
        # 保留原有的 create_market_analyst 实现不变
        # 只是将其包装为 Skill 接口
        from tradingagents.agents.analysts._impl.market_analyst_impl import create_market_analyst
        return create_market_analyst(llm, toolkit)
```

**关键设计**：原有 `create_xxx_analyst` 函数实现逻辑**保留不动**，Skill 类只是增加一层元数据声明和注册机制。这样改造风险最小，不改变任何运行时行为。

### 3.5 所有现有分析师的 Skill 映射

| 现有分析师 | Skill name | report_field | max_tool_calls | 状态 |
|-----------|------------|-------------|----------------|------|
| market_analyst | `"market"` | `market_report` | 3 | 已集成，需迁移 |
| fundamentals_analyst | `"fundamentals"` | `fundamentals_report` | 1 | 已集成，需迁移 |
| news_analyst | `"news"` | `news_report` | 3 | 已集成，需迁移 |
| social_media_analyst | `"social"` | `sentiment_report` | 3 | 已集成，需迁移 |
| china_market_analyst | `"china_market"` | `china_market_report` | 3 | 代码存在未集成，迁移后自动可用 |

### 3.6 动态 AgentState 构建

```python
# tradingagents/agents/utils/state_builder.py

from pydantic import create_model
from typing import Annotated
from langgraph.graph import MessagesState

from tradingagents.agents.skill_base import AnalystSkill


# 基础状态字段（所有分析共享，不随 Skill 变化）
BASE_STATE_FIELDS = {
    "company_of_interest": (str, ""),
    "trade_date": (str, ""),
    "sender": (str, ""),
    # 辩论状态（独立于分析师）
    "investment_debate_state": (dict, None),
    "risk_debate_state": (dict, None),
    "investment_plan": (str, ""),
    "trader_investment_plan": (str, ""),
    "final_trade_decision": (str, ""),
}

DEFAULT_REDUCER = lambda old, new: new if new else old


def build_agent_state(selected_skills: list[str] | None = None) -> type:
    """
    动态构建 AgentState

    根据 selected_skills 参数，从 Registry 中收集对应 Skill 的 output_fields，
    合并基础字段，动态生成 Pydantic Model。

    Args:
        selected_skills: 选中的 Skill 名称列表，None 表示全部

    Returns:
        动态生成的 AgentState 类，可直接传给 StateGraph(state_schema=...)
    """
    fields = dict(BASE_STATE_FIELDS)

    registry = AnalystSkill.get_registry()
    skills = selected_skills or list(registry.keys())

    for skill_name in skills:
        skill_cls = registry.get(skill_name)
        if skill_cls is None:
            continue
        for field_name, (typ, default, reducer) in skill_cls.output_fields().items():
            # LangGraph 通过 Annotated[type, reducer] 识别 reducer
            fields[field_name] = (Annotated[typ, reducer], default)

    return create_model("AgentState", **fields)


def build_initial_state(company_name: str, trade_date: str,
                        selected_skills: list[str] | None = None) -> dict:
    """
    动态构建初始状态（替代 Propagator.create_initial_state 的硬编码）

    Args:
        company_name: 股票代码/名称
        trade_date: 交易日期
        selected_skills: 选中的 Skill 名称列表

    Returns:
        可直接传给 graph.stream() 的初始状态字典
    """
    from langchain_core.messages import HumanMessage

    state = {
        "messages": [HumanMessage(
            content=f"请对股票 {company_name} 进行全面分析，交易日期为 {trade_date}。"
        )],
        "company_of_interest": company_name,
        "trade_date": trade_date,
        "sender": "",
        "investment_debate_state": {"history": "", "count": 0},
        "risk_debate_state": {"history": "", "count": 0},
        "investment_plan": "",
        "trader_investment_plan": "",
        "final_trade_decision": "",
    }

    # 动态填充各 Skill 的字段初始值
    registry = AnalystSkill.get_registry()
    skills = selected_skills or list(registry.keys())

    for skill_name in skills:
        skill_cls = registry.get(skill_name)
        if skill_cls is None:
            continue
        for field_name, (typ, default, reducer) in skill_cls.output_fields().items():
            if field_name not in state:
                state[field_name] = default

    return state
```

### 3.7 动态图构建器

```python
# tradingagents/graph/dynamic_graph_builder.py

from langgraph.graph import StateGraph, END
from tradingagents.agents.skill_base import AnalystSkill
from tradingagents.agents.utils.state_builder import build_agent_state


class DynamicGraphBuilder:
    """
    动态图构建器 — 替代硬编码的 GraphSetup

    根据 selected_analysts 从 Registry 动态构建 LangGraph 图，
    不再需要 if/elif 硬编码每个分析师。
    """

    def __init__(self, quick_thinking_llm, deep_thinking_llm, toolkit):
        self.quick_thinking_llm = quick_thinking_llm
        self.deep_thinking_llm = deep_thinking_llm
        self.toolkit = toolkit

    def build_graph(self, selected_analysts: list[str] | None = None):
        """
        构建完整的分析图

        Args:
            selected_analysts: 选中的分析师名称列表，None 表示全部

        Returns:
            编译后的 LangGraph CompiledGraph
        """
        registry = AnalystSkill.get_registry()
        analysts = selected_analysts or list(registry.keys())

        # 1. 动态构建 State
        AgentState = build_agent_state(analysts)
        workflow = StateGraph(AgentState)

        # 2. 动态注册分析师节点
        prev_node = "__start__"
        for skill_name in analysts:
            skill_cls = registry.get(skill_name)
            if skill_cls is None:
                continue

            node_name = skill_cls.display_name
            tools_node_name = f"tools_{skill_name}"
            clear_node_name = f"Msg Clear {skill_cls.display_name}"

            # 注册分析师主节点
            analyst_fn = skill_cls.create_analyst_node(
                self.quick_thinking_llm, self.toolkit
            )
            workflow.add_node(node_name, analyst_fn)

            # 注册消息清理节点
            workflow.add_node(clear_node_name, create_msg_delete())

            # 注册工具节点
            tools = skill_cls.get_tools(self.toolkit)
            tool_node = ToolNode(tools)
            workflow.add_node(tools_node_name, tool_node)

            # 添加条件边（通用逻辑）
            should_continue = self._make_should_continue(skill_cls)
            workflow.add_conditional_edges(
                node_name,
                should_continue,
                {tools_node_name: tools_node_name, clear_node_name: clear_node_name},
            )
            workflow.add_edge(tools_node_name, node_name)

            # 串行连接：上一个节点 → 当前分析师节点
            workflow.add_edge(prev_node, node_name)
            prev_node = clear_node_name

        # 3. 注册辩论和风控节点（固定流程，与 Skill 无关）
        prev_node = self._add_debate_nodes(workflow, prev_node)
        prev_node = self._add_risk_nodes(workflow, prev_node)
        workflow.add_edge(prev_node, END)

        return workflow.compile()

    def _make_should_continue(self, skill_cls: type[AnalystSkill]):
        """
        通用条件逻辑工厂 — 替代 4 个 should_continue_xxx 方法

        所有分析师的条件逻辑完全相同，仅字段名不同。
        此工厂方法根据 Skill 元数据自动生成对应的条件函数。
        """
        report_field = skill_cls.report_field
        count_field = skill_cls.tool_call_count_field
        max_calls = skill_cls.max_tool_calls
        tools_node = f"tools_{skill_cls.name}"
        clear_node = f"Msg Clear {skill_cls.display_name}"

        def should_continue(state):
            messages = state.get("messages", [])
            last_message = messages[-1] if messages else None

            # 规则1：报告已完成（>100字符）→ 结束
            report = state.get(report_field, "")
            if report and len(report) > 100:
                return clear_node

            # 规则2：工具调用次数超限 → 强制结束
            call_count = state.get(count_field, 0)
            if call_count >= max_calls:
                return clear_node

            # 规则3：有 tool_calls → 执行工具
            if last_message and hasattr(last_message, 'tool_calls') and last_message.tool_calls:
                return tools_node

            # 规则4：默认 → 结束
            return clear_node

        return should_continue

    def _add_debate_nodes(self, workflow, entry_node: str) -> str:
        """
        添加辩论节点（Bull/Bear Researcher + Research Manager + Trader）

        这部分逻辑固定，不纳入 Skill 体系。
        保留原有的 create_bull_researcher / create_bear_researcher 等函数。
        """
        from tradingagents.agents.researchers.bull_researcher import create_bull_researcher
        from tradingagents.agents.researchers.bear_researcher import create_bear_researcher
        from tradingagents.agents.managers.research_manager import create_research_manager
        from tradingagents.agents.trader.trader import create_trader

        # Bull Researcher
        workflow.add_node("Bull Researcher", create_bull_researcher(
            self.deep_thinking_llm, self.toolkit
        ))
        workflow.add_edge(entry_node, "Bull Researcher")

        # Bear Researcher
        workflow.add_node("Bear Researcher", create_bear_researcher(
            self.deep_thinking_llm, self.toolkit
        ))
        # 辩论循环边...

        # Research Manager
        workflow.add_node("Research Manager", create_research_manager(
            self.deep_thinking_llm
        ))

        # Trader
        workflow.add_node("Trader", create_trader(
            self.quick_thinking_llm, self.toolkit
        ))

        return "Trader"

    def _add_risk_nodes(self, workflow, entry_node: str) -> str:
        """添加风控辩论节点（Risky/Safe/Neutral + Risk Manager）"""
        from tradingagents.agents.risk_mgmt.risky_debator import create_risky_debator
        from tradingagents.agents.risk_mgmt.safe_debator import create_safe_debator
        from tradingagents.agents.risk_mgmt.neutral_debator import create_neutral_debator
        from tradingagents.agents.managers.risk_manager import create_risk_manager

        workflow.add_node("Risky Analyst", create_risky_debator(self.deep_thinking_llm))
        workflow.add_node("Safe Analyst", create_safe_debator(self.deep_thinking_llm))
        workflow.add_node("Neutral Analyst", create_neutral_debator(self.deep_thinking_llm))
        workflow.add_node("Risk Manager", create_risk_manager(self.deep_thinking_llm))

        workflow.add_edge(entry_node, "Risky Analyst")
        # 风控辩论循环边...

        return "Risk Manager"
```

### 3.8 Skill 自动发现

```python
# tradingagents/agents/skill_discovery.py

import importlib
from pathlib import Path


def discover_skills():
    """
    自动发现 analysts/ 目录下的所有 Skill 模块

    约定：
    - analysts/ 目录下每个 *_analyst.py 文件视为一个 Skill 模块
    - 模块中必须定义一个继承自 AnalystSkill 的类
    - 类被 import 后 __init_subclass__ 自动注册到 Registry

    此函数应在应用启动时调用一次。
    """
    analysts_dir = Path(__file__).parent / "analysts"

    if not analysts_dir.exists():
        return

    for py_file in sorted(analysts_dir.glob("*_analyst.py")):
        module_name = f"tradingagents.agents.analysts.{py_file.stem}"
        try:
            importlib.import_module(module_name)
        except ImportError as e:
            import logging
            logging.getLogger(__name__).warning(
                f"Failed to load skill module {module_name}: {e}"
            )


def discover_external_skills():
    """
    从 entry_points 加载外部 Skill 插件

    外部包可在 pyproject.toml 中声明：
    [project.entry-points."tradingagents.analysts"]
    macro = "my_plugin.macro_analyst:MacroAnalystSkill"

    此函数应在 discover_skills() 之后调用。
    """
    try:
        from importlib.metadata import entry_points
        eps = entry_points(group="tradingagents.analysts")
        for ep in eps:
            try:
                ep.load()  # 触发 __init_subclass__ 自动注册
            except Exception as e:
                import logging
                logging.getLogger(__name__).warning(
                    f"Failed to load external skill {ep.name}: {e}"
                )
    except Exception:
        pass  # importlib.metadata 不可用时静默跳过
```

### 3.9 TradingAgentsGraph 改造

```python
# 修改 tradingagents/graph/trading_graph.py

class TradingAgentsGraph:
    def __init__(self, selected_analysts=None, debug=False, config=None,
                 store_result=True, skip_db_init=False):
        # 启动时自动发现并注册所有 Skill
        from tradingagents.agents.skill_discovery import discover_skills, discover_external_skills
        discover_skills()
        discover_external_skills()

        # selected_analysts 参数保持兼容，默认使用所有已注册 Skill
        if selected_analysts is None:
            from tradingagents.agents.skill_base import AnalystSkill
            selected_analysts = AnalystSkill.get_available_skills()

        self.selected_analysts = selected_analysts
        self.debug = debug
        self.config = config or {}
        # ... 其余初始化 ...

    def _setup_graph(self):
        """
        构建分析图 — 改为使用 DynamicGraphBuilder

        替代原有的 GraphSetup.setup_graph() 硬编码方式
        """
        from tradingagents.graph.dynamic_graph_builder import DynamicGraphBuilder

        builder = DynamicGraphBuilder(
            quick_thinking_llm=self.quick_thinking_llm,
            deep_thinking_llm=self.deep_thinking_llm,
            toolkit=self.toolkit,
        )
        self.graph = builder.build_graph(self.selected_analysts)
        return self.graph

    def propagate(self, company_name, trade_date, progress_callback=None, task_id=None):
        """
        执行分析 — 改为使用动态构建的初始状态

        替代原有的 Propagator.create_initial_state() 硬编码方式
        """
        from tradingagents.agents.utils.state_builder import build_initial_state

        initial_state = build_initial_state(
            company_name=company_name,
            trade_date=trade_date,
            selected_skills=self.selected_analysts,
        )

        # 后续执行逻辑不变
        graph_args = Propagator.get_graph_args(progress_callback is not None)
        for output in self.graph.stream(initial_state, config=graph_args):
            # ... 原有逻辑 ...
```

---

## 四、新增分析师示例（改造后只需 1 个文件）

```python
# tradingagents/agents/analysts/china_market_analyst.py
# 此文件已存在，只需改造为 Skill 格式

from tradingagents.agents.skill_base import AnalystSkill


class ChinaMarketAnalystSkill(AnalystSkill):
    """A股特色分析师 — 改造后自动注册，无需修改其他文件"""

    name = "china_market"
    display_name = "China Market Analyst"
    description = "A股特色分析，包括涨跌停、北向资金、板块轮动、龙虎榜等"
    report_field = "china_market_report"
    tool_call_count_field = "china_market_tool_call_count"
    max_tool_calls = 3

    @classmethod
    def output_fields(cls):
        return {
            "china_market_report": (str, "", lambda old, new: new if new else old),
            "china_market_tool_call_count": (int, 0, lambda old, new: new),
        }

    @classmethod
    def get_tools(cls, toolkit):
        return [
            toolkit.get_china_stock_data,
            toolkit.get_china_market_overview,
        ]

    @classmethod
    def create_analyst_node(cls, llm, toolkit):
        from tradingagents.agents.analysts._impl.china_market_analyst_impl import create_china_market_analyst
        return create_china_market_analyst(llm, toolkit)
```

**使用方式**：

```python
# 原有方式仍然兼容
ta = TradingAgentsGraph(selected_analysts=["market", "fundamentals"])

# 现在可以直接使用 china_market，无需修改任何其他文件
ta = TradingAgentsGraph(selected_analysts=["market", "fundamentals", "china_market"])

# 也可以使用所有已注册的分析师
ta = TradingAgentsGraph()  # 默认包含所有已注册 Skill
```

---

## 五、未来扩展示例

### 5.1 宏观分析师

```python
# tradingagents/agents/analysts/macro_analyst.py

from tradingagents.agents.skill_base import AnalystSkill


class MacroAnalystSkill(AnalystSkill):
    """宏观经济分析师"""

    name = "macro"
    display_name = "Macro Analyst"
    description = "宏观经济分析，包括GDP、CPI、利率、汇率等宏观指标"
    report_field = "macro_report"
    tool_call_count_field = "macro_tool_call_count"
    max_tool_calls = 2

    @classmethod
    def output_fields(cls):
        return {
            "macro_report": (str, "", lambda old, new: new if new else old),
            "macro_tool_call_count": (int, 0, lambda old, new: new),
        }

    @classmethod
    def get_tools(cls, toolkit):
        return [
            toolkit.get_macro_indicators,       # 新工具
            toolkit.get_interest_rate_data,      # 新工具
        ]

    @classmethod
    def create_analyst_node(cls, llm, toolkit):
        def macro_analyst(state):
            prompt = f"""你是一位宏观经济分析师。请分析以下宏观经济数据，
            并评估对股票 {state['company_of_interest']} 的影响。

            交易日期：{state['trade_date']}
            """
            tools = cls.get_tools(toolkit)
            llm_with_tools = llm.bind_tools(tools)
            # ... 实现逻辑
        return macro_analyst
```

创建此文件后，`discover_skills()` 自动发现并注册，无需修改其他任何文件。

### 5.2 外部插件

```python
# 外部包 my_plugin/macro_analyst.py

from tradingagents.agents.skill_base import AnalystSkill


class MacroAnalystSkill(AnalystSkill):
    name = "macro"
    display_name = "Macro Analyst"
    # ... 同上
```

```toml
# my_plugin/pyproject.toml

[project.entry-points."tradingagents.analysts"]
macro = "my_plugin.macro_analyst:MacroAnalystSkill"
```

安装包后 `discover_external_skills()` 自动加载。

---

## 六、与意图识别的协作

Skills 化后，意图识别可直接从 Registry 获取可用的分析类型列表：

```python
# app/services/intent_service.py 中

class IntentService:

    def _build_system_prompt(self) -> str:
        """动态构建提示词，包含当前所有可用 Skill"""
        from tradingagents.agents.skill_base import AnalystSkill

        skills = AnalystSkill.get_registry()
        skill_desc = "\n".join(
            f"- {name}: {cls.description}"
            for name, cls in skills.items()
        )

        return (
            "你是一个股票分析意图识别助手。\n\n"
            f"当前可用的分析类型：\n{skill_desc}\n\n"
            "请根据用户查询，选择最合适的分析类型。"
        )
```

```python
# app/services/intent_service.py 中 INTENT_TOOL_SCHEMA 的 analysis_type 也可动态生成

def _get_analysis_type_enum(self) -> list[str]:
    """动态获取所有已注册的分析类型"""
    from tradingagents.agents.skill_base import AnalystSkill
    return list(AnalystSkill.get_registry().keys()) + ["full"]
```

---

## 七、需要修改的文件清单

### 7.1 新增文件

| 文件 | 作用 | 优先级 |
|------|------|--------|
| `tradingagents/agents/skill_base.py` | AnalystSkill 基类 + Registry | P0 |
| `tradingagents/agents/utils/state_builder.py` | 动态 AgentState 构建 + 初始状态构建 | P0 |
| `tradingagents/agents/skill_discovery.py` | Skill 自动发现（本地 + entry_points） | P0 |
| `tradingagents/graph/dynamic_graph_builder.py` | 动态图构建器 | P0 |
| `tradingagents/agents/analysts/_impl/` | 原 analyst 实现逻辑迁移至此目录 | P1 |

### 7.2 需要修改的文件

| 文件 | 修改内容 | 优先级 |
|------|---------|--------|
| `tradingagents/agents/analysts/market_analyst.py` | 增加 MarketAnalystSkill 类声明 | P1 |
| `tradingagents/agents/analysts/fundamentals_analyst.py` | 增加 FundamentalsAnalystSkill 类声明 | P1 |
| `tradingagents/agents/analysts/news_analyst.py` | 增加 NewsAnalystSkill 类声明 | P1 |
| `tradingagents/agents/analysts/social_media_analyst.py` | 增加 SocialMediaAnalystSkill 类声明 | P1 |
| `tradingagents/agents/analysts/china_market_analyst.py` | 改造为 ChinaMarketAnalystSkill | P1 |
| `tradingagents/graph/trading_graph.py` | `_setup_graph()` 改用 DynamicGraphBuilder；`propagate()` 改用动态初始状态；启动时调用 `discover_skills()` | P1 |
| `tradingagents/agents/__init__.py` | 移除硬编码 import，改为自动发现 | P1 |
| `app/services/intent_service.py` | 从 Registry 动态获取分析类型列表 | P2 |
| `app/services/simple_analysis_service.py` | `create_analysis_config()` 支持动态分析类型 | P2 |

### 7.3 可废弃的文件/代码

| 文件/代码 | 说明 |
|----------|------|
| `tradingagents/graph/setup.py` 中的 if/elif 分支 | 被 DynamicGraphBuilder 替代 |
| `tradingagents/graph/conditional_logic.py` 中的 4 个重复方法 | 被 `_make_should_continue()` 工厂替代 |
| `tradingagents/graph/propagation.py` 中 `create_initial_state()` 硬编码 | 被 `build_initial_state()` 替代 |
| `tradingagents/graph/trading_graph.py` 中 `_create_tool_nodes()` 硬编码 | 被各 Skill 的 `get_tools()` 替代 |

---

## 八、实施步骤

### 阶段1：基础设施（新增文件，不改动现有代码）

1. 新建 `skill_base.py` — AnalystSkill 基类 + Registry
2. 新建 `state_builder.py` — 动态 AgentState 构建
3. 新建 `skill_discovery.py` — 自动发现机制
4. 新建 `dynamic_graph_builder.py` — 动态图构建器
5. 编写单元测试：Registry 注册/查找、动态 State 构建、条件逻辑工厂

### 阶段2：迁移现有分析师（增量改造，保持兼容）

6. 改造 `market_analyst.py` — 增加 MarketAnalystSkill 声明
7. 改造 `fundamentals_analyst.py` — 增加 FundamentalsAnalystSkill 声明
8. 改造 `news_analyst.py` — 增加 NewsAnalystSkill 声明
9. 改造 `social_media_analyst.py` — 增加 SocialMediaAnalystSkill 声明
10. 改造 `china_market_analyst.py` — 使其成为可用的 Skill
11. 验证：`discover_skills()` 后 Registry 包含 5 个 Skill

### 阶段3：接入图构建（替换硬编码）

12. 修改 `trading_graph.py` — `_setup_graph()` 改用 DynamicGraphBuilder
13. 修改 `trading_graph.py` — `propagate()` 改用动态初始状态
14. 修改 `trading_graph.py` — 构造函数调用 `discover_skills()`
15. 回归测试：确保原有 `selected_analysts=["market","fundamentals"]` 行为不变
16. 测试：`selected_analysts=["market","fundamentals","china_market"]` 正常工作

### 阶段4：与意图识别集成

17. 修改 `intent_service.py` — 从 Registry 动态获取分析类型
18. 修改 `simple_analysis_service.py` — 支持动态分析类型配置
19. 端到端测试：意图识别 → 动态 Skill 选择 → 分析执行

### 阶段5：清理

20. 废弃 `setup.py` 中的 if/elif 分支（保留文件用于兼容，标记 deprecated）
21. 废弃 `conditional_logic.py` 中的重复方法
22. 更新文档

---

## 九、风险与应对

| 风险 | 应对 |
|------|------|
| 动态 State 与 LangGraph 不兼容 | 已验证 `pydantic.create_model` 生成的 Model 可作为 StateGraph 的 state_schema |
| 改造过程中破坏现有功能 | 阶段1 只新增文件不改现有代码；阶段3 保持 `selected_analysts` 参数兼容 |
| 辩论节点依赖所有 report 字段 | Bull/Bear Researcher 的 prompt 动态拼接已注册 Skill 的报告字段，而非硬编码 4 个 |
| Skill 加载顺序影响结果 | `selected_analysts` 列表顺序决定执行顺序，与现有行为一致 |
| 性能影响 | `discover_skills()` 仅启动时调用一次，运行时无额外开销 |
