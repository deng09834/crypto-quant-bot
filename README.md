# 🚀 Crypto Quant Bot - 加密货币量化交易机器人

## 🎯 项目目标
构建一个稳健、可扩展的加密货币量化交易系统，专注于风险控制与自动化执行。

## 🏗️ 架构设计
```
├── data/           # 数据层
├── strategy/       # 策略层
├── execution/      # 执行层
├── risk/           # 风控层
├── backtest/       # 回测框架
├── monitor/        # 监控系统
└── config/         # 配置文件
```

## 📊 核心功能
- **多交易所支持** (Binance, OKX, Bybit)
- **实时行情订阅** (WebSocket)
- **策略组合管理** (均值回归 + 趋势跟踪)
- **动态风险控制** (最大回撤 ≤5%)
- **自动化交易执行** (异步并发)

## 🚀 快速开始
```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 配置 API 密钥
cp config/config.example.yaml config/config.yaml

# 3. 运行回测
python backtest/main.py

# 4. 启动交易机器人
python main.py
```

## ⚠️ 风险提示
加密货币交易风险极高，请勿投入超过承受能力的资金。
