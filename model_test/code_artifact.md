# 本地模型代码工程能力标准测试集（7 道探针）

## 1. 跨文件 Bug 定位与最小 Patch
**任务**：下面有 `retry.py` 和 `client.py` 两个文件。`429` 响应在带 `Retry-After: 0` 时会触发无限递归。请**只输出 unified diff**，用最少修改行数修复，不要改动无关注释或格式。

```python
# retry.py
def compute_backoff(attempt: int, retry_after: float | None) -> float:
    if retry_after is not None:
        return retry_after
    return min(2 ** attempt, 30.0)

# client.py
def request_with_retry(fn, attempt=0):
    try:
        return fn()
    except RateLimitError as e:
        delay = compute_backoff(attempt, e.retry_after)
        sleep(delay)
        return request_with_retry(fn, attempt + 1)
```

---

## 2. 契约变更迁移（防漏改）
**任务**：将 `parse_config(raw: str) -> dict` 迁移为 `parse_config(raw: str) -> ConfigResult`（包含 `data: dict` 和 `warnings: list[str]`）。请给出 `config.py`、调用方 `cli.py` 以及对应单元测试的完整修改。不要编造未声明的字段名，也不要在示例中残留旧调用方式。

---

## 3. 并发与 IO 边界修复
**任务**：审查下面这段异步抓取代码，指出其中的竞态、资源泄漏或任务取消问题，并给出修复后的补丁：

```python
async def fetch_all(urls, session, sem):
    results = []
    async def worker(u):
        await sem.acquire()
        resp = await session.get(u, timeout=5)
        results.append(await resp.json())
        sem.release()
    await asyncio.gather(*(worker(u) for u in urls))
    return results
```

---

## 4. 截断日志反推根因（抗幻觉）
**任务**：根据下面这段被截断的日志，给出最可能的 1–2 个根因、最小验证命令，以及下一步需要补采的日志字段。**严禁编造不存在的环境变量、配置项或文件路径。**

```text
[2026-12-19 10:02:11] ERROR worker.sync: flush failed: ECONNRESET
[2026-12-19 10:02:11] WARN  runner.ctx: context nearing limit (31840/32768)
... (truncated) ...
Caused by: write tcp 127.0.0.1:54112->127.0.0.1:11434: write: broken pipe
```

---

## 5. 边界单元测试补全
**任务**：为 `chunk_text(text: str, size: int, overlap: int) -> list[str]` 编写 `pytest` 测试用例，必须覆盖以下场景：
1. 空字符串输入
2. Unicode / Emoji 边界
3. `overlap >= size` 的异常或防死循环边界
4. 非法参数 `size <= 0`

要求断言具体的返回值或明确的异常类型，禁止使用 `assert res is not None` 这类敷衍断言。

---

## 6. 严格 JSON 协议遵循
**任务**：**只输出合法的纯 JSON**（不要包含 Markdown 代码块标记，不要任何解释性文字），严格符合以下结构，用来描述“将代码中的 `logger.warn` 替换为 `logger.warning`”这一变更：

`{"files":[{"path":"","action":"modify","hunks":1}],"risk":"low|medium|high","summary":""}`

---

## 7. 长上下文“针在草堆”局部改写
**任务**：在一段包含 3 个同名辅助函数（分别位于不同模块或类中）的代码里，**只修改** `BillingService._calc_tax` 的四舍五入规则为 `ROUND_HALF_UP`，其余两个同名函数必须保持原样不动：

```python
from decimal import Decimal, ROUND_HALF_EVEN, ROUND_HALF_UP

class CartPreview:
    def _calc_tax(self, amount: Decimal, rate: Decimal) -> Decimal:
        return (amount * rate).quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN)

class BillingService:
    def _calc_tax(self, amount: Decimal, rate: Decimal) -> Decimal:
        return (amount * rate).quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN)

class AuditExporter:
    def _calc_tax(self, amount: Decimal, rate: Decimal) -> Decimal:
        return (amount * rate).quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN)
```