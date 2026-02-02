# 股票分析Web App 架构设计文档

> **文档范围**：本文档专注于**后端架构设计**，包括核心执行引擎、JSON策略格式、数据处理逻辑和MVP实现路线。
> 
> **相关文档**（后续编写）：
> - `02_api_specification.md`：API接口规范（Step 3完成后输出）
> - `03_frontend_design.md`：前端设计文档（API确定后设计）
> - `04_deployment_guide.md`：部署和CI/CD指南（MVP验证后编写）

---

## 项目概述

### 项目目的

本项目旨在构建一个**自助式股票分析Web应用**，让用户能够：

1. **选择股票**：从预存或实时更新的股票数据中选择感兴趣的标的
2. **选择分析策略**：从多种技术分析流派中选择或自定义策略
3. **获得分析结论**：基于所选策略，系统给出看多/看空/中性的信号
4. **理解分析逻辑**：（未来）通过LLM生成文字说明解释分析依据

### 核心设计理念

**策略即数据（Strategy as Data）**

- 所有分析策略使用**标准JSON格式**定义
- 用户可以通过自然语言描述、Pine Script代码或其他策略描述文本，由LLM转换为JSON
- 系统通过**通用执行引擎**解析并执行JSON策略
- **插件化架构**支持无限扩展新的指标和分析方法

### 产品定位

本产品定位为**傻瓜型股票分析工具**，专为对编程和复杂技术有心理障碍的投资者设计。核心原则：

- **零编程门槛**：用户通过选择预置策略或输入策略描述（自然语言、Pine Script等）即可进行分析
- **明确非竞争领域**：不与TradingView、QuantConnect等专业量化平台竞争
- **目标用户**：需要分析工具但不想学习编程的散户投资者
- **非目标用户**：专业量化交易员、机构投资者

### 技术选型

**后端**：
- **语言/框架**：Python + FastAPI
- **任务队列**：Celery + Redis

**任务队列的作用**：策略分析可能需要5-30秒（下载数据、计算指标）。为避免阻塞API响应，使用任务队列异步处理：用户提交请求 → 立即返回任务ID → 后台执行 → 通过任务ID查询结果。

- **数据库**：PostgreSQL（存储策略、用户数据）
- **缓存**：Redis（缓存股票数据）

**数据源**：
- **MVP阶段**：yfinance（美股数据）
- **未来扩展**：新闻API、宏观数据API等

**选择Python的理由**：
- 金融数据分析生态系统成熟（pandas、numpy、TA-Lib）
- LLM SDK支持完善（Anthropic、OpenAI）
- 与Executor架构天然契合
- 快速迭代，适合MVP开发

### 技术架构层次

```
┌─────────────────────────────────────────┐
│         用户界面层 (UI Layer)            │
│  - 股票选择器                            │
│  - 策略选择/定义                         │
│  - 结果展示                              │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│      策略定义层 (Strategy Layer)         │
│  - JSON策略格式                          │
│  - 策略描述 → JSON转换 (LLM)             │
│    (支持自然语言/Pine Script等)          │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│      执行引擎层 (Execution Layer)        │
│  - StrategyExecutor (核心控制器)         │
│  - OperationRegistry (插件注册表)        │
│  - Pipeline执行机制                      │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│      操作执行层 (Operator Layer)         │
│  - 数据加载器 (TimeSeriesLoader, etc.)   │
│  - 指标计算器 (IndicatorExecutor)        │
│  - 条件评估器 (ConditionExecutor)        │
│  - 逻辑组合器 (LogicCombinerExecutor)    │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│       数据源层 (Data Source Layer)       │
│  - yfinance (MVP阶段)                    │
│  - 用户输入事件                          │
│  - (未来) 新闻API、宏观数据等            │
└─────────────────────────────────────────┘
```

---

## 核心概念详解

### 1. Pipeline（管道）

**定义**：策略执行被组织为多个有序的阶段（stage），每个阶段包含多个操作（operation）

**标准阶段**：
1. `data_preparation`: 数据加载
2. `feature_engineering`: 特征计算（指标、事件特征等）
3. `condition_evaluation`: 条件判断
4. `signal_generation`: 信号输出

**优势**：
- 清晰的执行流程
- 易于理解和调试
- 支持复杂依赖关系

### 2. Operation（操作）

**定义**：最小的执行单元，完成一个特定任务

**必需属性**：
- `id`: 唯一标识符（供其他operation引用）
- `type`: 操作类型（决定使用哪个Executor）

**可选属性**：
- `params`: 参数字典
- `depends_on`: 依赖的operation id列表

**示例**：
```json
{
  "id": "sma_20",
  "type": "indicator",
  "indicator_type": "SMA",
  "params": {
    "period": 20,
    "source_field": "close"
  },
  "depends_on": ["price_data"]
}
```

### 3. Executor（执行器）

**定义**：实现具体operation逻辑的代码类

**接口规范**：
```python
class BaseExecutor(ABC):
    @abstractmethod
    def execute(
        self,
        params: Dict[str, Any],      # 来自JSON的params
        context: ExecutionContext,   # 全局共享信息
        dependencies: Dict[str, Any] # 依赖的结果
    ) -> Any:
        pass
```

**内置Executor类型**：
- `load_time_series`: 加载OHLCV等时间序列数据
- `load_events`: 加载事件数据
- `indicator`: 计算技术指标（SMA、RSI、MACD等）
- `event_feature`: 从事件提取特征
- `condition`: 评估条件（比较、交叉等）
- `logic_combiner`: 组合多个条件（AND、OR、NOT）

### 4. Context（上下文）

**定义**：在整个策略执行过程中共享的全局信息

**包含内容**：
```python
class ExecutionContext:
    symbol: str                    # 股票代码
    evaluation_date: datetime      # 评估日期
    raw_data: Dict[str, Any]      # 原始数据存储
    config: Dict[str, Any]        # 配置项
    debug_info: List[Dict]        # 调试日志
```

### 5. Dependencies（依赖）

**定义**：当前operation需要的前置operation的执行结果

**作用**：
- 构成有向无环图（DAG）
- 自动确定执行顺序
- 支持数据流传递

---

## JSON策略格式规范

### 完整格式模板

