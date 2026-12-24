+++
date = '2026-12-22T15:23:00+08:00'
draft = false
title = 'QuantTradingCookbook 7 - 回报管理'
tags = ['QuantTradingCookbook']
+++

实盘交易并没有想象中那么简单，本以为 RealSDK 对接好了行情和柜台的 API ，将回报回传回来就万事大吉了，上线之后就会面临以下几个问题。
1. 如果策略挂了怎么办？
2. 挂了重启之后怎么重建回报？
3. 挂了重启之后回报回传怎么去重？
4. 如果交易员想手动下单怎么办？怎么更新策略的状态？

# 设计

1. 实盘的所有柜台交易/成交回报消息发送均转接 Query Server 进行处理，由其统一进行监听和消息发送。
2. 策略端只监听属于自己的交易/成交回报，用于计算持仓等策略端维护的字段。策略需要自行发送报单和撤单操作的消息。
3. 新增手动补/撤单功能，可以在策略在线时通过 Query Server 进行报单或撤单，且这些行为对应的回报均会被对应的策略监听和处理，保证策略端字段的正确性
4. Logger Consumer 修改部分初始化历史交易/成交回报处理逻辑，消息去重逻辑
![design](order1.png)

# 实现

## Order Manager

Order Manager 是用于维护交易信息的类，内部自动维护 Internal ID 作为实盘期间的用户报单Order唯一标识，通常情况下，策略号 (Strategy ID/pid) 与内部订单号 (Internal ID) 可以唯一标识一笔已经成交/挂单/拒单/报单的订单；而外部订单号 (External ID) 通常由交易所回报而来，只能唯一确定已经申报到交易所的订单，部分拒单/报单的订单无法进行标识。

在引入手动补单功能后，内部订单号 (Internal ID) 将进行负向扩展，即存在负值的 Internal ID 供内部标识，对于任意策略而言，若内部订单号 (Internal ID) 为负，即说明该单是由 Query Server 报单生成的；无论是策略端还是 Query Server，均支持对这种手动报单的 Order 进行撤回/查询。

![ordermanager](order2.JPEG)

1. 初始化时可以手动指定某个方向的第一笔记录 Order 的序号 (id begin/ arti id begin) 和下一次新单的 offset 值 (cur ref 和 arti cur ref)，如上图，这两个数值会将某个方向的所有合法 Order 分为两个部分：
    1. **id_begin 到 cur_ref 部分的报单(阴影部分)**：用于表示历史(程序启动完成之前)的所有订单，这部分订单可以被 get order 查到并进行字段修改，主要用于初始化历史订单填充；用户策略也可以访问其中未结束的 Order(get open order)从而进行自定义处理。通常情况下，每个策略都是从 internal id 为1进行报单的，因此 id begin 即使在柜台推送回报时也应该是从1/-1开始向后进行填充。
    2. **cur_ref 之后的部分**：这部分即为之后调用 new order 接口提供的报单 buffer，用户每次新增报单后都会向外进行扩展，直至达到 max order size
2. **负向报单**：Order Manager 为两个方向提供了相似的初始化/新增报单接口，初始化后的报单获取/Open Order报单获取为统一接口，会同时查找两个方向的报单进行判断. 初始化时设置的 Max Order Size 意义如图，仅代表一个方向的最大报单数。

## 策略端

策略端在引入 Order Manager 后，基本处理逻辑如下：
1. 初始化阶段
    1. **委托回报(历史)**：筛选属于本策略的普通单/手动单(筛选逻辑参照上文报单号转换部分)，存入 (internal_id, order) 的 map 中，对于同一笔交易，仅维护最后的订单状态即可
    2. **成交回报(历史)**：筛选属于本策略的所有成交回报，存入 (internal_id, `vector<trade>`) 的 map 中
    3. **初始化 Order Manager**：在所有历史数据推送完成时，策略程序会根据这些储存的消息进行初始化，通常情况下，应该将储存的最小 internal_id 作为 id_begin，最大 internal_id 作为 cur_ref，另一方向逻辑类似

        部分柜台会推送当前的最大 max ref (类似 cur_ref )，此时应将该值与储存的最大 internal id 进行比较，选择更大的值保证不会出现重复 internal id 等问题

        目前策略端针对另一方向(即负向报单)仅关注最小 internal id 字段用于初始化第一笔交易的序号，将 cur ref 赋值为最大值从而禁止策略端新增反向的 new order 操作，同时也能够保证正常回报阶段可以查找到所有的手动补单；Query Server 端的初始化逻辑类似

    4. **计算持仓**：这些历史交易/成交数据在初始化后会交由 Position Manager 等进行消费，从而保证日内策略再启动后持仓等字段的正确性。
