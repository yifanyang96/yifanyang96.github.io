+++
date = '2026-12-18T13:00:00+08:00'
draft = false
title = 'QuantTradingCookbook 3 - Colo Ctrl Service'
tags = ['QuantTradingCookbook']
+++

# 业务背景

之前在 MetaService 中提到，pid 的概念是从实际运行的策略程序而来的。我们称策略程序所在的机器为 colo 机，在高频交易场景下，指的是券商/期货公司机房内的机器（行情接收和交易指令发送会更快）；当然也可以跑在任意的云服务器上。

1. 策略程序需要各种各样的参数，交易员也需要在盘中实时调整策略的参数
2. 策略还需要监听其他事件，例如票池的变化、仓位的变化
3. 一些对帐户的操作也需要在 colo 上进行，例如调拨资金、逆回购

# API
<details>
<summary>openapi.yaml</summary>

```yaml
openapi: "3.0.0"
info:
  description: 'Colo Control'
  version: 1.0.0
  title: Colo Control
paths:
  /v1/colo/configs/pids/{pid}:
    put:
      description: 保存 pid 的策略参数
      operationId: storeConfig
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/notifyParam'
      requestBody:
        content:
          text/plain:
            schema:
              type: string
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                additionalProperties: true
        '520':
          description: Colo Timeout
        '521':
          description: Mongo Update Error
    get:
      description: 查找 pid 的参数
      operationId: getConfigByPid
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                additionalProperties: true
    patch:
      description: 发送修改参数请求
      operationId: sendModification
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/notifyParam'
      requestBody:
        content:
          application/json:
            schema:
              type: object
              additionalProperties: true
      responses:
        '200':
          description: successful operation
          content:
            text/plain:
              schema:
                type: string
        '520':
          description: Colo Timeout
        '521':
          description: Mongo Update Error
  /v1/colo/configs/pids:
    post:
      description: 批量查询 pid 的策略参数
      operationId: getConfigsByPids
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                pids:
                  description: "Pids, 不填或者为空则查全部"
                  items:
                    type: integer
                  type: array
                date:
                  description: "日期, %Y-%m-%d, 不填则查最新"
                  type: string
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  additionalProperties: true
                  type: object
                type: array
          description: successful operation
  /v1/colo/configs/modifications/query:
    post:
      description: 根据状态或 pid 查询修改参数请求
      operationId: findModifications
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  description: 等待/成功/错误/超时
                  type: array
                  items:
                    type: string
                    enum:
                      - pending
                      - success
                      - error
                      - timeout
                pids:
                  description: Pids
                  type: array
                  items:
                    type: integer
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  additionalProperties: true
  /v1/colo/systemConfigs/pids/{pid}:
    put:
      description: 保存 pid 的系统参数
      operationId: storeSystemConfig
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/notifyParam'
      requestBody:
        content:
          text/plain:
            schema:
              type: string
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                additionalProperties: true
        '520':
          description: Colo Timeout
        '521':
          description: Mongo Update Error
    get:
      description: 查找 pid 的系统参数
      operationId: getSystemConfigByPid
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                additionalProperties: true
    patch:
      description: 发送 pid 修改系统参数请求
      operationId: sendPidSystemModification
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/notifyParam'
      requestBody:
        content:
          application/json:
            schema:
              type: object
              additionalProperties: true
      responses:
        '200':
          description: successful operation
          content:
            text/plain:
              schema:
                type: string
        '520':
          description: Colo Timeout
        '521':
          description: Mongo Update Error
  /v1/colo/systemConfigs/pids:
    post:
      description: 批量查询 pid 的系统参数
      operationId: getSystemConfigsByPids
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                pids:
                  description: "Pids, 不填或者为空则查全部"
                  items:
                    type: integer
                  type: array
                date:
                  description: "日期, %Y-%m-%d, 不填则查最新"
                  type: string
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  additionalProperties: true
                  type: object
                type: array
          description: successful operation
  /v1/colo/systemConfigs/modifications/query:
    post:
      description: 根据状态或 pid 查询修改系统参数请求
      operationId: findSystemModifications
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  description: 等待/成功/错误/超时
                  type: array
                  items:
                    type: string
                    enum:
                      - pending
                      - success
                      - error
                      - timeout
                pids:
                  description: Pids
                  type: array
                  items:
                    type: integer
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  additionalProperties: true
  /v1/colo/systemConfigs/colos/{colo}:
    put:
      description: 保存 colo 的系统参数
      operationId: storeColoSystemConfig
      parameters:
        - $ref: '#/components/parameters/coloParam'
      requestBody:
        content:
          text/plain:
            schema:
              type: string
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                additionalProperties: true
        '520':
          description: Colo Timeout
        '521':
          description: Mongo Update Error
    get:
      description: 查找 colo 的系统参数
      operationId: getSystemConfigByColo
      parameters:
        - $ref: '#/components/parameters/coloParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                additionalProperties: true
    patch:
      description: 发送修改 colo 系统参数请求
      operationId: sendColoSystemModification
      parameters:
        - $ref: '#/components/parameters/coloParam'
      requestBody:
        content:
          application/json:
            schema:
              type: object
              additionalProperties: true
      responses:
        '200':
          description: successful operation
          content:
            text/plain:
              schema:
                type: string
        '520':
          description: Colo Timeout
        '521':
          description: Mongo Update Error
  /v1/colo/configs/accounts/{account}:
    get:
      description: 查找 account 的 colo 的信息
      operationId: getColoInfoByAccount
      parameters:
        - $ref: '#/components/parameters/accountParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ColoInfo'
    put:
      description: 更新 account 对应的 colo 配置
      operationId: updateColoInfoByAccount
      parameters:
        - $ref: '#/components/parameters/accountParam'
      requestBody:
        content:
          application/json:
              schema:
                $ref: '#/components/schemas/ColoInfo'
      responses:
        '200':
          description: successful operation
        '521':
          description: Mongo Update Error
  /v1/colo/transfer/accounts/{account}:
    post:
      description: 发送资金调拨请求
      operationId: updateAccount
      parameters:
        - $ref: '#/components/parameters/accountParam'
      requestBody:
        content:
          application/json:
              schema:
                $ref: '#/components/schemas/AccountUpdateRequest'
      responses:
        '200':
          description: successful operation
        '522':
          description: Remote Error
  /v1/colo/switch/pids/{pid}:
    patch:
      description: 发送启停策略请求
      operationId: sendPidSwitch
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - name: switch
          description: 开关
          in: query
          required: true
          schema:
            type: boolean
      responses:
        '200':
          description: successful operation
        '522':
          description: Remote Error
  /v1/colo/switch/pids:
    post:
      description: 发送批量启停策略请求
      operationId: sendBatchPidSwitch
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                pids:
                  description: Pids
                  type: array
                  items:
                    type: integer
                switch:
                  description: 开关
                  type: boolean
      responses:
        '200':
          description: successful operation
        '522':
          description: Remote Error
  /v1/colo/orderInsert/{account}:
    post:
      description: 发送报单请求
      operationId: insertOrder
      parameters:
        - $ref: '#/components/parameters/accountParam'
      requestBody:
        content:
          application/json:
              schema:
                $ref: '#/components/schemas/InsertOrder'
      responses:
        '200':
          description: 报单返回
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/InsertOrderRtn'
        '522':
          description: Remote Error
    get:
      description: 查询报单请求
      operationId: queryInsertOrders
      parameters:
        - $ref: '#/components/parameters/accountParam'
      responses:
        '200':
          description: 报单返回
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/InsertOrderInfo'
  /v1/colo/orderAction/{account}:
    post:
      description: 发送撤单请求
      operationId: cancelOrder
      parameters:
        - $ref: '#/components/parameters/accountParam'
      requestBody:
        content:
          application/json:
              schema:
                $ref: '#/components/schemas/ActionOrder'
      responses:
        '200':
          description: 撤单返回
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ActionOrderRtn'
        '522':
          description: Remote Error
    get:
      description: 查询撤单请求
      operationId: queryActionOrders
      parameters:
        - $ref: '#/components/parameters/accountParam'
      responses:
        '200':
          description: 报单返回
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/ActionOrderInfo'
  /v1/colo/notification/{pid}/{event}:
    put:
      description: 发送 pid 通知
      operationId: sendPidNotification
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - name: event
          description: 事件
          in: path
          required: true
          schema:
            type: string
            enum:
              - system_config
              - strategy_config
              - security_pool
              - index_pool
              - sector_pool
              - feat_pool
              - black_pool
              - position
              - target_position
              - stop
      responses:
        '200':
          description: successful operation
        '520':
          description: Colo Timeout
components:
  parameters:
    pidParam:
      name: pid
      description: pid
      in: path
      required: true
      schema:
        type: integer
        format: int64
    accountParam:
      name: account
      description: account id
      in: path
      required: true
      schema:
        type: string
    coloParam:
      name: colo
      description: colo name
      in: path
      required: true
      schema:
        type: string
    dateParam:
      name: date
      description: 日期, %Y-%m-%d
      in: query
      schema:
        type: string
        format: date
      example: "2022-09-08"
    notifyParam:
      name: notify
      description: 是否通知 colo 并等待
      in: query
      schema:
        type: boolean
        default: false
  schemas:
    ColoInfo:
      type: object
      additionalProperties: true
    AccountUpdateRequest:
      type: object
      properties:
        out_exchange:
          description: 转出交易所代码
          type: string
        in_exchange:
          description: 转入交易所代码
          type: string
        amount:
          description: 转移资金
          type: number
          format: double
    Direction:
      description: 报单方向
      type: string
      enum:
        - buy
        - sell
        - buy_return
        - creation
        - redemption
        - credit_buy
        - credit_sell
        - subscription
        - buy_open
        - buy_close
        - sell_open
        - sell_close
        - covered_open
        - covered_close
        - option_exercise
        - underlying_freeze
        - underlying_unfreeze
        - reverse_repo
        - buy_close_tday
        - sell_close_tday
        - buy_close_yday
        - sell_close_yday
    Exchange:
      description: 交易所
      type: string
      enum:
        - SSE
        - SZSE
        - BSE
        - DCE
        - CZCE
        - GFEX
        - CFFEX
        - INE
        - SHFE
    OrderType:
      description: 报单类型
      type: string
      enum:
        - limit
        - sameparty_best
        - market_limit
        - fak
        - fok
        - fak_best_5
        - market_limit_5
        - limit_fok
    InsertOrder:
      type: object
      required:
        - instrument_id
        - direction
        - volume
        - price
        - exchange
      properties:
        pid:
          description: 单子归属的 pid, 如果并非高频, 则可以不填或填 0
          type: integer
          default: 0
        instrument_id:
          description: 标的, 期货必须使用内部统一字符 (大写)
          type: string
        exchange:
          $ref: '#/components/schemas/Exchange'
        direction:
          $ref: '#/components/schemas/Direction'
        order_type:
          $ref: '#/components/schemas/OrderType'
          default: limit
        volume:
          description: 数量, 股票/可转债为股, 期货为手
          type: integer
        price:
          description: 价格
          type: number
          format: double
    InsertOrderRtn:
      type: object
      properties:
        error_code:
          description: 错误码, 成功为 0
          type: integer
        error_msg:
          description: 错误信息, 成功为空
          type: string
        internal_id:
          description: 内部委托编号, 可用于撤单
          type: integer
    InsertOrderInfo:
      type: object
      properties:
        instrument_id:
          description: 标的
          type: string
        pid:
          description: 单子归属的 pid
          type: integer
        exchange:
          $ref: '#/components/schemas/Exchange'
        direction:
          $ref: '#/components/schemas/Direction'
        order_type:
          $ref: '#/components/schemas/OrderType'
        volume:
          description: 数量, 股票/可转债为股, 期货为手
          type: integer
        price:
          description: 价格
          type: number
          format: double
        error_code:
          description: 错误码, 成功为 0
          type: integer
        error_msg:
          description: 错误信息, 成功为空
          type: string
        internal_id:
          description: 内部委托编号, 可用于撤单
          type: integer
        timestamp:
          description: 时间戳
          type: string
    ActionOrder:
      type: object
      required:
        - instrument_id
        - internal_id
        - exchange
      properties:
        instrument_id:
          description: 标的
          type: string
        pid:
          description: 单子归属的 pid, 如果使用交易所委托编号, 则可以不填或填 0
          type: integer
          default: 0
        internal_id:
          description: 委托编号, 如果使用内部委托编号, 则必须填写 pid; 否则如果使用交易所委托编号, 则 pid 必须填为 0
          type: string
        exchange:
          $ref: '#/components/schemas/Exchange'
    ActionOrderRtn:
      type: object
      properties:
        error_code:
          description: 错误码, 成功为 0
          type: integer
        error_msg:
          description: 错误信息, 成功为空
          type: string
    ActionOrderInfo:
      type: object
      properties:
        instrument_id:
          description: 标的
          type: string
        pid:
          description: 单子归属的 pid
          type: integer
        internal_id:
          description: 委托编号
          type: string
        exchange:
          $ref: '#/components/schemas/Exchange'
        error_code:
          description: 错误码, 成功为 0
          type: integer
        error_msg:
          description: 错误信息, 成功为空
          type: string
        timestamp:
          description: 时间戳
          type: string
```

</details>

其中策略参数指的是由交易员或策略负责人制定的参数；系统参数指的是由交易系统开发或交易系统运维制定的交易系统平台的参数。

# 技术实现
参数存在 mongodb，每一种参数（策略参数或系统参数）需要 3 张表：
1. 当前参数表 config_collection：最新的参数快照
2. 历史参数表 config_history_collection：每一日最新的参数快照
3. 参数修改记录表 config_modification_collection：每一次修改行为的记录

更新/新建参数的流程如下：
![更新/新建参数](colo1.png)

通知机制利用消息队列，例如 Kafka，需要 2 个 topic：
1. notification.request
2. notification.response

service 端是 request 的 producer，是 response 的 consumer；策略端反之。

request 消息的 key 是 pid，策略端根据自己的 pid 只处理自己的消息；value 中有 id 表明这条消息的唯一标识符，和 event_type 表明是哪一种事件。

策略端收到消息并成功处理后，将同一条消息发到 response 中。