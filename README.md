> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# QMT Python Bridge

Lets external Python programs fetch market quotes and historical data through the built-in Python of the large QMT client, while keeping pandas, research tools, and storage in the external environment.

The project provides a file bridge for historical data and an in-memory channel for local real-time quotes. The QMT side calls the data interfaces, while external programs handle data processing, validation, and persistence. A unified entry point can also be generated so that historical and real-time services share a single QMT strategy.

**Experimental / Alpha · Read-only data · No trading functionality**

GitHub: [YangSal/qmt-python-bridge](https://github.com/YangSal/qmt-python-bridge)

Distribution package name: `bigqmt-data-bridge` · Python import name: `bigqmt_bridge`

## Key Features

| Feature | Description |
|---|---|
| Historical data reading | Reads daily, 1-minute, 5-minute, and Tick data from the QMT cache and returns pandas DataFrames externally |
| Automatic K-line download | When explicitly enabled, downloads daily, 1-minute, and 5-minute data for stocks, ETFs, and indices on completed trading days, and validates the results by reading them back |
| Batch collection and resumption | Builds a collection plan from specified securities or QMT sector members, runs it in shards, and saves progress, errors, and file summaries |
| Adjustment events | Retrieves event dates and the native seven-field data; K-line archives remain unadjusted by default |
| Real-time quotes | Subscription to specified securities, latest-snapshot polling, unsubscription, and health status queries, transmitted over a local named pipe |
| Disk archiving | External consumers save historical K-lines and received real-time snapshots as gzip JSONL without relying on a database |
| Other read-only interfaces | Provides limited interfaces for contracts, sectors, index weights, and financial data; actual availability depends on the QMT environment and permissions |

The project provides some `xtdata`-style interfaces. It is not a complete replacement for `xtquant`, nor does it pass through arbitrary code or trading instructions.

## How It Works

```text
外部 Python                              大 QMT 内置 Python
数据处理、校验、归档                       受控的数据接口调用
        │                                        │
        ├── 历史：文件请求、持久任务、结果文件 ────┤
        └── 实时：本机命名管道、内存消息 ──────────┘
```

Historical requests and caches can be stored on disk. Bridge communication for real-time quotes uses in-memory channels only; external consumers can archive received data separately as needed.

Automatic download tasks retain a task ID and processing status, and support reconciliation and resumption after an interruption. An external request timeout cannot cancel a native call that has already entered QMT, so you should not delete unconfirmed tasks and blindly resend them.

## Requirements

- Windows and a licensed large QMT client that supports built-in Python strategies.
- External Python 3.10+, with pandas as the main dependency.
- The built-in side targets Python 3.6 compatibility; do not copy external binary modules into QMT or install project dependencies there.
- The external client and QMT run on the same computer; interface and data permissions are managed by the broker client.

## Installation

From the project root, install using external Python:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -m bigqmt_bridge --help
```

You can also use an existing conda or virtual environment; there is no need to create a new one. Do not run installation commands in QMT's built-in Python, and do not add external `site-packages` to the built-in interpreter path.

## Choosing a Usage Mode

| Usage mode | Entry point and configuration | Documentation |
|---|---|---|
| Read a prepared historical cache | `qmt_bridge/strategy.py`, `config.example.json`, defaults to `cache_only` | [Cache reading and configuration](docs/cache-reading.md) |
| Automatic historical K-line download | `qmt_bridge/strategy_auto.py`, `config.auto.example.json`, download explicitly enabled | [Automatic download guide](docs/automatic-download.md) |
| Batch historical collection and adjustment archiving | `python -m bigqmt_bridge.market_collector`, `config.market.example.json` | [Collection plans and resumption](docs/market-collector.md) |
| Real-time quotes, or a unified historical and real-time service | Generate a standalone runtime package and QMT startup script via `bigqmt_bridge.memory_session` | [Deployment and usage](docs/memory-transport.md), [Market data interfaces](docs/market-memory.md) |

On the QMT side, uncheck "Launch local python" in the strategy, and after compiling, choose "Run", not "Backtest". Configure the source directory, bridge runtime directory, and consumer archive directory separately, and do not let multiple strategies occupy the same historical runtime directory at the same time.

For the first deployment of the real-time channel, complete the environment and channel checks described in the corresponding documentation. To upgrade an already-loaded built-in module, switch versions according to the deployment process; editing source files on disk will not automatically update a running QMT strategy.

## Python Usage Example

After preparing the QMT historical cache and configuring `config.local.json`:

```python
from bigqmt_bridge.backend import create_backend
from bigqmt_bridge.config import load_config

client = create_backend(load_config('config.local.json'))
frames = client.get_market_data_ex(
    field_list=['time', 'open', 'high', 'low', 'close', 'volume', 'amount'],
    stock_list=['000001.SZ'],
    period='1d',
    start_time='20260904',  # 替换为需要读取且已准备数据的日期
    end_time='20260904',
    count=-1,
    dividend_type='none',
    subscribe=False,
    fill_data=False,
)
print(frames['000001.SZ'])
```

The return value is `{security code: DataFrame}`, with `time` in UTC milliseconds. Business dates are handled in Beijing time to avoid dependence on the machine's local time zone. Call exceptions are reported through `bigqmt_bridge.QmtDataError`; interface failures should not be interpreted as empty trading days or suspensions.

For more entry points, see [small-batch historical archiving](docs/collector.md) and the [interface source](bigqmt_bridge/backend.py).

## Scope and Limitations

- Automatic download supports only daily, 1-minute, and 5-minute K-lines for completed trading days and is off by default; it does not cover automatic Tick, financial, or index-weight downloads.
- Real-time uses `poll_snapshot` latest-snapshot polling. It does not guarantee capturing every quote update between two polls, and it does not provide a complete tick-by-tick incremental stream.
- Real-time currently allows at most 10 securities per request batch and at most 10 securities cumulatively subscribed. This is an implementation limit of this project, not an official QMT capacity statement; full-market real-time collection is not yet supported.
- Historical and real-time calls in the unified entry point execute serially. A synchronous historical call may delay real-time responses, and no hard real-time latency guarantee is provided.
- Interfaces such as financials and full contract data may be affected by built-in dependencies, field coverage, and account permissions; compatibility must be confirmed separately for each broker environment.
- No order placement, cancellation, account management, or automated production switching is provided. Runtime directories, authentication configuration, and raw market data should stay on the local machine and not be uploaded to public repositories.

## Project Structure

```text
bigqmt_bridge/             外部客户端、采集器、命名管道服务与 CLI
qmt_bridge/               QMT 内置策略、worker、文件与内存协议
config*.example.json      配置样例
skills/                   仓库配套 Skill
experiments/              独立环境检查与验证工具
tests/                    自动化测试
docs/                     使用指南、接口说明、设计与验证记录
LICENSE                   MIT 许可证
```

开发环境安装与测试：

```powershell
python -m pip install -e ".[test]"
python -m pytest tests/ experiments/qualification_v1/test_qualification.py -q
```

## 许可证

项目沿用原作者的 [MIT 许可证](LICENSE)，以源码形式交付。代码许可不涵盖第三方行情和券商软件；项目不附带 QMT、券商程序、账号或真实行情，也不提供权限绕过。

接口背景可参阅迅投官方[内置 Python 文档](https://dict.thinktrader.net/innerApi/start_now.html)。


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