2. 正常运行阶段
    1. **报撤单**：从 Order Manager 中生成，且消息需要发送 Logger Consumer
    2. **委托、成交回报**：筛选属于本策略的普通单/手动单(筛选逻辑参照上文报单号转换部分)，然后正常交由其他功能消费/推送用户即可，不发送 Logger Consumer

非策略方向的交易/回报消息，应记录消息字段的未填充内容，因为这部分订单并不是通过调用自身的 new order 接口产生的，某些字段默认缺失，需要通过回报消息来补充。

通常情况下，自我报单的回报部分仅更新外部编号、订单状态和回报时间等字段即可。

## Query Server

Query Server的手动补单逻辑可以视为一个简单的报单/撤单策略，因而初始化前后逻辑与策略端行为类似，但有如下区别：
1. 需要监听所有策略的回报（监听哪些策略是可配置的），为每一个 pid 分配一个 Order Manager
2. 如上文、上图所示，策略端报单在 Order Manager 中是正向的，Query Server 手动报单是负向的
3. 初始化时（特别是重启时），与策略端初始化 Order Manager 流程一致。另外，也会默认向 Logger Consumer 发送全部 orderback/tradeback 消息，所有的消息去重处理交由 Logger Consumer 进行处理
3. 正常运行时的回报由 Order Manager 处理，并发送 Logger Consumer
5. Query Server 由于不接收行情计算最近的触发时间，因此部分更新时间等字段赋值逻辑与策略端有所不同
6. 如果在某些柜台环境下，允许报单不归属某个策略（一般不建议），则可以为 Query Server 单独维护一个 Order Manager

## Logger Consumer

去重逻辑：
1. **Orderback**：由 internal id, status, filled vol 综合判断。同一 id 的不同 order，status 状态合理转移时应推送，例如从已报 -> 成交，filled vol 增加时也应推送，其余情况不应推送
2. **Tradeback**：由 trade id 和 internal id 唯一确定的 key 进行过滤，发送过的不应再推送

Logger Consumer 提供了 read_from_history 参数（默认 true），开启时，初始化时则会读取当日下已经写入的 log 文件，从中提取出已经发送过的 orderback/tradeback 信息

# 柜台对接
由于引入了负向的内部 id，但考虑到对应的柜台不一定支持这样的数据类型，需要在柜台 Adapter 处进行逻辑转换处理，不同柜台的逻辑转换方式应有所不同，但都需满足区分报单类型的需求。

在撤单时，策略端和 Query Server 都会根据输入的需要撤单的内部 id 进行判断，从而选择正确的通道进行撤单，这部分需要开发者进行维护，而用户不应感知这些行为。
## 易达
### 报单通道
易达柜台提供了 0-255 共 256 个独立的报单通道（GroupID 字段），其中 0 号通道默认不进行报单号的递增性检查，需要用户进行自我维护，而其余通道默认开启递增性检查，非法报单号将被拒单。因此转换逻辑如下：
1. **普通报单**：将 pid 设置为 GroupID，报单号即为内部 internal id，符合递增性
2. **Query Server 手动报单**：GroupID 设置为 0，报单号根据策略号+内部 internal id (因为是负数，取绝对值)进行高低位合成，由内部进行维护和转换

    ```cpp
    inline int combineRef(int group_id, int internal_id) {
        return group_id * 100000 + internal_id;
    }

    inline std::pair<int, int> breakRef(int combine_id) {
        return { combine_id / 100000, combine_id % 100000 };
    }
    ```
### notifyGroupMaxOrderRef
易达 SPI 提供 `notifyGroupMaxOrderRef(const int groupMaxOrderRef[])` 回调，表示每个报单通道当前最大报单号是多少。但实际使用下来并不准确，还是跟查询到的每一条回报的 internal id 取 max 最保险。
### notifyCaughtUp
易达 SDK 登录后的回调顺序为：`notifyOrder/notifyTrade`（历史） -> `notifyCaughtUp` -> `notifyOrder/notifyTrade`（实时），且是单线程的，`notifyCaughtUp` 回调即表示历史的回报已经推送完毕，因此可以在该回调中做上述 Order Manager 的初始化。
## CTP
### CTP 特征
1. CTP 私有流有 4 个回调：
    1. OnRtnOrder
    2. OnErrRtnOrderInsert
    3. OnErrRtnOrderAction
    4. OnRtnTrade