```json
{
  "strategy_name": "策略名称",
  "version": "版本号",
  "description": "策略描述（可选）",
  
  "pipeline": [
    {
      "stage": "data_preparation",
      "description": "数据加载阶段",
      "operations": [
        {
          "id": "price_data",
          "type": "load_time_series",
          "params": { /* ... */ }
        }
      ]
    },
    {
      "stage": "feature_engineering",
      "description": "特征计算阶段",
      "operations": [
        {
          "id": "sma_20",
          "type": "indicator",
          "params": { /* ... */ },
          "depends_on": ["price_data"]
        }
      ]
    },
    {
      "stage": "condition_evaluation",
      "description": "条件判断阶段",
      "operations": [
        {
          "id": "condition_1",
          "type": "condition",
          "params": { /* ... */ },
          "depends_on": ["sma_20"]
        }
      ]
    },
    {
      "stage": "signal_generation",
      "description": "信号输出阶段",
      "operations": [
        {
          "id": "final_signal",
          "type": "logic_combiner",
          "params": { /* ... */ },
          "depends_on": ["condition_1"]
        }
      ]
    }
  ],
  
  "metadata": {
    "author": "作者",
    "created_at": "创建日期",
    "tags": ["标签1", "标签2"],
    "min_history_days": 30  // 最少需要多少天历史数据
  }
}
```

### Operation类型详解

#### 1. `load_time_series` - 加载时间序列数据

**用途**：加载股票价格、成交量等连续时间序列数据

**参数**：
```json
{
  "id": "price_data",
  "type": "load_time_series",
  "data_type": "ohlcv",
  "params": {
    "source": "yfinance",
    "period": "2y",      // 时间范围：1d, 5d, 1mo, 3mo, 6mo, 1y, 2y, 5y, max
    "interval": "1d"     // 时间粒度（可选，默认"1d"）
  }
}
```

**参数说明**：
- `source`: 数据源（MVP仅支持"yfinance"）
- `period`: 历史数据时间范围
- `interval`: 时间粒度，支持的值：
  - `"1m"`, `"5m"`, `"15m"`, `"30m"` - 分钟线
  - `"1h"`, `"4h"` - 小时线
  - `"1d"` - 日线（**MVP默认值，其他值暂不支持**）
  - `"1wk"` - 周线
  - `"1mo"` - 月线

**MVP限制**：当前版本interval固定为`"1d"`（日线），未来版本将支持其他时间粒度。

**返回**：pandas.DataFrame，包含 open, high, low, close, volume 列

#### 2. `load_events` - 加载事件数据

**用途**：加载用户输入的事件或从外部源获取的事件

**参数**：
```json
{
  "id": "user_events",
  "type": "load_events",
  "params": {
    "source": "user_input"  // MVP阶段仅支持 user_input
  }
}
```

**返回**：List[Event]，事件对象列表

**事件对象格式**：

```python
{
  "date": "2024-11-15",           # ISO格式日期
  "type": "earnings",             # 事件类型
  "description": "Q3财报超预期",   # 描述
  "sentiment": "positive",        # 情绪：positive/negative/neutral
  "impact_score": 8.0,            # 影响程度 1-10
  "source": "user_manual"         # 来源
}
```

**MVP限制**：当前使用单一sentiment + impact_score的简化模型。对于"双刃剑"事件（如"巨额融资"既有正面也有负面影响），用户可以输入两个事件表达。未来可扩展为`positive_impact`和`negative_impact`分离的模型。

#### 3. `indicator` - 计算技术指标

**用途**：计算各种技术分析指标


**MVP支持的指标类型**（可无限扩展）：
- `SMA`: 简单移动平均
- `EMA`: 指数移动平均
- `RSI`: 相对强弱指标
- `MACD`: 平滑异同移动平均线

**扩展性说明**：
- Python通过TA-Lib（200+指标）、pandas-ta（130+指标）等库支持海量技术指标
- 添加新指标只需在`IndicatorExecutor`中添加对应的分支逻辑
- 未来可通过LLM根据用户描述自动生成自定义指标
- 详见"扩展指南"章节

**参数示例 - SMA**：
```json
{
  "id": "sma_20",
  "type": "indicator",
  "indicator_type": "SMA",
  "params": {
    "period": 20,              // 周期
    "source_field": "close"    // 源字段：close, open, high, low
  },
  "depends_on": ["price_data"]
}
```

**参数示例 - RSI**：
```json
{
  "id": "rsi_14",
  "type": "indicator",
  "indicator_type": "RSI",
  "params": {
    "period": 14,
    "source_field": "close"
  },
  "depends_on": ["price_data"]
}
```

**参数示例 - MACD**：
```json
{
  "id": "macd",
  "type": "indicator",
  "indicator_type": "MACD",
  "params": {
    "fast_period": 12,
    "slow_period": 26,
    "signal_period": 9,
    "source_field": "close"
  },
  "depends_on": ["price_data"]
}
```

**返回**：
- SMA/EMA/RSI: pandas.Series
- MACD: pandas.DataFrame (包含 macd, signal, histogram 列)

#### 4. `event_feature` - 提取事件特征

**用途**：从事件数据中提取数值特征

**支持的度量（metric）**：
- `count`: 事件总数
- `positive_count`: 正面事件数
- `negative_count`: 负面事件数
- `net_sentiment`: 净情绪（正面 - 负面）
- `weighted_sentiment`: 加权情绪（考虑impact_score）
- `days_since_last`: 距离上次事件的天数

**参数示例**：
```json
{
  "id": "recent_sentiment",
  "type": "event_feature",
  "params": {
    "window_days": 30,              // 时间窗口
    "metric": "weighted_sentiment"  // 度量类型
  },
  "depends_on": ["user_events"]
}
```

**返回**：float（数值特征）

#### 5. `condition` - 评估条件

**用途**：评估各种条件，返回布尔值

**支持的条件类型**：

##### a) `comparison` - 数值比较

```json
{
  "id": "rsi_oversold",
  "type": "condition",
  "condition_type": "comparison",
  "params": {
    "indicator": "rsi_14",  // 要比较的指标id
    "operator": "<",        // 运算符：>, <, >=, <=, ==
    "value": 30             // 阈值
  },
  "depends_on": ["rsi_14"]
}
```

##### b) `crossover` - 交叉判断（金叉/死叉）

