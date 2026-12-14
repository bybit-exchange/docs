# Telegram Bybit Bot Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个个人 Telegram Bot，通过 pybit v5 SDK 对 Bybit 账户执行现货和合约交易及查询。

**Architecture:** 三模块结构：`storage.py` 负责 API key 加密存储，`bybit_client.py` 封装 pybit v5 SDK 业务方法，`bot.py` 注册指令处理器并启动轮询。指令流：bot.py → storage.py → bybit_client.py → 格式化回复。

**Tech Stack:** Python 3.10+, python-telegram-bot 21.x, pybit 5.x, cryptography (Fernet)

---

## File Map

| 文件 | 操作 | 职责 |
|------|------|------|
| `requirements.txt` | 创建 | 依赖声明 |
| `.gitignore` | 创建 | 排除 config.json 和 bot.log |
| `storage.py` | 创建 | API key 加密存储与读取 |
| `bybit_client.py` | 创建 | pybit v5 SDK 封装，提供业务方法 |
| `bot.py` | 创建 | 指令注册、用户鉴权、启动入口 |
| `tests/test_storage.py` | 创建 | storage 模块单元测试 |
| `tests/test_bybit_client.py` | 创建 | bybit_client 模块单元测试（mock SDK） |

---

## Task 1: 项目初始化

**Files:**
- Create: `requirements.txt`
- Create: `.gitignore`
- Create: `tests/__init__.py`

- [ ] **Step 1: 创建 requirements.txt**

```
python-telegram-bot==21.*
pybit==5.*
cryptography
pytest
pytest-mock
```

- [ ] **Step 2: 创建 .gitignore**

```
config.json
bot.log
__pycache__/
*.pyc
.env
```

- [ ] **Step 3: 创建 tests 目录**

```bash
mkdir tests && touch tests/__init__.py
```

- [ ] **Step 4: 安装依赖**

```bash
pip install -r requirements.txt
```

Expected: 所有包安装成功，无报错。

- [ ] **Step 5: Commit**

```bash
git init
git add requirements.txt .gitignore tests/__init__.py
git commit -m "chore: init project structure"
```

---

## Task 2: storage.py — API Key 加密存储

**Files:**
- Create: `storage.py`
- Create: `tests/test_storage.py`

- [ ] **Step 1: 写失败测试**

新建 `tests/test_storage.py`：

```python
import os
import json
import pytest
from unittest.mock import patch


def test_save_and_load_keys(tmp_path):
    config_path = tmp_path / "config.json"
    with patch("storage.CONFIG_PATH", str(config_path)):
        import storage
        storage.save_keys("test_api_key", "test_api_secret")
        api_key, api_secret = storage.load_keys()
    assert api_key == "test_api_key"
    assert api_secret == "test_api_secret"


def test_config_is_encrypted(tmp_path):
    config_path = tmp_path / "config.json"
    with patch("storage.CONFIG_PATH", str(config_path)):
        import storage
        storage.save_keys("my_key", "my_secret")
        raw = json.loads(config_path.read_text())
    # 存储的内容不能是明文
    assert raw["api_key"] != "my_key"
    assert raw["api_secret"] != "my_secret"


def test_load_keys_returns_none_when_no_config(tmp_path):
    config_path = tmp_path / "config.json"
    with patch("storage.CONFIG_PATH", str(config_path)):
        import storage
        result = storage.load_keys()
    assert result is None
```

- [ ] **Step 2: 运行测试确认失败**

```bash
pytest tests/test_storage.py -v
```

Expected: FAIL — `ModuleNotFoundError: No module named 'storage'`

- [ ] **Step 3: 实现 storage.py**

新建 `storage.py`：

```python
import json
import uuid
import base64
from pathlib import Path
from cryptography.fernet import Fernet

CONFIG_PATH = "config.json"


def _get_fernet() -> Fernet:
    # 用机器 MAC 地址派生固定密钥
    node = uuid.getnode()
    raw = node.to_bytes(6, "big") * 4  # 24 bytes, pad to 32
    key = base64.urlsafe_b64encode(raw[:32])
    return Fernet(key)


def save_keys(api_key: str, api_secret: str) -> None:
    f = _get_fernet()
    data = {
        "api_key": f.encrypt(api_key.encode()).decode(),
        "api_secret": f.encrypt(api_secret.encode()).decode(),
    }
    Path(CONFIG_PATH).write_text(json.dumps(data))


def load_keys() -> tuple[str, str] | None:
    path = Path(CONFIG_PATH)
    if not path.exists():
        return None
    f = _get_fernet()
    data = json.loads(path.read_text())
    api_key = f.decrypt(data["api_key"].encode()).decode()
    api_secret = f.decrypt(data["api_secret"].encode()).decode()
    return api_key, api_secret
```

