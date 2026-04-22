# Metric Dictionary Template

## 指标定义
| 指标名 | 含义 | 计算方式 | 备注 |
|---|---|---|---|
| 注册数 | 新增账号数 | count(users) | 按天统计 |
| 下单数 | 成功订单数 | count(orders) | 过滤有效状态 |
| 支付率 | 支付成功占比 | paid / created | 需统一口径 |

## 原则
所有指标要有统一口径和清晰定义。
