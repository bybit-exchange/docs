# Telegram Bybit 下单 Bot 设计文档

**日期：** 2026-07-21
**状态：** 已批准

---

## 概述

一个个人使用的 Telegram Bot，通过 Bybit 官方 Python SDK（pybit v5）对单一 Bybit 账户执行现货和合约交易，支持市价单和限价单，以及账户查询功能。

---

## 架构

### 文件结构

```
telegram-bot/
├── bot.py              # 入口，注册所有指令处理器，启动 polling
├── bybit_client.py     # 封装 Bybit SDK，提供下单/查询方法
├── storage.py          # 读写 config.json，管理 API key 存储
├── config.json         # 运行时生成，存储加密后的 API key/secret（gitignore）
├── requirements.txt    # 依赖声明
├── .gitignore          # 忽略 config.json
└── bot.log             # 运行时生成，操作日志
```

### 数据流

```
用户发 Telegram 指令
  → bot.py 解析指令并校验用户 ID
    → storage.py 读取并解密 API key
      → bybit_client.py 调用 Bybit SDK
        → 返回结果格式化后回复用户
```

### 依赖库

| 库 | 版本 | 用途 |
|----|------|------|
| `python-telegram-bot` | 21.* | Telegram Bot 框架，同步轮询模式 |
| `pybit` | 5.* | Bybit 官方 Python SDK |
| `cryptography` | latest | Fernet 对称加密存储 API key |

---

## 模块设计

### `storage.py`

负责 API key 的加密存储与读取。

- 加密密钥派生自机器唯一标识（`uuid.getnode()`），无需用户管理额外密钥文件
- API key 和 secret 使用 Fernet 对称加密后写入 `config.json`
- 提供 `save_keys(api_key, api_secret)`、`load_keys()` 两个方法

`config.json` 结构：
```json
{
  "api_key": "<Fernet 加密密文>",
  "api_secret": "<Fernet 加密密文>"
}
```

### `bybit_client.py`

封装 pybit v5 SDK，对上层提供业务方法。

- 初始化时接收 api_key 和 api_secret，创建单一 pybit HTTP 客户端，通过 `category` 参数区分现货（`spot`）和合约（`linear`）
- 所有方法返回统一格式结果，调用方无需感知 SDK 细节
- 提供以下方法：
  - `get_balance()` — 查询现货 + 合约账户余额
  - `get_positions()` — 查询合约持仓
  - `get_open_orders()` — 查询挂单列表
  - `place_spot_order(side, symbol, qty, price=None)` — 现货下单
  - `place_linear_order(side, symbol, qty, price=None)` — 合约下单
  - `close_position(symbol)` — 市价平仓

### `bot.py`

入口文件，注册指令处理器并启动 polling。

- 从环境变量读取 `TELEGRAM_BOT_TOKEN` 和 `TELEGRAM_USER_ID`
- 所有指令处理器前置校验用户 ID，非授权用户不响应
- 统一异常捕获，所有错误回复中文提示

---

## 指令列表

### API Key 管理

| 指令 | 说明 |
|------|------|
| `/setkey <api_key> <api_secret>` | 录入并加密保存 API key，保存后立即删除含明文的消息 |
| `/checkkey` | 调用余额接口验证 key 是否有效 |

### 查询

| 指令 | 说明 |
|------|------|
| `/balance` | 查询现货 + 合约账户余额 |
| `/positions` | 查询当前合约持仓 |
| `/orders` | 查询当前挂单列表（同时显示现货和合约挂单） |

### 下单

| 指令 | 说明 |
|------|------|
| `/buy <symbol> <qty> [price]` | 现货买入；有 price 则限价单，无则市价单 |
| `/sell <symbol> <qty> [price]` | 现货卖出 |
| `/long <symbol> <qty> [price]` | 合约做多开仓 |
| `/short <symbol> <qty> [price]` | 合约做空开仓 |
| `/closepos <symbol>` | 市价平仓指定合约 |

**使用示例：**
```
/buy BTCUSDT 0.001          # 市价买 0.001 BTC（现货）
/buy BTCUSDT 0.001 95000    # 95000 限价买（现货）
/long BTCUSDT 0.01 95000    # 合约做多，限价
/closepos BTCUSDT           # 平仓 BTC 合约
```

---

## 安全设计

- `/setkey` 指令发送后，bot 立即调用 Telegram `delete_message` 删除含明文 key 的消息
- `config.json` 写入 `.gitignore`，防止误提交敏感信息
- Bot 仅响应 `TELEGRAM_USER_ID` 指定的单一用户，所有其他用户的消息静默忽略
- Telegram Bot Token 通过环境变量传入，不硬编码

---

## 错误处理

| 场景 | Bot 回复 |
|------|----------|
| 未设置 API key | `❌ 请先用 /setkey 设置 API key` |
| API key 无效/权限不足 | `❌ API 认证失败，请检查 key 是否正确` |
| 参数格式错误 | `❌ 参数错误，用法：/buy <symbol> <qty> [price]` |
| 下单失败（余额不足等） | `❌ 下单失败：<Bybit 返回的错误信息>` |
| 网络超时 | `❌ 请求超时，请稍后重试` |

所有操作记录到 `bot.log`，包含时间戳、指令、执行结果，错误记录完整异常堆栈。

---

## 启动配置

**环境要求：** Python 3.10+

**requirements.txt：**
```
python-telegram-bot==21.*
pybit==5.*
cryptography
```

**首次启动：**
```bash
pip install -r requirements.txt

export TELEGRAM_BOT_TOKEN="your_bot_token"
export TELEGRAM_USER_ID="your_telegram_user_id"

python bot.py
```

**首次使用：**
```
/setkey your_bybit_api_key your_bybit_api_secret
/checkkey
```
