# 12306 Train Assistant

<!-- README-I18N:START -->

[中文](./README.md) | **English**

<!-- README-I18N:END -->

A Python CLI and Agent Skill for China Railway 12306 ticket workflows.

It helps you query remaining tickets, inspect train stopovers, plan transfers, manage waitlist orders, submit booking requests, fetch payment parameters, and build a short-ride fallback plan when a full-route ticket is not available.

> [!IMPORTANT]
> This project is for learning and personal automation assistance. Use it responsibly and follow 12306 rules. The tool can interact with login, passenger, order, waitlist, booking, and payment-related endpoints, so review the code before using it with your account.

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [What It Can Do](#what-it-can-do)
- [Short-Ride Fallback Plan](#short-ride-fallback-plan)
- [Common Commands](#common-commands)
- [Global Options](#global-options)
- [Booking Flow](#booking-flow)
- [Security Notes](#security-notes)
- [Credits](#credits)

## Installation

Clone the repository:

```bash
git clone https://github.com/tensor-x/12306-train-assistant.git
cd 12306-train-assistant
```

Install the only runtime dependency:

```bash
pip install requests
```

Requirements:

| Requirement | Version |
|---|---|
| Python | 3.9+ |
| Package | `requests` |

The main script is:

```bash
python3 client.py -h
```

## Quick Start

Query remaining tickets:

```bash
python3 client.py left-ticket --date 2026-03-23 --from 宁波 --to 宜春
```

Query a train's stopovers by train code:

```bash
python3 client.py route --train-code C956 --date 2026-03-23 --from 南部 --to 南充北
```

Build a short-ride fallback plan:

```bash
python3 client.py short-ride-plan \
  --date 2026-03-23 \
  --from 杭州东 \
  --to 湘潭北 \
  --train-code G1371 \
  --seat second_class
```

Check login status:

```bash
python3 client.py status
```

For JSON output, put `--json` before the subcommand:

```bash
python3 client.py --json status
python3 client.py --json left-ticket --date 2026-03-23 --from 宁波 --to 宜春
```

## What It Can Do

| Feature | Command | Login Required |
|---|---|---|
| Password or SMS login | `login` | No |
| QR-code login | `qr-login-create` | No |
| Login status check | `status` | No |
| Remaining ticket query | `left-ticket` | No |
| Short-ride fallback plan | `short-ride-plan` | No |
| Transfer ticket query | `transfer-ticket` | No |
| Stopover route query | `route` | No |
| Passenger query | `passengers` | Yes |
| Order query | `orders` | Yes |
| Unfinished order query | `order-no-complete` | Yes |
| Waitlist queue query | `candidate-queue` | Yes |
| Waitlist order query | `candidate-orders` | Yes |
| Waitlist submit/cancel/pay | `candidate-submit`, `candidate-cancel`, `candidate-pay` | Yes |
| Normal booking submit | `book` | Yes |
| Transfer booking submit | `transfer-book` | Yes |
| Payment parameter lookup | `order-pay` | Yes |

## Short-Ride Fallback Plan

Short-ride fallback planning is useful when the full direct route has no suitable ticket.

The command checks the same train from the departure station to each downstream stop, one by one. It returns the farthest short segment that still has the requested seat type available.

It probes the route in this order:

```text
departure station -> stop 1
departure station -> stop 2
departure station -> stop 3
...
```

Example:

```bash
python3 client.py short-ride-plan \
  --date 2026-03-23 \
  --from 杭州东 \
  --to 湘潭北 \
  --train-code G1371 \
  --seat second_class
```

How it works:

1. Query direct trains for the full route and resolve the internal `train_no`.
2. Query the stopover list for the selected train.
3. Probe `from -> stop 1`, `from -> stop 2`, `from -> stop 3`, and so on.
4. Stop when the requested seat type becomes unavailable.
5. Return the previous stop as the farthest bookable short destination.

Example output shape:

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

Important:

- `short-ride-plan` only queries a fallback option. It does not book anything.
- Over-travel and onboard fare adjustment must follow 12306, station, and train staff rules.
- You should confirm the legal and practical risk before using this plan.

## Common Commands

### Login

Send an SMS code:

```bash
python3 client.py login --username <account> --id-last4 <last-4-id-digits> --send-sms
```

Log in with the SMS code:

```bash
python3 client.py login --username <account> --id-last4 <last-4-id-digits> --sms-code <6-digit-code>
```

Log in with a password:

```bash
python3 client.py login --username <account> --password <password>
```

Create a QR-code login image:

```bash
python3 client.py qr-login-create
```

The script writes a QR image to a temporary file and starts a background checker. Scan it with the 12306 app, then run:

```bash
python3 client.py status
```

### Remaining Tickets

```bash
python3 client.py left-ticket --date 2026-03-23 --from 宁波 --to 宜春
```

Useful options:

| Option | Default | Description |
|---|---|---|
| `--endpoint queryG|queryZ` | `queryG` | 12306 remaining-ticket endpoint |
| `--purpose` | `ADULT` | Passenger purpose code |
| `--limit` | `20` | Max rows shown in text output |

### Transfer Plans

```bash
python3 client.py transfer-ticket --date 2026-03-23 --from 南部 --to 成都东
```

Useful options:

| Option | Default | Description |
|---|---|---|
| `--middle` | empty | Preferred transfer station |
| `--result-index` | `0` | Pagination cursor |
| `--can-query Y|N` | `Y` | Continue querying more plans |
| `--show-wz` | off | Include standing-ticket plans |
| `--limit` | `20` | Max plans shown in text output |

### Stopover Route

```bash
python3 client.py route --train-code C956 --date 2026-03-23 --from 南部 --to 南充北
```

You can pass either:

- `--train-code`, such as `C956` or `G1371`; the script resolves `train_no` automatically.
- `--train-no`, the internal 12306 train number.

### Passengers and Orders

These commands require a valid login cookie:

```bash
python3 client.py passengers
python3 client.py orders --where G
python3 client.py order-no-complete
```

`orders --where G` queries recent or upcoming trips. `orders --where H` queries historical orders.

### Waitlist

```bash
python3 client.py candidate-queue
python3 client.py candidate-orders
python3 client.py candidate-submit --date 2026-03-23 --from 北京南 --to 上海虹桥 --train-code G101 --seat second_class
python3 client.py candidate-cancel --reserve-no <reserve-no>
python3 client.py candidate-pay --reserve-no <reserve-no>
```

### Booking

Run a dry run first:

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

Submit the booking request:

```bash
python3 client.py book \
  --date 2026-03-23 \
  --from 北京南 \
  --to 上海虹桥 \
  --train-code G101 \
  --seat second_class \
  --passengers 张三
```

After a successful booking request, use `order-pay` to fetch payment parameters:

```bash
python3 client.py order-pay --pay-channel alipay
```

For transfer booking:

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

## Global Options

| Option | Default | Description |
|---|---|---|
| `--base-url` | `https://kyfw.12306.cn` | 12306 base URL |
| `--timeout` | `15` | Request timeout in seconds |
| `--cookie-file` | `cache/kyfw_12306_cookies.json` | Cookie persistence file |
| `--no-browser-headers` | off | Disable browser-like headers |
| `--json` | off | Print raw JSON output |

## Booking Flow

The `book` command follows this flow:

1. Query remaining tickets and locate the target train.
2. Submit `submitOrderRequest`.
3. Open `initDc` and parse required token fields.
4. Query passenger profiles and match by name.
5. Run `checkOrderInfo`.
6. Run `getQueueCount`.
7. Submit `confirmSingleForQueue`.
8. Poll `queryOrderWaitTime` until an order ID is returned or the queue fails.
9. Run `resultOrderForDcQueue`.
10. Return the order ID. Payment is handled separately through `order-pay`.

## Security Notes

- Do not paste credentials, cookies, tokens, or ID numbers into public issues or prompts.
- Prefer QR or SMS login when possible.
- Cookies are stored locally under the cache directory and ignored by Git.
- 12306 may return `error.html`, require extra verification, or throttle frequent requests.
- Payment links may not always complete in a browser. The 12306 app's pending-payment page is often the safest follow-up.

## Credits

- Original repository: https://github.com/myxtype/12306-train-assistant
- Thanks to the original author for the core 12306 query, login, waitlist, booking, and payment-parameter implementation.
- This fork adds short-ride fallback planning and documentation for multilingual GitHub README usage.