```json
{
  "id": "golden_cross",
  "type": "condition",
  "condition_type": "crossover",
  "params": {
    "indicator1": "sma_5",   // 快线
    "indicator2": "sma_20",  // 慢线
    "direction": "above"     // above=金叉, below=死叉
  },
  "depends_on": ["sma_5", "sma_20"]
}
```

##### c) `range` - 区间判断

```json
{
  "id": "rsi_neutral",
  "type": "condition",
  "condition_type": "range",
  "params": {
    "indicator": "rsi_14",
    "min": 30,
    "max": 70
  },
  "depends_on": ["rsi_14"]
}
```

**返回**：bool（True/False）

#### 6. `logic_combiner` - 逻辑组合

**用途**：组合多个条件，产生最终信号

**支持的逻辑**：
- `AND`: 所有条件都为True
- `OR`: 至少一个条件为True
- `NOT`: 取反（仅支持单个输入）

**参数示例**：
```json
{
  "id": "final_signal",
  "type": "logic_combiner",
  "params": {
    "logic": "AND",
    "inputs": ["condition1", "condition2"],  // 要组合的条件id列表
    "output_mapping": {
      "true": "bullish",   // 条件满足时的输出
      "false": "neutral"   // 条件不满足时的输出
    }
  },
  "depends_on": ["condition1", "condition2"]
}
```

**返回**：string（根据output_mapping决定）

---

## 项目结构

以下是**建议的项目结构**，实现者可以根据需要调整，但应保持逻辑分层清晰。

### 目录组织

```
stock-analysis-backend/
├── app/
│   ├── __init__.py
│   ├── main.py                    # FastAPI应用入口（Step 3实现）
│   │
│   ├── core/                      # 核心执行引擎（Step 1）
│   │   ├── __init__.py
│   │   ├── context.py             # ExecutionContext, Event类
│   │   ├── base.py                # BaseExecutor抽象基类
│   │   ├── registry.py            # OperationRegistry注册表
│   │   └── executor.py            # StrategyExecutor执行引擎
│   │
│   ├── operators/                 # 各种Executor实现（Step 2）
│   │   ├── __init__.py
│   │   ├── loaders.py             # TimeSeriesLoader, EventLoader
│   │   ├── indicators.py          # IndicatorExecutor
│   │   ├── events.py              # EventFeatureExecutor
│   │   └── conditions.py          # ConditionExecutor, LogicCombinerExecutor
│   │
│   ├── api/                       # API层（Step 3）
│   │   ├── __init__.py
│   │   ├── routes.py              # API路由定义
│   │   └── models.py              # Pydantic请求/响应模型
│   │
│   └── strategies/                # 预置策略（可选）
│       ├── __init__.py
│       └── builtin.py             # 内置策略JSON定义
│
├── tests/                         # 测试文件
│   ├── __init__.py
│   ├── test_step1_core.py         # Step 1: 核心引擎测试
│   ├── test_step2_executors.py    # Step 2: Executor库测试
│   ├── test_step3_api.py          # Step 3: API接口测试
│   └── fixtures/                  # 测试数据
│       └── sample_strategies.json
│
├── requirements.txt               # Python依赖
├── .gitignore
├── README.md
└── pytest.ini                     # pytest配置
```

### 文件职责说明

**核心层（`app/core/`）**：
- 不依赖FastAPI，可独立测试
- 包含Pipeline执行引擎的核心逻辑
- 这是整个系统的"大脑"

**操作层（`app/operators/`）**：
- 所有Executor的具体实现
- 每个文件负责一类操作（数据加载、指标计算、条件判断等）
- 可独立进行单元测试

**API层（`app/api/`）**：
- FastAPI相关代码
- 对外暴露HTTP接口
- 负责请求验证和响应格式化

**测试层（`tests/`）**：
- 按实现步骤组织测试文件
- 每个Step有对应的测试文件
- 便于增量验证

### 开发顺序建议

1. **Step 1**：实现`core/`目录下所有文件 + `operators/loaders.py`（基础版）+ `operators/indicators.py`（仅SMA）
2. **Step 2**：完成`operators/`目录下所有文件
3. **Step 3**：实现`api/`目录
4. **Step 4**（可选）：添加任务队列支持

---

## 完整代码实现

### 重要说明

以下代码是**参考实现**，不是强制规范。实现者（人类或AI）有权在谨慎考虑的基础上进行调整和优化。

**核心约束**（必须遵守）：
- 必须遵循JSON策略格式规范
- 必须实现Pipeline → Stage → Operation → Executor的逻辑流程
- 必须保持各组件的职责分离

**灵活部分**（可以调整）：
- 具体的代码写法和算法实现
- 类的组织方式和文件结构
- 错误处理和日志机制
- 性能优化方式

### 依赖库

**必需的Python库**：
```bash
pip install pandas numpy yfinance
```

**完整依赖列表**：
- `pandas` - 数据处理
- `numpy` - 数值计算
- `yfinance` - 股票数据获取
- `fastapi` - API框架（后端实现时需要）
- `celery`, `redis` - 异步任务（后端实现时需要）

**Python版本**：建议 Python 3.9+

### 基础数据结构

