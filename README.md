# 12306 Train Assistant

<!-- README-I18N:START -->

**中文** | [English](./README.en.md)

<!-- README-I18N:END -->

一个用于 12306 火车票流程的 Python 命令行工具和 Agent Skill。

它支持余票查询、经停站查询、中转换乘、候补订单、普通下单、支付参数获取，以及当全程直达无合适车票时生成“买短乘长”兜底方案。

> [!IMPORTANT]
> 本项目用于学习和个人自动化辅助。请遵守 12306 规则并谨慎使用。工具会访问登录、乘客、订单、候补、下单、支付参数等相关接口，使用前建议先阅读代码。

## 目录

- [安装](#安装)
- [快速开始](#快速开始)
- [功能列表](#功能列表)
- [买短乘长兜底方案](#买短乘长兜底方案)
- [常用命令](#常用命令)
- [全局参数](#全局参数)
- [下单流程](#下单流程)
- [安全说明](#安全说明)
- [参考和致谢](#参考和致谢)

## 安装

克隆仓库：

```bash
git clone https://github.com/tensor-x/12306-train-assistant.git
cd 12306-train-assistant
```

安装运行依赖：

```bash
pip install requests
```

运行要求：

| 项目 | 版本 |
|---|---|
| Python | 3.9+ |
| 依赖包 | `requests` |

主入口：

```bash
python3 client.py -h
```

## 快速开始

查询余票：

```bash
python3 client.py left-ticket --date 2026-03-23 --from 宁波 --to 宜春
```

按车次查询经停站：

```bash
python3 client.py route --train-code C956 --date 2026-03-23 --from 南部 --to 南充北
```

查询买短乘长兜底方案：

```bash
python3 client.py short-ride-plan \
  --date 2026-03-23 \
  --from 杭州东 \
  --to 湘潭北 \
  --train-code G1371 \
  --seat second_class
```

检查登录状态：

```bash
python3 client.py status
```

如果需要 JSON 输出，把 `--json` 放在子命令之前：

```bash
python3 client.py --json status
python3 client.py --json left-ticket --date 2026-03-23 --from 宁波 --to 宜春
```

## 功能列表

| 功能 | 命令 | 是否需要登录 |
|---|---|---|
| 密码或短信登录 | `login` | 否 |
| 二维码登录 | `qr-login-create` | 否 |
| 登录状态检查 | `status` | 否 |
| 余票查询 | `left-ticket` | 否 |
| 买短乘长兜底方案 | `short-ride-plan` | 否 |
| 中转换乘查询 | `transfer-ticket` | 否 |
| 经停站查询 | `route` | 否 |
| 乘客查询 | `passengers` | 是 |
| 订单查询 | `orders` | 是 |
| 未完成订单查询 | `order-no-complete` | 是 |
| 候补队列查询 | `candidate-queue` | 是 |
| 候补订单查询 | `candidate-orders` | 是 |
| 候补提交、取消、支付 | `candidate-submit`、`candidate-cancel`、`candidate-pay` | 是 |
| 普通车票下单 | `book` | 是 |
| 中转车票下单 | `transfer-book` | 是 |
| 支付参数查询 | `order-pay` | 是 |

## 买短乘长兜底方案

当直达列车全程没有合适车票时，可以尝试查询同一车次较短区间是否还有余票。这个功能只负责查询和给出方案，不会自动下单。

命令会从出发站开始，沿同一车次的运行方向逐站查询：

```text
出发站 -> 第 1 个经停站
出发站 -> 第 2 个经停站
出发站 -> 第 3 个经停站
...
```

当某一站开始无票时，该站的前一站就是当前可购买到的最远终到站。

示例：

```bash
python3 client.py short-ride-plan \
  --date 2026-03-23 \
  --from 杭州东 \
  --to 湘潭北 \
  --train-code G1371 \
  --seat second_class
```

处理逻辑：

1. 查询出发站到目的地站的直达车次，并解析 12306 内部 `train_no`。
2. 查询目标车次完整经停站。
3. 从出发站开始逐站查询同一席别余票。
4. 遇到无票区间后停止查询。
5. 返回最后一个仍有票的短途终到站。

示例输出结构：

```text
查询条件: 2026-03-23 G1371 杭州东 -> 湘潭北 | 席别=二等座(O)
经停站: 杭州东 -> 义乌 -> 金华 -> 衢州 -> 上饶 -> ... -> 湘潭北
逐站余票:
- 杭州东 -> 义乌: 有（可购）
- 杭州东 -> 金华: 有（可购）
- 杭州东 -> 衢州: 有（可购）
- 杭州东 -> 上饶: 无（不可购）
兜底方案:
- 购买 杭州东 -> 衢州 二等座，上车后补票至 湘潭北。
```

注意事项：

- `short-ride-plan` 只查询方案，不会自动买票。
- 越站乘车和上车补票必须遵守 12306、车站和列车工作人员的实际规则。
- 使用该方案前，请自行确认合规性、可执行性和补票风险。

## 常用命令

### 登录

发送短信验证码：

```bash
python3 client.py login --username <account> --id-last4 <last-4-id-digits> --send-sms
```

使用短信验证码登录：

```bash
python3 client.py login --username <account> --id-last4 <last-4-id-digits> --sms-code <6-digit-code>
```

使用密码登录：

```bash
python3 client.py login --username <account> --password <password>
```

创建二维码登录图片：

```bash
python3 client.py qr-login-create
```

脚本会把二维码图片写入临时文件，并启动后台检查流程。使用 12306 App 扫码后，再检查状态：

```bash
python3 client.py status
```

### 余票查询

```bash
python3 client.py left-ticket --date 2026-03-23 --from 宁波 --to 宜春
```

常用参数：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--endpoint queryG|queryZ` | `queryG` | 12306 余票查询接口 |
| `--purpose` | `ADULT` | 乘客类型 |
| `--limit` | `20` | 文本输出最多展示条数 |

### 中转换乘

```bash
python3 client.py transfer-ticket --date 2026-03-23 --from 南部 --to 成都东
```

常用参数：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--middle` | 空 | 指定偏好的中转站 |
| `--result-index` | `0` | 分页游标 |
| `--can-query Y|N` | `Y` | 是否继续查询更多方案 |
| `--show-wz` | 关闭 | 是否展示无座方案 |
| `--limit` | `20` | 文本输出最多展示条数 |

### 经停站

```bash
python3 client.py route --train-code C956 --date 2026-03-23 --from 南部 --to 南充北
```

可以传入两类参数：

- `--train-code`：车次号，例如 `C956` 或 `G1371`，脚本会自动解析内部 `train_no`。
- `--train-no`：12306 内部车次编号。

### 乘客和订单

这些命令需要有效登录 Cookie：

```bash
python3 client.py passengers
python3 client.py orders --where G
python3 client.py order-no-complete
```

`orders --where G` 查询近期或未出行订单，`orders --where H` 查询历史订单。

### 候补

```bash
python3 client.py candidate-queue
python3 client.py candidate-orders
python3 client.py candidate-submit --date 2026-03-23 --from 北京南 --to 上海虹桥 --train-code G101 --seat second_class
python3 client.py candidate-cancel --reserve-no <reserve-no>
python3 client.py candidate-pay --reserve-no <reserve-no>
```

### 下单

先使用试运行检查参数：

```bash
python3 client.py book \
  --date 2026-03-23 \
  --from 北京南 \
  --to 上海虹桥 \
  --train-code G101 \
  --seat second_class \
  --passengers 张三 \
  --dry-run
```

提交普通下单请求：

```bash
python3 client.py book \
  --date 2026-03-23 \
  --from 北京南 \
  --to 上海虹桥 \
  --train-code G101 \
  --seat second_class \
  --passengers 张三
```

下单成功后，可查询支付参数：

```bash
python3 client.py order-pay --pay-channel alipay
```

中转换乘下单：

```bash
python3 client.py transfer-book \
  --date 2026-03-23 \
  --from 南部 \
  --to 广安 \
  --plan-index 1 \
  --seat second_class \
  --passengers 张三 \
  --dry-run
```

## 全局参数

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--base-url` | `https://kyfw.12306.cn` | 12306 基础地址 |
| `--timeout` | `15` | 请求超时时间，单位秒 |
| `--cookie-file` | `cache/kyfw_12306_cookies.json` | Cookie 持久化文件 |
| `--no-browser-headers` | 关闭 | 不发送浏览器风格请求头 |
| `--json` | 关闭 | 输出原始 JSON |

## 下单流程

`book` 命令的大致流程：

1. 查询余票并定位目标车次。
2. 提交 `submitOrderRequest`。
3. 打开 `initDc` 并解析必要 token 字段。
4. 查询乘客信息并按姓名匹配。
5. 执行 `checkOrderInfo`。
6. 执行 `getQueueCount`。
7. 提交 `confirmSingleForQueue`。
8. 轮询 `queryOrderWaitTime`，直到返回订单号或排队失败。
9. 执行 `resultOrderForDcQueue`。
10. 返回订单号。支付环节通过 `order-pay` 单独处理。

## 安全说明

- 不要把账号密码、Cookie、Token、身份证号等敏感信息提交到公开 issue、README 或提示词里。
- 推荐优先使用二维码或短信登录。
- Cookie 会保存在本地 `cache/` 目录，并被 Git 忽略。
- 12306 可能返回 `error.html`、要求额外验证，或对频繁请求限流。
- 支付链接不一定能在浏览器中完整完成，建议以 12306 App 的待支付页面为准。

## 参考和致谢

- 原作者仓库：https://github.com/myxtype/12306-train-assistant
- 感谢原作者实现 12306 查询、登录、候补、下单和支付参数等核心能力。
- 本 fork 增加了买短乘长兜底方案，并补充了适合 GitHub 开源展示的中英文 README。