- [ ] **Step 4: 运行测试确认通过**

```bash
pytest tests/test_storage.py -v
```

Expected: 3 passed

- [ ] **Step 5: Commit**

```bash
git add storage.py tests/test_storage.py
git commit -m "feat: add encrypted API key storage"
```

---

## Task 3: bybit_client.py — SDK 封装

**Files:**
- Create: `bybit_client.py`
- Create: `tests/test_bybit_client.py`

- [ ] **Step 1: 写失败测试**

新建 `tests/test_bybit_client.py`：

```python
import pytest
from unittest.mock import MagicMock, patch


@pytest.fixture
def mock_http():
    with patch("bybit_client.HTTP") as mock:
        instance = MagicMock()
        mock.return_value = instance
        yield instance


def test_get_balance_returns_spot_and_linear(mock_http):
    mock_http.get_wallet_balance.side_effect = [
        {"result": {"list": [{"totalEquity": "1000.5"}]}},
        {"result": {"list": [{"totalEquity": "500.0"}]}},
    ]
    from bybit_client import BybitClient
    client = BybitClient("key", "secret")
    result = client.get_balance()
    assert "现货" in result
    assert "合约" in result
    assert "1000.5" in result
    assert "500.0" in result


def test_place_spot_order_market(mock_http):
    mock_http.place_order.return_value = {
        "result": {"orderId": "abc123", "orderStatus": "Filled"}
    }
    from bybit_client import BybitClient
    client = BybitClient("key", "secret")
    result = client.place_spot_order("Buy", "BTCUSDT", "0.001")
    mock_http.place_order.assert_called_once_with(
        category="spot", symbol="BTCUSDT", side="Buy",
        orderType="Market", qty="0.001"
    )
    assert "abc123" in result


def test_place_spot_order_limit(mock_http):
    mock_http.place_order.return_value = {
        "result": {"orderId": "def456", "orderStatus": "New"}
    }
    from bybit_client import BybitClient
    client = BybitClient("key", "secret")
    result = client.place_spot_order("Buy", "BTCUSDT", "0.001", price="95000")
    mock_http.place_order.assert_called_once_with(
        category="spot", symbol="BTCUSDT", side="Buy",
        orderType="Limit", qty="0.001", price="95000", timeInForce="GTC"
    )
    assert "def456" in result


def test_place_linear_order_market(mock_http):
    mock_http.place_order.return_value = {
        "result": {"orderId": "ghi789", "orderStatus": "Filled"}
    }
    from bybit_client import BybitClient
    client = BybitClient("key", "secret")
    result = client.place_linear_order("Buy", "BTCUSDT", "0.01")
    mock_http.place_order.assert_called_once_with(
        category="linear", symbol="BTCUSDT", side="Buy",
        orderType="Market", qty="0.01", reduceOnly=False
    )
    assert "ghi789" in result


def test_close_position(mock_http):
    mock_http.get_positions.return_value = {
        "result": {"list": [{"side": "Buy", "size": "0.01"}]}
    }
    mock_http.place_order.return_value = {
        "result": {"orderId": "close001", "orderStatus": "Filled"}
    }
    from bybit_client import BybitClient
    client = BybitClient("key", "secret")
    result = client.close_position("BTCUSDT")
    assert "close001" in result


def test_get_positions(mock_http):
    mock_http.get_positions.return_value = {
        "result": {"list": [
            {"symbol": "BTCUSDT", "side": "Buy", "size": "0.01",
             "unrealisedPnl": "12.5", "leverage": "10"}
        ]}
    }
    from bybit_client import BybitClient
    client = BybitClient("key", "secret")
    result = client.get_positions()
    assert "BTCUSDT" in result
    assert "Buy" in result


def test_get_open_orders(mock_http):
    mock_http.get_open_orders.side_effect = [
        {"result": {"list": [{"symbol": "BTCUSDT", "side": "Buy",
                               "orderType": "Limit", "price": "90000", "qty": "0.001"}]}},
        {"result": {"list": []}},
    ]
    from bybit_client import BybitClient
    client = BybitClient("key", "secret")
    result = client.get_open_orders()
    assert "BTCUSDT" in result
```