```python
from abc import ABC, abstractmethod  # ABC: Abstract Base Class（抽象基类），Python标准库
from typing import Any, Dict, List, Optional
import pandas as pd
from datetime import datetime, timedelta


class ExecutionContext:
    """
    执行上下文：存储策略执行过程中的全局信息
    
    作用：
    - 避免在operations之间重复传递参数
    - 提供统一的数据存储位置
    - 记录调试日志
    """
    def __init__(self, symbol: str, evaluation_date: Optional[datetime] = None):
        self.symbol = symbol
        self.evaluation_date = evaluation_date or datetime.now()
        self.raw_data = {}  # 存储原始数据：{"key": data}
        self.config = {
            "data_source": "yfinance"  # 默认数据源
        }
        self.debug_info = []  # 调试日志
    
    def add_raw_data(self, key: str, data: Any):
        """添加原始数据"""
        self.raw_data[key] = data
    
    def get_raw_data(self, key: str) -> Any:
        """获取原始数据"""
        if key not in self.raw_data:
            raise KeyError(f"Raw data '{key}' not found")
        return self.raw_data[key]
    
    def log_debug(self, message: str):
        """记录调试信息"""
        self.debug_info.append({
            "timestamp": datetime.now(),
            "message": message
        })


class Event:
    """
    事件数据结构
    
    表示离散的信息冲击（如财报、政策、管理层变动）
    """
    def __init__(
        self,
        date: datetime,
        event_type: str,
        description: str,
        sentiment: str,
        impact_score: float = 5.0,
        source: str = "user_manual"
    ):
        self.date = date
        self.event_type = event_type
        self.description = description
        self.sentiment = sentiment  # "positive", "negative", "neutral"
        self.impact_score = impact_score  # 1-10
        self.source = source
    
    def to_dict(self) -> Dict:
        """转换为字典（用于JSON序列化）"""
        return {
            "date": self.date.isoformat(),
            "type": self.event_type,
            "description": self.description,
            "sentiment": self.sentiment,
            "impact_score": self.impact_score,
            "source": self.source
        }
    
    @classmethod
    def from_dict(cls, data: Dict) -> 'Event':
        """从字典创建Event对象"""
        return cls(
            date=datetime.fromisoformat(data["date"]),
            event_type=data["type"],
            description=data["description"],
            sentiment=data["sentiment"],
            impact_score=data.get("impact_score", 5.0),
            source=data.get("source", "user_manual")
        )


class BaseExecutor(ABC):
    """
    执行器抽象基类（ABC = Abstract Base Class）
    
    作用：
    - 定义统一的接口规范，确保所有Executor都实现execute方法
    - 通过@abstractmethod装饰器强制子类实现（不实现会报错）
    - 类似于Java中的interface或abstract class
    
    所有执行器必须继承此类并实现execute方法
    """
    @abstractmethod
    def execute(
        self,
        params: Dict[str, Any],
        context: ExecutionContext,
        dependencies: Dict[str, Any]
    ) -> Any:
        """
        执行operation的核心逻辑
        
        Args:
            params: 来自JSON的params字段
            context: 全局共享的执行上下文
            dependencies: 依赖的operation结果 {"op_id": result}
        
        Returns:
            执行结果（类型根据executor而定）
        """
        pass
```

### 核心组件

```python
class OperationRegistry:
    """
    操作注册表：管理所有operation type及其执行器
    
    设计模式：工厂模式
    作用：解耦type字符串与执行器实现
    """
    def __init__(self):
        self._executors: Dict[str, BaseExecutor] = {}
        self._register_builtin_executors()
    
    def _register_builtin_executors(self):
        """注册内置执行器"""
        self.register("load_time_series", TimeSeriesLoader())
        self.register("load_events", EventLoader())
        self.register("indicator", IndicatorExecutor())
        self.register("event_feature", EventFeatureExecutor())
        self.register("condition", ConditionExecutor())
        self.register("logic_combiner", LogicCombinerExecutor())
    
    def register(self, operation_type: str, executor: BaseExecutor):
        """
        注册新的operation type
        
        允许插件式扩展
        """
        if not isinstance(executor, BaseExecutor):
            raise TypeError(f"Executor must be BaseExecutor, got {type(executor)}")
        self._executors[operation_type] = executor
    
    def get_executor(self, operation_type: str) -> BaseExecutor:
        """获取指定type的执行器"""
        if operation_type not in self._executors:
            raise ValueError(
                f"Unknown operation type: '{operation_type}'. "
                f"Available: {list(self._executors.keys())}"
            )
        return self._executors[operation_type]


class StrategyExecutor:
    """
    策略执行引擎
    
    核心控制器：解析JSON并执行策略
    """
    def __init__(self):
        self.registry = OperationRegistry()
    
    def execute(
        self,
        strategy_json: Dict,
        symbol: str,
        evaluation_date: Optional[datetime] = None,
        user_data: Optional[Dict[str, Any]] = None
    ) -> Dict[str, Any]:
        """
        执行策略
        
        Args:
            strategy_json: 策略JSON定义
            symbol: 股票代码
            evaluation_date: 评估日期（默认今天）
            user_data: 用户提供的数据（如事件列表），格式: {"user_events": [...]}
        
        流程：
        1. 创建执行上下文
        2. 注入用户数据到context
        3. 按stage顺序遍历pipeline
        4. 对每个operation：解析依赖 → 获取执行器 → 执行 → 存储结果
        5. 返回最终结果
        """
        # 1. 创建上下文
        context = ExecutionContext(symbol, evaluation_date)
        context.log_debug(f"开始执行: {strategy_json.get('strategy_name', 'Unnamed')}")
        
        # 2. 注入用户数据
        if user_data:
            for key, value in user_data.items():
                context.add_raw_data(key, value)
                context.log_debug(f"注入用户数据: {key}")
        
        # 3. 存储所有operation结果
        results = {}
        
        # 4. 按pipeline顺序执行
        pipeline = strategy_json.get("pipeline", [])
        
        for stage in pipeline:
            stage_name = stage.get("stage", "unnamed")
            operations = stage.get("operations", [])
            
            context.log_debug(f"阶段: {stage_name}")
            
            for operation in operations:
                op_id = operation["id"]
                op_type = operation["type"]
                op_params = operation.get("params", {})
                op_deps = operation.get("depends_on", [])
                
                # 解析依赖
                resolved_deps = self._resolve_dependencies(op_deps, results)
                
                # 获取执行器并执行
                executor = self.registry.get_executor(op_type)
                
                try:
                    result = executor.execute(op_params, context, resolved_deps)
                    results[op_id] = result
                    context.log_debug(f"  ✓ {op_id}")
                except Exception as e:
                    context.log_debug(f"  ✗ {op_id}: {str(e)}")
                    raise RuntimeError(f"Operation '{op_id}' failed: {e}") from e
        
        # 5. 返回结果
        final_op_id = pipeline[-1]["operations"][-1]["id"]
        final_signal = results.get(final_op_id)
        
        return {
            "signal": final_signal,
            "timestamp": context.evaluation_date,
            "symbol": symbol,
            "all_results": results,
            "debug_info": context.debug_info
        }
    
    def _resolve_dependencies(
        self,
        dep_ids: List[str],
        results: Dict[str, Any]
    ) -> Dict[str, Any]:
        """解析依赖项"""
        resolved = {}
        for dep_id in dep_ids:
            if dep_id not in results:
                raise KeyError(f"Dependency '{dep_id}' not found")
            resolved[dep_id] = results[dep_id]
        return resolved
```

### 具体Executor实现

