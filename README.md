# 📈 Stock Selection System

A股选股系统：盘前候选票、AI深度分析、自动化管道

## 🎯 功能

- **盘前选股**: 基于技术指标自动生成候选观察名单
- **AI深度分析**: 情绪分、买卖点智能分析
- **候选票追踪**: 三仓管理（观察/确认/进攻）+ 状态流转
- **Web看板**: 可视化候选票历史和统计数据
- **自动化管道**: 交易日自动执行盘前/盘后流程

## 📁 项目结构

```
stock-selection-system/
├── scripts/
│   ├── stock_pipeline.sh           # 统一管道入口
│   ├── generate_preopen_watchlist.py  # 盘前选股
│   ├── generate_daily_report.py    # 盘后复盘
│   ├── watchlist_tracker.py        # 候选票追踪CLI
│   ├── watchlist_dashboard.py      # Web看板(Flask:5000)
│   ├── 右侧短线复利选股Agent.py     # 选股Agent
│   └── ...
├── daily_stock_analysis/           # AI分析服务(FastAPI:8000)
├── data/                           # SQLite数据库
├── reports/                        # 生成的报告
└── logs/                           # 运行日志
```

## 🚀 快速开始

### 安装依赖

```bash
pip install -r requirements.txt
```

### 启动服务

```bash
# 启动Web看板
./scripts/stock_pipeline.sh dashboard

# 启动AI分析API
./scripts/stock_pipeline.sh api

# 启动所有服务
./scripts/stock_pipeline.sh services
```

### 运行管道

```bash
# 盘前流程（生成候选票+入库+邮件）
./scripts/stock_pipeline.sh preopen

# 盘后流程（复盘报告+Git push+邮件）
./scripts/stock_pipeline.sh daily

# 全流程（仅交易日）
./scripts/stock_pipeline.sh all
```

## 📊 数据库

### watchlist_tracker.db

候选票追踪数据库，包含：
- `watchlist_records`: 候选票记录（三仓：观察/确认/进攻）
- `process_metrics`: 处理指标

### stock_analysis.db

AI深度分析数据库，包含：
- `analysis_history`: 分析历史（情绪分、买卖点）

## 🔧 配置

### 环境变量

创建 `config/.env`：

```bash
# QQ邮箱配置
QQ_MAIL_USER=your_email@qq.com
QQ_MAIL_AUTH_CODE=your_auth_code
QQ_MAIL_TO=recipient@qq.com

# 飞书Webhook（可选）
FEISHU_WEBHOOK_URL=https://open.feishu.cn/open-apis/bot/v2/hook/xxx
```

### Cron定时任务

```bash
# 盘前选股（06:30）
30 6 * * 1-5 /path/to/stock_pipeline.sh preopen

# 盘后复盘（15:10）
10 15 * * 1-5 /path/to/stock_pipeline.sh daily
```

## 📈 访问

- Web看板: http://localhost:5000
- AI分析API: http://localhost:8000
- API文档: http://localhost:8000/docs

## 📝 License

MIT