- [ ] **Step 2: 运行测试确认失败**

```bash
pytest tests/test_bybit_client.py -v
```

Expected: FAIL — `ModuleNotFoundError: No module named 'bybit_client'`

- [ ] **Step 3: 实现 bybit_client.py**

新建 `bybit_client.py`：

```python
import logging
from pybit.unified_trading import HTTP

logger = logging.getLogger(__name__)


class BybitClient:
    def __init__(self, api_key: str, api_secret: str):
        self._client = HTTP(api_key=api_key, api_secret=api_secret)

    def get_balance(self) -> str:
        spot = self._client.get_wallet_balance(accountType="SPOT")
        linear = self._client.get_wallet_balance(accountType="UNIFIED")
        spot_equity = spot["result"]["list"][0].get("totalEquity", "0")
        linear_equity = linear["result"]["list"][0].get("totalEquity", "0")
        return f"现货余额: {spot_equity} USDT\n合约余额: {linear_equity} USDT"

    def get_positions(self) -> str:
        resp = self._client.get_positions(category="linear", settleCoin="USDT")
        positions = resp["result"]["list"]
        if not positions:
            return "当前无持仓"
        lines = []
        for p in positions:
            if float(p.get("size", 0)) == 0:
                continue
            lines.append(
                f"{p['symbol']} {p['side']} 数量:{p['size']} "
                f"未实现盈亏:{p['unrealisedPnl']} 杠杆:{p['leverage']}x"
            )
        return "\n".join(lines) if lines else "当前无持仓"

    def get_open_orders(self) -> str:
        spot_resp = self._client.get_open_orders(category="spot")
        linear_resp = self._client.get_open_orders(category="linear")
        orders = spot_resp["result"]["list"] + linear_resp["result"]["list"]
        if not orders:
            return "当前无挂单"
        lines = []
        for o in orders:
            lines.append(
                f"{o['symbol']} {o['side']} {o['orderType']} "
                f"价格:{o.get('price','市价')} 数量:{o['qty']}"
            )
        return "\n".join(lines)

    def place_spot_order(self, side: str, symbol: str, qty: str, price: str = None) -> str:
        if price:
            resp = self._client.place_order(
                category="spot", symbol=symbol, side=side,
                orderType="Limit", qty=qty, price=price, timeInForce="GTC"
            )
        else:
            resp = self._client.place_order(
                category="spot", symbol=symbol, side=side,
                orderType="Market", qty=qty
            )
        order_id = resp["result"]["orderId"]
        status = resp["result"]["orderStatus"]
        return f"订单已提交 ID:{order_id} 状态:{status}"

    def place_linear_order(self, side: str, symbol: str, qty: str, price: str = None) -> str:
        if price:
            resp = self._client.place_order(
                category="linear", symbol=symbol, side=side,
                orderType="Limit", qty=qty, price=price,
                timeInForce="GTC", reduceOnly=False
            )
        else:
            resp = self._client.place_order(
                category="linear", symbol=symbol, side=side,
                orderType="Market", qty=qty, reduceOnly=False
            )
        order_id = resp["result"]["orderId"]
        status = resp["result"]["orderStatus"]
        return f"订单已提交 ID:{order_id} 状态:{status}"

    def close_position(self, symbol: str) -> str:
        pos_resp = self._client.get_positions(category="linear", symbol=symbol)
        positions = pos_resp["result"]["list"]
        if not positions or float(positions[0].get("size", 0)) == 0:
            return f"{symbol} 当前无持仓"
        pos = positions[0]
        close_side = "Sell" if pos["side"] == "Buy" else "Buy"
        resp = self._client.place_order(
            category="linear", symbol=symbol, side=close_side,
            orderType="Market", qty=pos["size"], reduceOnly=True
        )
        order_id = resp["result"]["orderId"]
        status = resp["result"]["orderStatus"]
        return f"平仓订单已提交 ID:{order_id} 状态:{status}"
```

- [ ] **Step 4: 运行测试确认通过**

```bash
pytest tests/test_bybit_client.py -v
```

Expected: 7 passed

- [ ] **Step 5: Commit**