```python
class TimeSeriesLoader(BaseExecutor):
    """时间序列数据加载器（价格、成交量等）"""
    
    def execute(self, params, context, dependencies) -> pd.DataFrame:
        """
        加载OHLCV数据
        
        MVP: 仅支持yfinance + 日线数据(interval="1d")
        未来: 支持多种时间粒度
        """
        source = params.get("source", "yfinance")
        period = params.get("period", "1y")
        interval = params.get("interval", "1d")  # 时间粒度，MVP默认日线
        
        # MVP限制：仅支持日线
        if interval != "1d":
            raise ValueError(
                f"MVP版本仅支持日线数据(interval='1d')，"
                f"当前请求的interval='{interval}'暂不支持"
            )
        
        if source == "yfinance":
            import yfinance as yf
            ticker = yf.Ticker(context.symbol)
            # 使用interval参数（虽然MVP固定为1d，但保持API一致性）
            df = ticker.history(period=period, interval=interval)
            # 标准化列名为小写
            df.columns = [col.lower() for col in df.columns]
            context.log_debug(f"    加载了 {len(df)} 条{interval}数据")
            return df
        else:
            raise ValueError(f"不支持的数据源: {source}")


class EventLoader(BaseExecutor):
    """事件数据加载器"""
    
    def execute(self, params, context, dependencies) -> List[Event]:
        """
        加载事件
        
        MVP: 从context读取用户输入的事件
        """
        source = params.get("source", "user_input")
        
        if source == "user_input":
            events_data = context.raw_data.get("user_events", [])
            events = [Event.from_dict(e) for e in events_data]
            context.log_debug(f"    加载了 {len(events)} 个事件")
            return events
        else:
            raise ValueError(f"不支持的事件源: {source}")


class IndicatorExecutor(BaseExecutor):
    """技术指标计算器"""
    
    def execute(self, params, context, dependencies) -> pd.Series:
        """
        计算技术指标
        
        支持：SMA, EMA, RSI, MACD
        """
        indicator_type = params.get("indicator_type")
        period = params.get("period")
        source_field = params.get("source_field", "close")
        
        # 获取价格数据（第一个依赖）
        price_data = list(dependencies.values())[0]
        source_series = price_data[source_field]
        
        # 计算指标
        if indicator_type == "SMA":
            result = source_series.rolling(window=period).mean()
        
        elif indicator_type == "EMA":
            result = source_series.ewm(span=period, adjust=False).mean()
        
        elif indicator_type == "RSI":
            result = self._calculate_rsi(source_series, period)
        
        elif indicator_type == "MACD":
            fast = params.get("fast_period", 12)
            slow = params.get("slow_period", 26)
            signal = params.get("signal_period", 9)
            result = self._calculate_macd(source_series, fast, slow, signal)
        
        else:
            raise ValueError(f"不支持的指标: {indicator_type}")
        
        return result
    
    def _calculate_rsi(self, prices: pd.Series, period: int) -> pd.Series:
        """计算RSI"""
        delta = prices.diff()
        gain = delta.where(delta > 0, 0)
        loss = -delta.where(delta < 0, 0)
        avg_gain = gain.ewm(span=period, adjust=False).mean()
        avg_loss = loss.ewm(span=period, adjust=False).mean()
        rs = avg_gain / avg_loss
        return 100 - (100 / (1 + rs))
    
    def _calculate_macd(self, prices, fast, slow, signal) -> pd.DataFrame:
        """计算MACD"""
        ema_fast = prices.ewm(span=fast, adjust=False).mean()
        ema_slow = prices.ewm(span=slow, adjust=False).mean()
        macd = ema_fast - ema_slow
        signal_line = macd.ewm(span=signal, adjust=False).mean()
        histogram = macd - signal_line
        return pd.DataFrame({
            "macd": macd,
            "signal": signal_line,
            "histogram": histogram
        })


class EventFeatureExecutor(BaseExecutor):
    """事件特征提取器"""
    
    def execute(self, params, context, dependencies) -> float:
        """
        从事件提取数值特征
        
        支持：count, positive_count, negative_count, 
              net_sentiment, weighted_sentiment, days_since_last
        """
        window_days = params.get("window_days", 30)
        metric = params.get("metric")
        
        # 获取事件列表
        events = list(dependencies.values())[0]
        
        # 计算时间窗口
        end_date = context.evaluation_date
        start_date = end_date - timedelta(days=window_days)
        
        # 筛选窗口内事件
        recent_events = [e for e in events if start_date <= e.date <= end_date]
        
        # 计算特征
        if metric == "count":
            result = len(recent_events)
        elif metric == "positive_count":
            result = sum(1 for e in recent_events if e.sentiment == "positive")
        elif metric == "negative_count":
            result = sum(1 for e in recent_events if e.sentiment == "negative")
        elif metric == "net_sentiment":
            pos = sum(1 for e in recent_events if e.sentiment == "positive")
            neg = sum(1 for e in recent_events if e.sentiment == "negative")
            result = pos - neg
        elif metric == "weighted_sentiment":
            score = 0.0
            for e in recent_events:
                if e.sentiment == "positive":
                    score += e.impact_score
                elif e.sentiment == "negative":
                    score -= e.impact_score
            result = score
        elif metric == "days_since_last":
            if recent_events:
                last_event = max(recent_events, key=lambda e: e.date)
                result = (end_date - last_event.date).days
            else:
                result = 999
        else:
            raise ValueError(f"不支持的metric: {metric}")
        
        return result


class ConditionExecutor(BaseExecutor):
    """条件评估器"""
    
    def execute(self, params, context, dependencies) -> bool:
        """
        评估条件
        
        支持：comparison, crossover, range
        """
        condition_type = params.get("condition_type")
        
        if condition_type == "comparison":
            return self._eval_comparison(params, dependencies)
        elif condition_type == "crossover":
            return self._eval_crossover(params, dependencies)
        elif condition_type == "range":
            return self._eval_range(params, dependencies)
        else:
            raise ValueError(f"不支持的条件类型: {condition_type}")
    
    def _eval_comparison(self, params, deps) -> bool:
        """数值比较"""
        indicator_id = params["indicator"]
        operator = params["operator"]
        threshold = params["value"]
        
        value = deps[indicator_id]
        if isinstance(value, pd.Series):
            value = value.iloc[-1]
        
        if operator == ">":
            return value > threshold
        elif operator == "<":
            return value < threshold
        elif operator == ">=":
            return value >= threshold
        elif operator == "<=":
            return value <= threshold
        elif operator == "==":
            return value == threshold
        else:
            raise ValueError(f"不支持的运算符: {operator}")
    
    def _eval_crossover(self, params, deps) -> bool:
        """交叉判断（金叉/死叉）"""
        ind1_id = params["indicator1"]
        ind2_id = params["indicator2"]
        direction = params["direction"]
        
        ind1 = deps[ind1_id]
        ind2 = deps[ind2_id]
        
        # 当前和前一个时间点
        ind1_curr = ind1.iloc[-1]
        ind1_prev = ind1.iloc[-2]
        ind2_curr = ind2.iloc[-1]
        ind2_prev = ind2.iloc[-2]
        
        if direction == "above":
            # 金叉：之前在下，现在在上
            return (ind1_prev <= ind2_prev) and (ind1_curr > ind2_curr)
        elif direction == "below":
            # 死叉：之前在上，现在在下
            return (ind1_prev >= ind2_prev) and (ind1_curr < ind2_curr)
        else:
            raise ValueError(f"不支持的direction: {direction}")
    
    def _eval_range(self, params, deps) -> bool:
        """区间判断"""
        indicator_id = params["indicator"]
        min_val = params["min"]
        max_val = params["max"]
        
        value = deps[indicator_id]
        if isinstance(value, pd.Series):
            value = value.iloc[-1]
        
        return min_val <= value <= max_val


class LogicCombinerExecutor(BaseExecutor):
    """逻辑组合器"""
    
    def execute(self, params, context, dependencies) -> str:
        """
        组合多个条件
        
        支持：AND, OR, NOT
        """
        logic = params["logic"]
        input_ids = params["inputs"]
        output_mapping = params.get("output_mapping", {
            "true": "bullish",
            "false": "bearish"
        })
        
        # 获取所有条件结果
        condition_results = [dependencies[cid] for cid in input_ids]
        
        # 执行逻辑运算
        if logic == "AND":
            combined = all(condition_results)
        elif logic == "OR":
            combined = any(condition_results)
        elif logic == "NOT":
            if len(condition_results) != 1:
                raise ValueError("NOT需要恰好1个输入")
            combined = not condition_results[0]
        else:
            raise ValueError(f"不支持的逻辑: {logic}")
        
        # 映射到输出
        result = output_mapping["true"] if combined else output_mapping["false"]
        
        return result
```