2. CTP 私有流订阅有 3 种模式
    1. THOST_TERT_RESTART:从本交易日开始重传（推荐）
    2. THOST_TERT_RESUME:从上次收到的续传。序号保存在本地流水文件里，若遇到CTP交易系统清流重启，如果此时不删除原流水文件并继续用  RESUME模式接入，则可能收不到私有流回报
    3. THOST_TERT_QUICK:只传送登录后私有流的内容
3. CTP 所有回报是一个线程
4. CTP 要求同一个 Session 的 OrderRef 必须递增，不同 Session 间无限制
### 问题
1. 易达柜台特有的功能为 notifyCaughtUp，在 notifyCaughtUp 之前的委托回报（最终状态）和成交回报为启动之前的历史流水，前后需要分开处理，并且 notifyCaughtUp 保证了历史流水与实时流水的先后关系与线程安全；在 CTP 柜台中需要尝试达到相同的功能
2. 类似易达柜台，CTP API 对所有连接都会推送所有的回报，也需要做到按照 pid 区分不同的回报（易达柜台是通过 groupId 进行简单的分流）
3. 如果同时在易达（或其他）柜台和 CTP 交易，Query Server 无法区分是 CTP 还是其他柜台的报单，只能祈祷 requestid 和 orderref 不会与我们的规则重合
### 方案
1. 采用 Query + QUICK 模式（从登录之后开始收回报）。Query Trade 结束（最后一条 OnRspQueryTrade）时进行 onQueryDone。由于回调只有一个线程，在 query 结束之前，query 回调和私有流回调都需要合并缓存维护，结束之后，正常接收私有流回调即可
2. Pid 分流逻辑：
    1. 对于策略单，OrderRef 直接由 pid 和 internal_id 拼成，例如 1600001，一定是递增的
    2. 对于 Query Server，会收到归属不同 pid 的手动单请求，我们必须既保证 OrderRef 递增，又要保证 CTP 的 Order 中存着 pid 信息。因 此我们只能借用 RequestID 字段，将 pid 信息填入 RequestID 中，OrderRef 填入 internal_id（Query Server 自己的 OrderManager 生   成的 internal_id，一定是递增的，只不过不同的 internal_id 对应了不同 pid 的手动单，例如用户先报 pid=2 的手动单 internal_id=1，  再报 pid=1 的手动单，internal_id=2）
    3. 在收到 order 回报（OnRspQueryOrder，OnRtnOrder 等）时，总是可以明确分流不同 pid：
        1. 通过 OrderRef / 100000 == 0 判断是手动单还是策略单
        2. 如果是策略单，OrderRef / 100000 即为 pid
        3. 如果是手动单，RequestID 即为 pid
    4. 在收到 trade 回报（OnRspQueryTrade，OnRtnTrade 等）时，没有 RequestID 字段：
        1. 通过 OrderRef / 100000 == 0 判断是手动单还是策略单
        2. 如果是策略单，OrderRef / 100000 即为 pid
        3. 如果是手动单，无法知道 pid，只能与 order 回报进行对照。在 caught up 之前，需要缓存所有手动 Trade；在遍历 init orders 时，自然会筛出策略自己的。而在 caught up 之后，只需要检查有没有收到过相应 OrderRef 的 OnRtnOrder 即可（因为假定 OnRtnOrder 一定会在 OnRtnTrade 之前回调）
    5. OrderRef 合成和拆分代码如下：

        ```cpp
        // 任何报单不能超过 100000 个
        const int CTP_STRATEGY_BASE = 100000;

        /**
        * CTP 要求同一个连接的 OrderRef 必须递增
        * 对于策略，OrderRef 直接由 pid 和 internal_id 拼成
        * 对于 Query Server，会收到归属不同 pid 的手动单，因此拼接之后不能保证递增；
        * 只能将 pid 信息填入 RequestID 中，OrderRef 填入 internal_id；
        * 但是需要注意 OnTrade 中没有 RequestID 字段
        */

        inline int combineRef(bool is_strategy, int pid, int internal_id) {
            return (is_strategy ? 1 : 0) * pid * CTP_STRATEGY_BASE + internal_id;
        }

        inline std::tuple<bool, int, int> breakRef(int combine_id) {
            return { (combine_id / CTP_STRATEGY_BASE) != 0, combine_id / CTP_STRATEGY_BASE, combine_id % CTP_STRATEGY_BASE };
        }
        ```
3. 由于 Query Server 不同 pid 的 OrderRef 只能同一编号递增，因此某一 pid 的 arti order internal id 会不连续（例如 -2、-5、-6），但手动单不会很多，所以问题不大

