+++
date = '2026-12-21T13:45:00+08:00'
draft = false
title = 'QuantTradingCookbook 4 - Market Data Service'
tags = ['QuantTradingCookbook']
+++
# 目标
1. 查询最新市场数据，支持按级别批量查询
2. 查询某标的当天历史市场数据，支持采样
3. 查询某标的静态信息，包括交易时间、交易所等
4. 实时接收市场数据
5. 故障时可以迅速恢复
# 设计
![设计](market-data.png)
Kafka 中的实时数据很难进行时间序列查询，因此需要一个时间序列数据库，这里选用了 QuestDB

还需要将 message 重新用 websocket 发送出去：
1. kafka api 对用户（主要是前端）不够方便
2. 数据格式能够与入库格式保持一致（即历史数据格式和实时数据格式一致）
3. kafka 的宿主机可能有流量限制

因此选择用 telegraf 进行数据转发。然而 telegraf 本身不能作为 websocket server，只能发送 websocket，因此还需要一个简单的 websocket 转发服务（websocket-bridge）
# 实现
1. 启动时从 clickhouse + secmaster + questdb 拉取最新数据至内存，重启时可以迅速恢复
2. 实时接收 websocket 数据，更新内存
3. 历史数据直接从 questdb 中获取，采样也由 questdb 完成（SAMPLE BY），服务只负责根据参数拼接 SQL 语句
4. 由于 telegraf 本身会做 buffer 和 batch，每次发送的数据形如：
```json
{
    "metrics": [
        {
            "name":...,
            "timestamp":...,
            ...
        },
        ...
    ]
}
```
因此在 websocket-bridge 中将每个 metric entry 拆开单独发送
# 坑
1. 由于数据量太大，questdb 写入压力大，disk io 会飙到 800 MB/s 以上，如果硬盘带宽不够或者 CPU 核数不够会带来延迟，telegraf 会报 warning：["outputs.influxdb_v2"] did not complete within its flush interval
2. Telegraf 配置中的 flush_interval 和 metric_batch_size 控制输出速度，先满足的先触发，一般 metric_batch_size 设在 500 以下，否则赶不上实时的进度；flush_interval 可以设大一点，例如 2000ms，否则也会触发上述的 warning（显而易见，在这种设置下，一定是 metric_batch_size 先触发输出）
3. 根据官方文档，可以考虑去除 questdb 表中的 index，大大增加写入速度
4. Websocket-bridge 用 Go 实现会比 Python 占用资源少得多