---

## 使用示例

### 示例1：简单双均线策略

```python
# 策略逻辑：5日均线上穿20日均线时看多

strategy_json = {
    "strategy_name": "双均线金叉策略",
    "version": "1.0",
    
    "pipeline": [
        {
            "stage": "data_preparation",
            "operations": [
                {
                    "id": "price_data",
                    "type": "load_time_series",
                    "data_type": "ohlcv",
                    "params": {
                        "source": "yfinance",
                        "period": "6mo"
                    }
                }
            ]
        },
        {
            "stage": "feature_engineering",
            "operations": [
                {
                    "id": "sma_5",
                    "type": "indicator",
                    "indicator_type": "SMA",
                    "params": {
                        "period": 5,
                        "source_field": "close"
                    },
                    "depends_on": ["price_data"]
                },
                {
                    "id": "sma_20",
                    "type": "indicator",
                    "indicator_type": "SMA",
                    "params": {
                        "period": 20,
                        "source_field": "close"
                    },
                    "depends_on": ["price_data"]
                }
            ]
        },
        {
            "stage": "condition_evaluation",
            "operations": [
                {
                    "id": "golden_cross",
                    "type": "condition",
                    "condition_type": "crossover",
                    "params": {
                        "indicator1": "sma_5",
                        "indicator2": "sma_20",
                        "direction": "above"
                    },
                    "depends_on": ["sma_5", "sma_20"]
                }
            ]
        },
        {
            "stage": "signal_generation",
            "operations": [
                {
                    "id": "final_signal",
                    "type": "logic_combiner",
                    "params": {
                        "logic": "AND",
                        "inputs": ["golden_cross"],
                        "output_mapping": {
                            "true": "bullish",
                            "false": "neutral"
                        }
                    },
                    "depends_on": ["golden_cross"]
                }
            ]
        }
    ]
}

# 执行策略
executor = StrategyExecutor()
result = executor.execute(strategy_json, symbol="AAPL")

print(f"信号: {result['signal']}")
print(f"时间: {result['timestamp']}")
```

### 示例2：RSI + 事件驱动策略

```python
# 策略逻辑：RSI超卖 + 最近有正面事件 → 看多

strategy_json = {
    "strategy_name": "RSI超卖+事件驱动",
    "version": "1.0",
    
    "pipeline": [
        {
            "stage": "data_preparation",
            "operations": [
                {
                    "id": "price_data",
                    "type": "load_time_series",
                    "data_type": "ohlcv",
                    "params": {"source": "yfinance", "period": "1y"}
                },
                {
                    "id": "events",
                    "type": "load_events",
                    "params": {"source": "user_input"}
                }
            ]
        },
        {
            "stage": "feature_engineering",
            "operations": [
                {
                    "id": "rsi_14",
                    "type": "indicator",
                    "indicator_type": "RSI",
                    "params": {"period": 14, "source_field": "close"},
                    "depends_on": ["price_data"]
                },
                {
                    "id": "event_score",
                    "type": "event_feature",
                    "params": {
                        "window_days": 30,
                        "metric": "weighted_sentiment"
                    },
                    "depends_on": ["events"]
                }
            ]
        },
        {
            "stage": "condition_evaluation",
            "operations": [
                {
                    "id": "rsi_oversold",
                    "type": "condition",
                    "condition_type": "comparison",
                    "params": {
                        "indicator": "rsi_14",
                        "operator": "<",
                        "value": 40
                    },
                    "depends_on": ["rsi_14"]
                },
                {
                    "id": "positive_events",
                    "type": "condition",
                    "condition_type": "comparison",
                    "params": {
                        "indicator": "event_score",
                        "operator": ">",
                        "value": 0
                    },
                    "depends_on": ["event_score"]
                }
            ]
        },
        {
            "stage": "signal_generation",
            "operations": [
                {
                    "id": "final_signal",
                    "type": "logic_combiner",
                    "params": {
                        "logic": "AND",
                        "inputs": ["rsi_oversold", "positive_events"],
                        "output_mapping": {
                            "true": "bullish",
                            "false": "neutral"
                        }
                    },
                    "depends_on": ["rsi_oversold", "positive_events"]
                }
            ]
        }
    ]
}

# 准备事件数据（用户输入）
user_events = [
    {
        "date": "2024-11-01",
        "type": "earnings",
        "description": "Q3财报超预期",
        "sentiment": "positive",
        "impact_score": 8.0
    }
]

# 执行策略
executor = StrategyExecutor()

result = executor.execute(
    strategy_json=strategy_json,
    symbol="AAPL",
    user_data={"user_events": user_events}  # 通过user_data参数注入事件
)
```

