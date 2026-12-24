+++
date = '2026-12-16T10:45:00+08:00'
draft = false
title = 'QuantTradingCookbook 1 - HFT Query Service'
tags = ['QuantTradingCookbook']
+++

对于每日换仓的中高频策略，管理每日的交易数据是第二重要的事情。当天的交易执行会直接依赖其中的某些数据。

# 业务背景

从一支标准的量化基金产品生命周期来看，产品底下会有一个或多个股票账户，一个（大部分情况）期货账户。当有资金**申购**时，一般 T+1 或 T+2 **入金**到股票或期货账户中。每个账户自己的资金信息和仓位信息。策略进程根据分配给它的底仓和票池进行交易，一般来说还需要参考目标仓位。交易过程中会产生委托回报和成交回报。

# API
<details>
<summary>openapi.yaml</summary>

```yaml
openapi: "3.0.0"
info:
  description: 'HFT Query Service'
  version: 1.0.0
  title: HFT Query Service
paths:
  /v1/hft/productInfo/{productName}/subRed:
    get:
      description: 查询产品申赎金额
      operationId: getProductSubRed
      parameters:
        - $ref: '#/components/parameters/productParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: integer
        '404':
          description: 产品不存在
        '500':
          description: 服务器错误
    put:
      description: 设置产品申赎金额
      operationId: setProductSubRed
      parameters:
        - $ref: '#/components/parameters/productParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: integer
      responses:
        '204':
          description: successful operation
        '500':
          description: 服务器错误
  /v1/hft/accountInfo/{accountId}/positions:
    get:
      description: 查询账户仓位
      operationId: getAccountPositions
      parameters:
        - $ref: '#/components/parameters/accountParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/accountPositionInfo'
        '404':
          description: 账户不存在
        '500':
          description: 服务器错误
    put:
      description: 设置账户仓位
      operationId: setAccountPositions
      parameters:
        - $ref: '#/components/parameters/accountParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/accountPositionInfo'
      responses:
        '204':
          description: successful operation
        '404':
          description: 账户不存在
        '500':
          description: 服务器错误
    post:
      description: 设置账户 extra 仓位
      operationId: setAccountExtraPositions
      parameters:
        - $ref: '#/components/parameters/accountParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/accountPositionInfo'
      responses:
        '204':
          description: successful operation
        '404':
          description: 账户不存在
        '500':
          description: 服务器错误
  /v1/hft/accountInfo/{accountId}/accounts:
    get:
      description: 查询账户资金
      operationId: getAccountAccounts
      parameters:
        - $ref: '#/components/parameters/accountParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/accountInfo'
        '404':
          description: 账户不存在
        '500':
          description: 服务器错误
    put:
      description: 设置账户资金
      operationId: setAccountAccounts
      parameters:
        - $ref: '#/components/parameters/accountParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/accountInfo'
      responses:
        '204':
          description: successful operation
        '404':
          description: 账户不存在
        '500':
          description: 服务器错误
    post:
      description: 设置账户 extra 资金
      operationId: setAccountExtraAccounts
      parameters:
        - $ref: '#/components/parameters/accountParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/accountInfo'
      responses:
        '204':
          description: successful operation
        '404':
          description: 账户不存在
        '500':
          description: 服务器错误
  /v1/hft/accountInfo/{accountId}/transfer:
    get:
      description: 查询账户出入金
      operationId: getAccountTransfer
      parameters:
        - $ref: '#/components/parameters/accountParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: integer
        '404':
          description: 账户不存在
        '500':
          description: 服务器错误
    put:
      description: 设置账户出入金
      operationId: setAccountTransfer
      parameters:
        - $ref: '#/components/parameters/accountParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
                type: integer
      responses:
        '204':
          description: successful operation
        '404':
          description: 账户不存在
        '500':
          description: 服务器错误
  /v1/hft/pidInfo/{pid}/positions:
    get:
      description: 查询 pid 仓位
      operationId: getPidPositions
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/positionInfo'
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
    put:
      description: 设置 pid 交易底仓
      operationId: setPidPositions
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/positionInput'
      responses:
        "204":
          description: 更新成功
        '404':
          description: pid 不存在
  /v1/hft/pidInfo/{pid}/targetPositions:
    get:
      description: 查询 pid 交易目标仓位
      operationId: getPidTargetPositions
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
        - $ref: '#/components/parameters/versionParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/positionInput'
        '404':
          description: pid 不存在, 或目标仓位未设置
        '500':
          description: 服务器错误
    put:
      description: 设置 pid 交易目标仓位
      operationId: setPidTargetPositions
      parameters:
        - $ref: '#/components/parameters/pidParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/positionInput'
      responses:
        "200":
          description: 更新成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/versionInfo'
        '404':
          description: pid 不存在
    delete:
      description: 删除 pid 指定版本交易目标仓位
      operationId: deletePidTargetPositions
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
        - name: version
          description: 版本号
          in: query
          schema:
            type: integer
          required: true
      responses:
        '204':
          description: 删除成功
        '404':
          description: pid 不存在, 或目标仓位未设置
        '500':
          description: 服务器错误
  /v1/hft/pidInfo/{pid}/targetPositions/versions:
    get:
      description: 查询 pid 交易目标仓位版本信息
      operationId: getPidTargetPositionsVersions
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/versionInfo'
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
  /v1/hft/pidInfo/{pid}/orderbacks:
    get:
      description: 查询 pid 委托回报
      operationId: getPidOrderbacks
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/orderback'
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
    put:
      description: 设置 pid 委托回报
      operationId: setPidOrderbacks
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/orderback'
      responses:
        '204':
          description: successful operation
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
    post:
      description: 增加 pid 委托回报
      operationId: addPidOrderbacks
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/orderback'
      responses:
        '204':
          description: successful operation
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
  /v1/hft/pidInfo/{pid}/tradebacks:
    get:
      description: 查询 pid 成交回报
      operationId: getPidTradebacks
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/tradeback'
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
    put:
      description: 设置 pid 成交回报
      operationId: setPidTradebacks
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/tradeback'
      responses:
        '204':
          description: successful operation
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
    post:
      description: 增加 pid 成交回报
      operationId: addPidTradebacks
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/tradeback'
      responses:
        '204':
          description: successful operation
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
  /v1/hft/pidInfo/{pid}/pool/{poolType}:
    get:
      description: 查询 pid 订阅票池
      operationId: getPidPool
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/poolParam'
        - $ref: '#/components/parameters/dateParam'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/poolInfo'
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
    put:
      description: 设置 pid 订阅票池
      operationId: setPidPool
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/poolParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/poolInfo'
      responses:
        '204':
          description: successful operation
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
    post:
      description: 增加 pid 订阅票池
      operationId: addPidPool
      parameters:
        - $ref: '#/components/parameters/pidParam'
        - $ref: '#/components/parameters/poolParam'
        - $ref: '#/components/parameters/dateParam'
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/poolInfo'
      responses:
        '204':
          description: successful operation
        '404':
          description: pid 不存在
        '500':
          description: 服务器错误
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
      name: accountId
      description: account id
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
    productParam:
      name: productName
      description: 产品名称
      in: path
      required: true
      schema:
        type: string
    poolParam:
      name: poolType
      description: 票池类型
      in: path
      required: true
      schema:
        type: string
        enum:
          - security
          - index
          - sector
          - feat
          - black
    versionParam:
      name: version
      description: 版本号
      in: query
      schema:
        type: integer
  schemas:
    exchange_id:
      description: 交易所
      type: string
      enum:
      - SZ
      - SH
      - BJ
      - CFFEX
      - SHFE
      - DCE
      - CZCE
      - INE
      - GFE
      - UNKNOWN
    accountPositionInfo:
      description: 账户仓位信息
      type: object
      required:
        - instrument_id
        - exchange_id
        - yday_position
        - curr_position
        - direction
        - interest_rate
        - is_ratio
      properties:
        instrument_id:
          description: 标的
          type: string
          example: "000001"
        exchange_id:
          $ref: '#/components/schemas/exchange_id'
        yday_position:
          description: 底仓
          type: integer
        curr_position:
          description: 当前仓位
          type: integer
        direction:
          description: 多空方向
          type: integer
          enum:
            - 1
            - -1
        interest_rate:
          description: 券息
          type: number
          format: float
        is_ratio:
          description: 是否按市值比例计息. 若是, 则券息为按 365 天算的年利率; 若否, 则券息为日利息
          type: boolean
    accountPositionEntry:
      description: 账户仓位
      type: object
      required:
        - account_id
        - positions
      properties:
        account_id:
          description: 账户
          type: string
        positions:
          description: 仓位
          type: array
          items:
            $ref: '#/components/schemas/accountPositionInfo'
    positionInfo:
      description: 仓位信息
      type: object
      required:
        - instrument_id
        - yday_position
        - curr_position
      properties:
        instrument_id:
          description: 标的
          type: string
          example: "000001"
        yday_position:
          description: 底仓
          type: integer
        curr_position:
          description: 当前仓位
          type: integer
        direction:
          description: 多空方向
          type: integer
          enum:
            - 1
            - -1
          default: 1
    positionInput:
      description: 设置仓位信息
      type: object
      required:
        - instrument_id
        - position
      properties:
        instrument_id:
          description: 标的
          type: string
          example: "000001"
        position:
          description: 仓位, 底仓或目标仓位
          type: integer
        direction:
          description: 多空方向
          type: integer
          enum:
            - 1
            - -1
          default: 1
    accountInfo:
      description: 账户资金信息
      type: object
      required:
        - exchange
      properties:
        exchange:
          description: 市场
          enum:
            - SZ
            - SH
            - EXTRA
            - ALL
          type: string
        available:
          description: 可用资金
          type: number
          format: float
        opening_balance:
          description: 开盘资金
          type: number
          format: float
        buy_frozen:
          description: 买入冻结资金
          type: number
          format: float
        fee_frozen:
          description: 费用冻结资金
          type: number
          format: float
        total_fee:
          description: 总费用
          type: number
          format: float
        interest:
          description: 融券利息
          type: number
          format: float
        money_interest:
          description: 融资利息
          type: number
          format: float
        balance:
          description: 权益
          type: number
          format: float
        credit_cash:
          description: 融券可用资金
          type: number
          format: float
    accountEntry:
      description: 账户资金
      type: object
      required:
        - account_id
        - accounts
      properties:
        account_id:
          description: 账户
          type: string
        accounts:
          description: 资金
          type: array
          items:
            $ref: '#/components/schemas/accountInfo'
    subRedInfo:
      description: 申赎信息
      type: object
      required:
        - product_name
        - subscribe_amt
      properties:
        product_name:
          description: 产品代码
          type: string
        subscribe_amt:
          description: 申赎金额, 申正赎负
          type: integer
    transferInfo:
      description: 账户出入金
      type: object
      required:
        - account_id
        - transfer
      properties:
        account_id:
          description: 账户
          type: string
        transfer:
          description: 出入金金额, 入正出负
          type: integer
    offset:
      description: |
        开平标志: * 1 - 开 * 2 - 平 * 3 - 平昨 * 4 - 平今
      type: integer
      enum:
      - 1
      - 2
      - 3
      - 4
    direction:
      description: |
        买卖标志: * `1` - 买 * `2` - 卖
      type: integer
      enum:
      - 1
      - 2
    status:
      description: |
        委托状态: * `0` - 撤单失败 * `1` - 已报 * `2` - 挂单 * `3` - 未知 * `4` - 全成 * `5` - 已撤 * `6` - 拒单 * `7` - 风控拒单
      type: integer
      enum:
      - 0
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      - 7
    orderback:
      description: 委托回报
      type: object
      required:
        - instrument_id
        - exchange_id
        - internal_id
        - offset
        - direction
        - volume
        - price
        - status
      properties:
        instrument_id:
          description: 合约代码
          type: string
        exchange_id:
          $ref: '#/components/schemas/exchange_id'
        internal_id:
          description: 委托内部编号, pid 内唯一
          title: internal_id
          type: string
        offset:
          $ref: '#/components/schemas/offset'
        direction:
          $ref: '#/components/schemas/direction'
        volume:
          description: 委托数量
          type: integer
        price:
          description: 委托价格
          format: float
          type: number
        status:
          $ref: '#/components/schemas/status'
        traded_volume:
          description: 已成交数量
          type: integer
        reject_reason:
          description: 拒单原因
          type: string
        cancel_reject_reason:
          description: 撤单失败原因
          type: string
        order_time:
          description: 报单时间戳, %H:%M:%S.%sss
          type: string
        update_time:
          description: 更新(撤单)时间戳, %H:%M:%S.%sss
          type: string
        create_nano:
          description: 创建绝对时间, 单位纳秒
          type: string
        user_info:
          description: 策略自定义字段
          type: integer
        md_arrival_nano:
          description: 行情到达绝对时间, 单位纳秒
          type: string
        md_receive_nano:
          description: 策略收到行情绝对时间, 单位纳秒
          type: string
        order_input_nano:
          description: 策略调用报单接口绝对时间, 单位纳秒
          type: string
        order_send_nano:
          description: 系统发送柜台绝对时间, 单位纳秒
          type: string
        order_back_nano:
          description: 收到交易所回报绝对时间, 单位纳秒
          type: string
        log_time:
          description: 记录时间, %H:%M:%S.%sss
          type: string
    tradeback:
      description: 成交回报
      type: object
      required:
        - instrument_id
        - exchange_id
        - internal_id
        - offset
        - direction
        - volume
        - price
        - trade_time
        - trade_id
      properties:
        instrument_id:
          description: 合约代码
          type: string
        exchange_id:
          $ref: '#/components/schemas/exchange_id'
        internal_id:
          description: 对应委托编号
          type: string
        offset:
          $ref: '#/components/schemas/offset'
        direction:
          $ref: '#/components/schemas/direction'
        volume:
          description: 成交数量
          type: integer
        price:
          description: 成交价格
          format: float
          type: number
        trade_time:
          description: 成交时间戳, %H:%M:%S.%sss
          type: string
        create_nano:
          description: 创建绝对时间, 单位纳秒
          type: string
        trade_id:
          description: 成交内部编号, pid 内唯一
          type: string
        log_time:
          description: 记录时间, %H:%M:%S.%sss
          type: string
    poolInfo:
      description: 票池信息
      type: array
      items:
        type: string
    versionInfo:
      description: 版本信息
      type: object
      properties:
        version:
          description: 版本号
          type: integer
        timestamp:
          description: 时间戳
          type: string
```

</details>
&nbsp;

# 技术实现
![技术实现](hft1.png)
1. 全部交易数据可以直接以 json 文件形式存储在文件系统中，如果负载量大，再考虑其他存储形式。所有数据均提供 GET 和 PUT 接口，PUT 接口为全部覆盖
2. 一些交易数据实时从消息队列，例如 Kafka 中消费并写入文件，例如账户资金、账户持仓、账户出入金等
3. 一些交易数据在盘前或盘后经过定时任务处理后通过 PUT 接口存入，例如 pid 底仓和目标仓位、pid 委托和成交记录等
4. 一些交易数据由人工通过 PUT 接口存入，例如产品申赎记录等
5. 一些交易数据提供 POST 接口进行部分添加和更新