```bash
git add bybit_client.py tests/test_bybit_client.py
git commit -m "feat: add Bybit SDK client wrapper"
```

---

## Task 4: bot.py — 指令处理器

**Files:**
- Create: `bot.py`

- [ ] **Step 1: 实现 bot.py**

新建 `bot.py`：

```python
import os
import logging
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

import storage
from bybit_client import BybitClient

logging.basicConfig(
    format="%(asctime)s %(levelname)s %(message)s",
    level=logging.INFO,
    handlers=[
        logging.FileHandler("bot.log"),
        logging.StreamHandler(),
    ],
)
logger = logging.getLogger(__name__)

TELEGRAM_USER_ID = int(os.environ["TELEGRAM_USER_ID"])


def auth(func):
    """只允许授权用户执行指令"""
    async def wrapper(update: Update, context: ContextTypes.DEFAULT_TYPE):
        if update.effective_user.id != TELEGRAM_USER_ID:
            return
        return await func(update, context)
    return wrapper


def get_client() -> BybitClient | None:
    keys = storage.load_keys()
    if keys is None:
        return None
    return BybitClient(*keys)


@auth
async def cmd_setkey(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) != 2:
        await update.message.reply_text("❌ 用法：/setkey <api_key> <api_secret>")
        return
    api_key, api_secret = context.args
    storage.save_keys(api_key, api_secret)
    try:
        await update.message.delete()
    except Exception:
        pass
    await update.message.reply_text("✅ API key 已保存，请用 /checkkey 验证")
    logger.info("API key updated")


@auth
async def cmd_checkkey(update: Update, context: ContextTypes.DEFAULT_TYPE):
    client = get_client()
    if client is None:
        await update.message.reply_text("❌ 请先用 /setkey 设置 API key")
        return
    try:
        result = client.get_balance()
        await update.message.reply_text(f"✅ API key 有效\n{result}")
    except Exception as e:
        logger.error("checkkey failed", exc_info=True)
        await update.message.reply_text(f"❌ API 认证失败：{e}")


@auth
async def cmd_balance(update: Update, context: ContextTypes.DEFAULT_TYPE):
    client = get_client()
    if client is None:
        await update.message.reply_text("❌ 请先用 /setkey 设置 API key")
        return
    try:
        result = client.get_balance()
        await update.message.reply_text(result)
    except Exception as e:
        logger.error("balance failed", exc_info=True)
        await update.message.reply_text(f"❌ 查询失败：{e}")


@auth
async def cmd_positions(update: Update, context: ContextTypes.DEFAULT_TYPE):
    client = get_client()
    if client is None:
        await update.message.reply_text("❌ 请先用 /setkey 设置 API key")
        return
    try:
        result = client.get_positions()
        await update.message.reply_text(result)
    except Exception as e:
        logger.error("positions failed", exc_info=True)
        await update.message.reply_text(f"❌ 查询失败：{e}")


@auth
async def cmd_orders(update: Update, context: ContextTypes.DEFAULT_TYPE):
    client = get_client()
    if client is None:
        await update.message.reply_text("❌ 请先用 /setkey 设置 API key")
        return
    try:
        result = client.get_open_orders()
        await update.message.reply_text(result)
    except Exception as e:
        logger.error("orders failed", exc_info=True)
        await update.message.reply_text(f"❌ 查询失败：{e}")


@auth
async def cmd_buy(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) < 2:
        await update.message.reply_text("❌ 用法：/buy <symbol> <qty> [price]")
        return
    client = get_client()
    if client is None:
        await update.message.reply_text("❌ 请先用 /setkey 设置 API key")
        return
    symbol, qty = context.args[0], context.args[1]
    price = context.args[2] if len(context.args) >= 3 else None
    try:
        result = client.place_spot_order("Buy", symbol, qty, price)
        await update.message.reply_text(f"✅ {result}")
        logger.info(f"buy {symbol} {qty} {price}")
    except Exception as e:
        logger.error("buy failed", exc_info=True)
        await update.message.reply_text(f"❌ 下单失败：{e}")


@auth
async def cmd_sell(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) < 2:
        await update.message.reply_text("❌ 用法：/sell <symbol> <qty> [price]")
        return
    client = get_client()
    if client is None:
        await update.message.reply_text("❌ 请先用 /setkey 设置 API key")
        return
    symbol, qty = context.args[0], context.args[1]
    price = context.args[2] if len(context.args) >= 3 else None
    try:
        result = client.place_spot_order("Sell", symbol, qty, price)
        await update.message.reply_text(f"✅ {result}")
        logger.info(f"sell {symbol} {qty} {price}")
    except Exception as e:
        logger.error("sell failed", exc_info=True)
        await update.message.reply_text(f"❌ 下单失败：{e}")


@auth
async def cmd_long(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) < 2:
        await update.message.reply_text("❌ 用法：/long <symbol> <qty> [price]")
        return
    client = get_client()
    if client is None:
        await update.message.reply_text("❌ 请先用 /setkey 设置 API key")
        return
    symbol, qty = context.args[0], context.args[1]
    price = context.args[2] if len(context.args) >= 3 else None
    try:
        result = client.place_linear_order("Buy", symbol, qty, price)
        await update.message.reply_text(f"✅ {result}")
        logger.info(f"long {symbol} {qty} {price}")
    except Exception as e:
        logger.error("long failed", exc_info=True)
        await update.message.reply_text(f"❌ 下单失败：{e}")


@auth
async def cmd_short(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) < 2:
        await update.message.reply_text("❌ 用法：/short <symbol> <qty> [price]")
        return
    client = get_client()
    if client is None:
        await update.message.reply_text("❌ 请先用 /setkey 设置 API key")
        return
    symbol, qty = context.args[0], context.args[1]
    price = context.args[2] if len(context.args) >= 3 else None
    try:
        result = client.place_linear_order("Sell", symbol, qty, price)
        await update.message.reply_text(f"✅ {result}")
        logger.info(f"short {symbol} {qty} {price}")
    except Exception as e:
        logger.error("short failed", exc_info=True)
        await update.message.reply_text(f"❌ 下单失败：{e}")


@auth
async def cmd_closepos(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) < 1:
        await update.message.reply_text("❌ 用法：/closepos <symbol>")
        return
    client = get_client()
    if client is None:
        await update.message.reply_text("❌ 请先用 /setkey 设置 API key")
        return
    symbol = context.args[0]
    try:
        result = client.close_position(symbol)
        await update.message.reply_text(f"✅ {result}")
        logger.info(f"closepos {symbol}")
    except Exception as e:
        logger.error("closepos failed", exc_info=True)
        await update.message.reply_text(f"❌ 平仓失败：{e}")


def main():
    token = os.environ["TELEGRAM_BOT_TOKEN"]
    app = ApplicationBuilder().token(token).build()
    app.add_handler(CommandHandler("setkey", cmd_setkey))
    app.add_handler(CommandHandler("checkkey", cmd_checkkey))
    app.add_handler(CommandHandler("balance", cmd_balance))
    app.add_handler(CommandHandler("positions", cmd_positions))
    app.add_handler(CommandHandler("orders", cmd_orders))
    app.add_handler(CommandHandler("buy", cmd_buy))
    app.add_handler(CommandHandler("sell", cmd_sell))
    app.add_handler(CommandHandler("long", cmd_long))
    app.add_handler(CommandHandler("short", cmd_short))
    app.add_handler(CommandHandler("closepos", cmd_closepos))
    logger.info("Bot started")
    app.run_polling()


if __name__ == "__main__":
    main()
```

- [ ] **Step 2: 运行全部测试确认通过**

```bash
pytest tests/ -v
```

Expected: 所有测试通过（storage + bybit_client）

- [ ] **Step 3: Commit**

```bash
git add bot.py
git commit -m "feat: add bot command handlers and entry point"
```

---

## Task 5: 验证启动

**Files:** 无新文件

- [ ] **Step 1: 设置环境变量并启动**

```bash
export TELEGRAM_BOT_TOKEN="your_bot_token"
export TELEGRAM_USER_ID="your_telegram_user_id"
python bot.py
```

Expected: 日志输出 `Bot started`，无报错。

- [ ] **Step 2: 在 Telegram 中测试 /setkey**

发送：`/setkey YOUR_API_KEY YOUR_API_SECRET`

Expected: Bot 删除该消息，并回复 `✅ API key 已保存，请用 /checkkey 验证`

- [ ] **Step 3: 验证 /checkkey**

发送：`/checkkey`

Expected: Bot 回复 `✅ API key 有效` 并显示余额

- [ ] **Step 4: 最终 commit**

```bash
git add .
git commit -m "chore: complete telegram bybit bot implementation"
```