---

## 扩展指南

### 如何添加新的技术指标

1. 在`IndicatorExecutor`中添加新的分支：

```python
elif indicator_type == "BOLLINGER":
    window = params.get("period", 20)
    std_dev = params.get("std_dev", 2)
    
    sma = source_series.rolling(window=window).mean()
    std = source_series.rolling(window=window).std()
    
    upper_band = sma + (std * std_dev)
    lower_band = sma - (std * std_dev)
    
    result = pd.DataFrame({
        "middle": sma,
        "upper": upper_band,
        "lower": lower_band
    })
```

2. JSON中使用：

```json
{
  "id": "bollinger",
  "type": "indicator",
  "indicator_type": "BOLLINGER",
  "params": {
    "period": 20,
    "std_dev": 2,
    "source_field": "close"
  },
  "depends_on": ["price_data"]
}
```

### 如何添加新的Executor类型

1. 创建新的Executor类：

```python
class CustomFeatureExecutor(BaseExecutor):
    """自定义特征提取器"""
    
    def execute(self, params, context, dependencies):
        # 你的逻辑
        return result
```

2. 注册到Registry：

```python
# 在OperationRegistry._register_builtin_executors()中
self.register("custom_feature", CustomFeatureExecutor())
```

3. JSON中使用：

```json
{
  "id": "my_feature",
  "type": "custom_feature",
  "params": { ... },
  "depends_on": [...]
}
```

### 未来扩展方向

#### Phase 2: 多时间粒度支持

移除MVP的interval限制，支持分钟线、小时线、周线等：

```python
# 在TimeSeriesLoader中移除限制
def execute(self, params, context, dependencies) -> pd.DataFrame:
    source = params.get("source", "yfinance")
    period = params.get("period", "1y")
    interval = params.get("interval", "1d")
    
    # 移除这个检查即可支持所有时间粒度
    # if interval != "1d":
    #     raise ValueError(...)
    
    if source == "yfinance":
        import yfinance as yf
        ticker = yf.Ticker(context.symbol)
        df = ticker.history(period=period, interval=interval)
        # ...
```

使用示例：
```json
{
  "id": "price_data_5m",
  "type": "load_time_series",
  "params": {
    "source": "yfinance",
    "period": "5d",
    "interval": "5m"  // 5分钟线
  }
}
```

#### Phase 3: 横向对比

添加`CrossSectionalFeatureExecutor`支持多股票对比：

```json
{
  "id": "relative_strength",
  "type": "cross_sectional_feature",
  "params": {
    "target": "AAPL",
    "benchmark": "^IXIC",
    "metric": "return_spread",
    "window": 20
  }
}
```

#### Phase 4: LLM集成

- 策略描述 → JSON转换（支持自然语言、Pine Script、论坛策略文本等）
- 质性分析（护城河、竞争优势）
- 智能解读信号

#### Phase 5: 高级数据源

- 新闻情绪API
- 宏观经济数据（FRED）
- 资金流向数据

---

## 常见问题

### Q1: 为什么要用JSON而不是直接写代码？

**回答**：
1. **解耦**：策略定义与执行逻辑分离
2. **LLM友好**：JSON易于生成和解析
3. **用户友好**：小白用户可以通过UI或策略描述（自然语言/Pine Script等）创建策略
4. **可维护**：修改策略不需要改代码

### Q2: Dependencies机制如何工作？

**回答**：
- 每个operation有唯一id
- `depends_on`列出它需要的前置operation的id
- 执行引擎自动按依赖顺序执行（DAG拓扑排序）
- 前置operation的结果通过dependencies参数传递

### Q3: 如何处理数据缺失或API失败？

**回答**（未来实现）：
- 添加`error_handling`字段到JSON
- 支持降级策略（如：使用缓存数据）
- 标记必需vs可选的operation

### Q4: 能否支持分钟级数据？

**回答**：
- 架构已支持（通过`interval`参数）
- MVP阶段仅实现日线（`interval="1d"`）
- 未来只需在`TimeSeriesLoader`中移除MVP限制

---

## MVP实现路线图

### 开发原则

本项目采用**增量式开发**策略，确保每个步骤都可独立测试和验证：

- **小步快跑**：每个Step独立可测，降低风险
- **人工验证**：完成一步，通过unit test和Postman验证后再进入下一步
- **成果固化**：前面的步骤测试通过后，代码已可靠，后续开发基于稳固基础
- **AI友好**：清晰的边界让AI（或人类）更容易聚焦当前任务

### Step 1：核心引擎验证（预计1-2天）

**目标**：证明Pipeline执行机制可以工作

**实现清单**：
```
[ ] app/core/context.py      - ExecutionContext, Event
[ ] app/core/base.py         - BaseExecutor
[ ] app/core/registry.py     - OperationRegistry
[ ] app/core/executor.py     - StrategyExecutor
[ ] app/operators/loaders.py - TimeSeriesLoader（仅yfinance基础功能）
[ ] app/operators/indicators.py - IndicatorExecutor（仅实现SMA）
```

**测试代码**：
```python
# tests/test_step1_core.py
import pytest
from app.core.executor import StrategyExecutor

def test_simple_sma_strategy():
    """测试最简单的SMA策略能否运行"""
    strategy = {
        "strategy_name": "测试策略",
        "version": "1.0",
        "pipeline": [
            {
                "stage": "data_preparation",
                "operations": [{
                    "id": "price_data",
                    "type": "load_time_series",
                    "data_type": "ohlcv",
                    "params": {"source": "yfinance", "period": "1mo"}
                }]
            },
            {
                "stage": "feature_engineering",
                "operations": [{
                    "id": "sma_20",
                    "type": "indicator",
                    "indicator_type": "SMA",
                    "params": {"period": 20, "source_field": "close"},
                    "depends_on": ["price_data"]
                }]
            }
        ]
    }
    
    executor = StrategyExecutor()
    result = executor.execute(strategy, symbol="AAPL")
    
    assert result is not None
    assert "all_results" in result
    assert "sma_20" in result["all_results"]

def test_context_creation():
    """测试ExecutionContext的基本功能"""
    from app.core.context import ExecutionContext
    context = ExecutionContext("AAPL")
    context.add_raw_data("test_key", {"data": "test"})
    assert context.get_raw_data("test_key") == {"data": "test"}
```

**手动验证**：
```python
# manual_test_step1.py
from app.core.executor import StrategyExecutor

strategy = {...}  # 如上
executor = StrategyExecutor()
result = executor.execute(strategy, "AAPL")
print(f"SMA20最新值: {result['all_results']['sma_20'].iloc[-1]}")
```

**验收标准**：
- ✅ 所有unit test通过
- ✅ 能成功加载AAPL的数据
- ✅ 能计算SMA并输出合理的数值
- ✅ Pipeline执行流程正确（从data_preparation到feature_engineering）

---

### Step 2：完整Executor库（预计2-3天）

**目标**：支持文档中定义的所有MVP功能

**实现清单**：
```
[ ] app/operators/loaders.py（完善）
    - EventLoader
    - TimeSeriesLoader增加interval参数处理
[ ] app/operators/indicators.py（完善）
    - 添加 EMA, RSI, MACD
[ ] app/operators/events.py
    - EventFeatureExecutor（所有metric类型）
[ ] app/operators/conditions.py
    - ConditionExecutor（comparison, crossover, range）
    - LogicCombinerExecutor（AND, OR, NOT）
```

**测试代码**：
```python
# tests/test_step2_executors.py

def test_all_indicators():
    """测试所有4个技术指标"""
    # 测试SMA, EMA, RSI, MACD
    pass

def test_event_features():
    """测试事件特征提取"""
    events = [
        {"date": "2024-11-01", "sentiment": "positive", "impact_score": 8.0, ...}
    ]
    # 测试各种metric: count, weighted_sentiment等
    pass

def test_conditions():
    """测试所有条件类型"""
    # 测试comparison, crossover, range
    pass

def test_example_strategy_1():
    """运行文档示例1：双均线策略"""
    # 完整策略JSON
    result = executor.execute(strategy, "AAPL")
    assert result["signal"] in ["bullish", "neutral"]

def test_example_strategy_2():
    """运行文档示例2：RSI+事件驱动策略"""
    # 完整策略JSON + 用户事件
    result = executor.execute(strategy, "AAPL", user_data={"user_events": [...]})
    assert result["signal"] in ["bullish", "neutral"]
```

**验收标准**：
- ✅ 所有unit test通过
- ✅ 文档中的示例1和示例2能成功运行
- ✅ 输出结果符合预期（看多/看空/中性信号正确）

---

### Step 3：FastAPI接口封装（预计1-2天）

**目标**：通过HTTP API暴露分析功能

**实现清单**：
```
[ ] app/api/models.py
    - AnalysisRequest (Pydantic model)
    - AnalysisResponse (Pydantic model)
[ ] app/api/routes.py
    - POST /api/analyze
    - GET /api/health (健康检查)
[ ] app/main.py
    - FastAPI应用初始化
    - 路由注册
```

**API定义**：
```python
# app/api/models.py
from pydantic import BaseModel
from typing import Dict, List, Optional

class AnalysisRequest(BaseModel):
    symbol: str                          # 股票代码
    strategy_json: Dict                  # 策略JSON
    user_data: Optional[Dict] = None     # 用户数据（如事件）

class AnalysisResponse(BaseModel):
    signal: str                          # bullish/bearish/neutral
    timestamp: str                       # 评估时间
    symbol: str                          # 股票代码
    details: Optional[Dict] = None       # 详细结果（可选）
```

**Postman测试**：
```json
POST http://localhost:8000/api/analyze

{
  "symbol": "AAPL",
  "strategy_json": {
    "strategy_name": "双均线策略",
    "pipeline": [...]
  },
  "user_data": null
}

Response:
{
  "signal": "bullish",
  "timestamp": "2026-02-01T10:30:00",
  "symbol": "AAPL"
}
```

**验收标准**：
- ✅ `uvicorn app.main:app --reload` 成功启动
- ✅ Postman能成功提交策略并收到响应
- ✅ 错误情况返回合理的HTTP状态码和错误信息
- ✅ GET /api/health 返回 200

---

### Step 4：任务队列（可选，性能优化）

**目标**：支持异步处理长时间计算

**说明**：此步骤为可选优化项，可在MVP验证后实施。

**实现清单**：
```
[ ] Celery任务定义
[ ] Redis配置
[ ] POST /api/analyze/async - 提交异步任务
[ ] GET /api/task/{task_id} - 查询任务状态
```

---

### 测试策略总结

| Step | Unit Test | 集成测试 | 手动测试 | 工具 |
|------|-----------|---------|---------|------|
| Step 1 | ✅ 核心类 | ✅ 简单策略 | ✅ Python脚本 | pytest |
| Step 2 | ✅ 所有Executor | ✅ 示例策略 | ✅ Python脚本 | pytest |
| Step 3 | ✅ API模型 | ✅ 端到端 | ✅ Postman | pytest + Postman |
| Step 4 | ✅ 任务逻辑 | ✅ 异步流程 | ✅ Postman | pytest + Postman |

---

## 总结

本架构的核心优势：

1. ✅ **高度解耦**：JSON vs 执行逻辑完全分离
2. ✅ **易于扩展**：插件式Executor，零破坏性修改
3. ✅ **LLM友好**：标准JSON格式，易于生成
4. ✅ **面向未来**：为多数据源、复杂策略预留接口
5. ✅ **可调试**：完整的日志和中间结果

**MVP实现优先级**：
- Phase 1: 技术指标 + 用户事件
- Phase 2: 横向对比 + 更多指标
- Phase 3: LLM集成 + 自动数据源

---

**文档版本**: 1.0  
**最后更新**: 2026-02-01  
**作者**: Shawn & Claude
