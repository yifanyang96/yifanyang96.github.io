+++
date = '2026-12-15T15:57:39+08:00'
draft = false
title = 'QuantTradingCookbook 0 - Meta Service'
tags = ['QuantTradingCookbook']
+++

量化交易处于中心地位的是：各交易单元的性质 (Property)、层级 (Hierarchy) 以及相互关系 (Mapping)。实现并管理它们的微服务称为 MetaService。注意，这里的中心地位，并不蕴含它们技术实现的难度及复杂度，仅表示之后的一切均依赖于它们，由此生发，此为 Meta 之意。
# 名词解释
* **产品**：一般对应一支基金产品。
* **账户**：一般对应一个券商或者期货公司的交易账户。
* **基准（benchmark）**：一般指一组指数的加权，例如 000852、000852:1|000905:1|000300:1，或空。
* **策略**：可以抽象地理解为交易行为的闭包 (Closure)，变量可以是产品或账户的性质、基准、底仓、票池、时间、自定义参数等等；交易行为可以是代码产生的也可以是人工产生的。当然，从字面上我们都能理解是什么意思。
* **进程**：在高频交易的场景下，一般对应机器上的一个进程。从定义上，应当理解为**某个策略在某一组（账户+底仓+票池）上的投影**。在大部分场景下，举例来说，进程 P 使用策略 S 负责交易账户 A 的上海票池。今后会将进程、program、pid 混用。
# 层级与对应关系
![层级与对应关系](meta1.png)
1. 产品对账户为 1 对 n，即一个产品下可能有多个账户，一个账户只能属于一个产品
2. 账户对策略为 n 对 m，即一个账户下可能有多个策略，一个策略可能属于多个账户
3. (账户, 策略) 对进程为 1 对 n，即一个 (账户, 策略) 的组合下可能有多个进程，一个进程只能属于一个 (账户, 策略) 的组合
# API
<details>
<summary>openapi.yaml</summary>

```yaml
openapi: 3.0.0
info:
  description: Meta Service
  title: Meta Service
  version: 1.0.0
paths:
  /v1/metas:
    get:
      description: 查询所有 meta 信息
      operationId: get_metas
      parameters:
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/metaInfo'
          description: successful operation
  /v1/metas/products:
    get:
      description: 查询所有产品信息
      operationId: get_product_metas
      parameters:
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/productInfo'
                type: array
          description: successful operation
    post:
      description: 新建产品信息
      operationId: create_product
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/productCreate'
      responses:
        "201":
          content:
            application/json:
              schema:
                type: integer
          description: 产品 ID
  /v1/metas/products/{product_id}:
    get:
      description: 根据 product id 查询产品信息
      operationId: get_product_meta_by_id
      parameters:
        - description: 产品 ID
          in: path
          name: product_id
          required: true
          schema:
            format: int64
            type: integer
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/productInfo'
          description: successful operation
    patch:
      description: 更新产品信息
      operationId: update_product
      parameters:
        - description: 产品 ID
          in: path
          name: product_id
          required: true
          schema:
            format: int64
            type: integer
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/productUpdate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/brokers:
    get:
      description: 查询所有券商信息
      operationId: get_broker_metas
      parameters:
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/brokerCreate'
                type: array
          description: successful operation
    post:
      description: 新建券商信息
      operationId: create_broker
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/brokerCreate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/brokers/{code}:
    get:
      description: 根据券商代码查询券商信息
      operationId: get_broker_meta_by_code
      parameters:
        - description: 券商代码
          in: path
          name: code
          required: true
          schema:
            type: string
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/brokerCreate'
          description: successful operation
    patch:
      description: 更新券商信息
      operationId: update_broker
      parameters:
        - description: 券商代码
          in: path
          name: code
          required: true
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/brokerUpdate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/accounts:
    get:
      description: 查询所有账户信息
      operationId: get_account_metas
      parameters:
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/accountInfo'
                type: array
          description: successful operation
    post:
      description: 新建账户信息
      operationId: create_account
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/accountCreate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/accounts/{account_id}:
    get:
      description: 根据 account id 查询账户信息
      operationId: get_account_meta_by_id
      parameters:
        - description: 账户代码
          in: path
          name: account_id
          required: true
          schema:
            type: string
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/accountInfo'
          description: successful operation
    patch:
      description: 更新账户信息
      operationId: update_account
      parameters:
        - description: 账户代码
          in: path
          name: account_id
          required: true
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/accountUpdate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/accounts/fee-rates/{account_id}:
    get:
      description: 根据 account id 查询费率信息
      operationId: get_fee_rate_by_account
      parameters:
        - description: 账户代码
          in: path
          name: account_id
          required: true
          schema:
            type: string
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/accountFeeInfo'
                type: array
          description: successful operation
  /v1/metas/strategies:
    get:
      description: 查询所有策略信息
      operationId: get_strategy_metas
      parameters:
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/strategyInfo'
                type: array
          description: successful operation
    post:
      description: 新建策略信息
      operationId: create_strategy
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/strategyCreate'
      responses:
        "201":
          content:
            application/json:
              schema:
                type: integer
          description: 策略 ID
  /v1/metas/strategies/{strategy_id}:
    get:
      description: 根据 strategy id 查询策略信息
      operationId: get_strategy_meta_by_id
      parameters:
        - description: 策略 ID
          in: path
          name: strategy_id
          required: true
          schema:
            format: int64
            type: integer
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/strategyInfo'
          description: successful operation
    patch:
      description: 更新策略信息
      operationId: update_strategy
      parameters:
        - description: 策略 ID
          in: path
          name: strategy_id
          required: true
          schema:
            format: int64
            type: integer
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/strategyUpdate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/strategies/indices:
    get:
      description: 查询所有账户策略基准指数信息
      operationId: get_strategy_indices
      parameters:
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/strategyIndicesInfo'
                type: array
          description: successful operation
    post:
      description: 新建/更新策略基准信息
      operationId: create_update_strategy_index
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/strategyIndexCreateUpdate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/channels:
    get:
      description: 查询所有通道信息
      operationId: get_channel_metas
      parameters:
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/channelCreate'
                type: array
          description: successful operation
    post:
      description: 新建通道信息
      operationId: create_channel
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/channelCreate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/channels/{code}:
    get:
      description: 根据通道代码查询通道信息
      operationId: get_channel_meta_by_code
      parameters:
        - description: 通道代码
          in: path
          name: code
          required: true
          schema:
            type: string
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/channelCreate'
          description: successful operation
    patch:
      description: 更新通道信息
      operationId: update_channel
      parameters:
        - description: 通道代码
          in: path
          name: code
          required: true
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/channelUpdate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/pids:
    get:
      description: 查询所有 program 信息
      operationId: get_pid_metas
      parameters:
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/programInfo'
                type: array
          description: successful operation
    post:
      description: 新建 program 信息
      operationId: create_program
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/programCreate'
      responses:
        "201":
          content:
            application/json:
              schema:
                type: integer
          description: PID
  /v1/metas/pids/{pid}:
    get:
      description: 根据 pid 查询 pid 信息
      operationId: get_pid_meta_by_id
      parameters:
        - description: pid
          in: path
          name: pid
          required: true
          schema:
            format: int64
            type: integer
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/programInfo'
          description: successful operation
    patch:
      description: 更新 program 信息
      operationId: update_program
      parameters:
        - description: pid
          in: path
          name: pid
          required: true
          schema:
            format: int64
            type: integer
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/programUpdate'
      responses:
        "204":
          description: 更新成功
  /v1/metas/pids/fee-rates/{pid}:
    get:
      description: 根据 pid 查询费率信息
      operationId: get_fee_rate_by_pid
      parameters:
        - description: pid
          in: path
          name: pid
          required: true
          schema:
            format: int64
            type: integer
        - date:
          $ref: '#/components/parameters/date'
      responses:
        "200":
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/feeRateInfo'
                type: array
          description: successful operation
components:
  parameters:
    date:
      name: date
      description: 日期, %Y-%m-%d
      in: query
      schema:
        type: string
        format: date
      example: "2022-09-08"
  schemas:
    status:
      default: stop
      description: "状态, 正常/暂停/下线"
      enum:
      - "on"
      - stop
      - "off"
      title: status
      type: string
    symbolType:
      description: 标的类型
      enum:
      - ETF
      - IH
      - IM
      - IC
      - bond
      - IF
      - stock
      - MF
      title: symbolType
      type: string
    exchange:
      description: 交易所
      enum:
      - SSE
      - CFFEX
      - SZSE
      title: exchange
      type: string
    channelFee:
      description: 各标的品种通道费率
      properties:
        symbol_type:
          $ref: '#/components/schemas/symbolType'
        fee_rate:
          description: 费率
          format: float
          title: fee_rate
          type: number
      required:
      - fee_rate
      - symbol_type
      title: channelFee
      type: object
    accountFee:
      description: 各标的品种账户费率
      properties:
        symbol_type:
          $ref: '#/components/schemas/symbolType'
        exchange:
          $ref: '#/components/schemas/exchange'
        fee_rate:
          description: 费率
          format: float
          title: fee_rate
          type: number
        flow_fee_rate:
          description: 流量费率
          format: float
          title: flow_fee_rate
          type: number
      required:
      - exchange
      - fee_rate
      - flow_fee_rate
      - symbol_type
      title: accountFee
      type: object
    accountFeeInfo:
      description: 账户各标的品种账户费率信息
      properties:
        account_id:
          description: 账户代码
          title: account_id
          type: string
        symbol_type:
          $ref: '#/components/schemas/symbolType'
        exchange:
          $ref: '#/components/schemas/exchange'
        fee_rate:
          description: 券商费率
          format: float
          title: fee_rate
          type: number
        flow_fee_rate:
          description: 流量费率
          format: float
          title: flow_fee_rate
          type: number
      required:
      - account_id
      - exchange
      - fee_rate
      - flow_fee_rate
      - symbol_type
      title: accountFeeInfo
      type: object
    productInfo:
      description: 产品信息
      properties:
        product_id:
          title: product_id
          type: integer
        product_type:
          description: "产品类型: 中性/指增"
          enum:
          - alpha
          - beta
          - bond
          - future
          - mixed
          title: product_type
          type: string
        product_code:
          description: 产品代码
          title: product_code
          type: string
        product_name:
          description: 产品中文全称
          title: product_name
          type: string
        fund_code:
          description: 基金代码
          title: fund_code
          type: string
        abbreviation:
          description: 产品中文简称
          title: abbreviation
          type: string
        status:
          $ref: '#/components/schemas/status'
        index:
          description: 基准指数
          example: "000905"
          nullable: true
          title: index
          type: string
        custody:
          description: 托管商
          title: custody
          type: string
        establish_date:
          description: 成立时间
          format: date
          nullable: true
          title: establish_date
          type: string
        open_date:
          description: 开放日
          nullable: true
          title: open_date
          type: string
        custody_outsourcing_fee_rate:
          description: 托管及外包费率
          format: float
          nullable: true
          title: custody_outsourcing_fee_rate
          type: number
        management_fee_rate:
          description: 管理费率
          format: float
          nullable: true
          title: management_fee_rate
          type: number
        profit_balance_ratio:
          description: 业绩报酬比例
          nullable: true
          title: profit_balance_ratio
          type: string
      required:
      - abbreviation
      - custody
      - fund_code
      - product_code
      - product_id
      - product_name
      - product_type
      - status
      title: productInfo
      type: object
    productCreate:
      description: 新建产品信息
      properties:
        product_type:
          description: "产品类型: 中性/指增"
          enum:
          - alpha
          - beta
          - bond
          - future
          - mixed
          title: product_type
          type: string
        product_code:
          description: 产品代码
          example: GLALPHA1
          title: product_code
          type: string
        product_name:
          description: 产品中文全称
          title: product_name
          type: string
        fund_code:
          description: 基金代码
          title: fund_code
          type: string
        abbreviation:
          description: 产品中文简称
          title: abbreviation
          type: string
        status:
          $ref: '#/components/schemas/status'
        index:
          description: 基准指数
          example: "000905"
          nullable: true
          title: index
          type: string
        custody:
          description: 托管商
          title: custody
          type: string
        establish_date:
          description: 成立时间
          format: date
          nullable: true
          title: establish_date
          type: string
        open_date:
          description: 开放日
          nullable: true
          title: open_date
          type: string
        custody_outsourcing_fee_rate:
          description: 托管及外包费率
          format: float
          nullable: true
          title: custody_outsourcing_fee_rate
          type: number
        management_fee_rate:
          description: 管理费率
          format: float
          nullable: true
          title: management_fee_rate
          type: number
        profit_balance_ratio:
          description: 业绩报酬比例
          nullable: true
          title: profit_balance_ratio
          type: string
      required:
      - abbreviation
      - custody
      - fund_code
      - product_code
      - product_name
      - product_type
      title: productCreate
      type: object
    productUpdate:
      description: 更新产品信息
      properties:
        product_type:
          description: "产品类型: 中性/指增"
          enum:
          - alpha
          - beta
          - bond
          - future
          - mixed
          title: product_type
          type: string
        product_code:
          description: 产品代码
          example: GLALPHA1
          title: product_code
          type: string
        product_name:
          description: 产品中文全称
          title: product_name
          type: string
        fund_code:
          description: 基金代码
          title: fund_code
          type: string
        abbreviation:
          description: 产品中文简称
          title: abbreviation
          type: string
        status:
          $ref: '#/components/schemas/status'
        index:
          description: 基准指数
          example: "000905"
          nullable: true
          title: index
          type: string
        custody:
          description: 托管商
          title: custody
          type: string
        establish_date:
          description: 成立时间
          format: date
          nullable: true
          title: establish_date
          type: string
        open_date:
          description: 开放日
          nullable: true
          title: open_date
          type: string
        custody_outsourcing_fee_rate:
          description: 托管及外包费率
          format: float
          nullable: true
          title: custody_outsourcing_fee_rate
          type: number
        management_fee_rate:
          description: 管理费率
          format: float
          nullable: true
          title: management_fee_rate
          type: number
        profit_balance_ratio:
          description: 业绩报酬比例
          nullable: true
          title: profit_balance_ratio
          type: string
      title: productUpdate
      type: object
    brokerCreate:
      description: 新建券商信息
      properties:
        code:
          description: 券商代码
          example: HXZQ
          title: code
          type: string
        title:
          description: 券商名称
          title: title
          type: string
      required:
      - code
      - title
      title: brokerCreate
      type: object
    brokerUpdate:
      description: 更新券商信息
      properties:
        title:
          description: 券商名称
          title: title
          type: string
      required:
      - title
      title: brokerUpdate
      type: object
    accountInfo:
      description: 账户信息
      properties:
        account_id:
          description: 账户代码
          title: account_id
          type: string
        account_type:
          description: 账户类型
          enum:
          - future
          - stock
          - stock-credit
          - mixed
          - futures-hft
          title: account_type
          type: string
        product_id:
          description: 所属产品 ID
          title: product_id
          type: integer
        broker:
          description: 券商代码
          title: broker
          type: string
        account_name:
          description: =账户代码
          title: account_name
          type: string
        status:
          $ref: '#/components/schemas/status'
      required:
      - account_id
      - account_name
      - account_type
      - broker
      - product_id
      - status
      title: accountInfo
      type: object
    accountCreate:
      description: 新建账户信息
      properties:
        account_id:
          description: 账户代码
          title: account_id
          type: string
        account_type:
          description: 账户类型
          enum:
          - future
          - stock
          - stock-credit
          - mixed
          - futures-hft
          title: account_type
          type: string
        product_code:
          description: "所属产品代码, 与 productCreate.product_code 保持一致"
          title: product_code
          type: string
        broker:
          description: "券商代码, 与 brokerCreate.code 保持一致"
          title: broker
          type: string
        status:
          $ref: '#/components/schemas/status'
        fee:
          description: 各标的品种通道费率
          items:
            $ref: '#/components/schemas/accountFee'
          title: fee
          type: array
      required:
      - account_id
      - account_type
      - broker
      - fee
      - product_code
      title: accountCreate
      type: object
    accountUpdate:
      description: 更新账户信息
      properties:
        account_type:
          description: 账户类型
          enum:
          - future
          - stock
          - stock-credit
          - mixed
          - futures-hft
          title: account_type
          type: string
        product_code:
          description: "所属产品代码, 与 productCreate.product_code 保持一致"
          title: product_code
          type: string
        broker:
          description: "券商代码, 与 brokerCreate.code 保持一致"
          title: broker
          type: string
        status:
          $ref: '#/components/schemas/status'
        fee:
          description: 各标的品种通道费率
          items:
            $ref: '#/components/schemas/accountFee'
          title: fee
          type: array
      title: accountUpdate
      type: object
    strategyInfo:
      description: 策略信息
      properties:
        strategy_id:
          description: 策略 ID
          title: strategy_id
          type: integer
        strategy_name:
          description: 策略名
          title: strategy_name
          type: string
        description:
          description: 策略类型
          enum:
          - long_active
          - short_hedge
          - long_passive
          - short_active
          nullable: true
          title: description
          type: string
        status:
          $ref: '#/components/schemas/status'
      required:
      - description
      - status
      - strategy_id
      - strategy_name
      title: strategyInfo
      type: object
    strategyCreate:
      description: 新建策略信息
      properties:
        strategy_name:
          description: 策略名
          title: strategy_name
          type: string
        description:
          description: 策略类型
          enum:
          - long_active
          - short_hedge
          - long_passive
          - short_active
          title: description
          type: string
        status:
          $ref: '#/components/schemas/status'
      required:
      - description
      - strategy_name
      title: strategyCreate
      type: object
    strategyUpdate:
      description: 更新策略信息
      properties:
        strategy_name:
          description: 策略名
          title: strategy_name
          type: string
        description:
          description: 策略类型
          enum:
          - long_active
          - short_hedge
          - long_passive
          - short_active
          title: description
          type: string
        status:
          $ref: '#/components/schemas/status'
      title: strategyUpdate
      type: object
    channelCreate:
      description: 新建通道信息
      properties:
        code:
          description: 通道代码
          example: kafang
          title: code
          type: string
        title:
          description: 通道名称
          title: title
          type: string
        fee:
          description: 各标的品种通道费率
          items:
            $ref: '#/components/schemas/channelFee'
          title: fee
          type: array
      required:
      - code
      - fee
      - title
      title: channelCreate
      type: object
    channelUpdate:
      description: 更新通道信息
      properties:
        title:
          description: 通道名称
          title: title
          type: string
        fee:
          description: 各标的品种通道费率
          items:
            $ref: '#/components/schemas/channelFee'
          title: fee
          type: array
      title: channelUpdate
      type: object
    programInfo:
      description: pid 信息
      properties:
        pid:
          description: pid
          title: pid
          type: integer
        strategy_id:
          description: 策略 ID
          title: strategy_id
          type: integer
        account_id:
          description: 账户代码
          title: account_id
          type: string
        channel:
          description: 通道代码
          title: channel
          type: string
        client_name:
          description: 发单需要填写的 Client Name
          nullable: true
          title: client_name
          type: string
        status:
          $ref: '#/components/schemas/status'
        index:
          description: 基准指数
          example: "000905"
          nullable: true
          title: index
          type: string
        pool:
          description: 票池
          nullable: true
          title: pool
          type: string
        colo_service:
          description: Colo 或本地交易
          nullable: true
          title: colo_service
          type: string
      required:
      - account_id
      - channel
      - pid
      - status
      - strategy_id
      title: programInfo
      type: object
    programCreate:
      description: 新建 pid 信息
      properties:
        strategy_name:
          description: "策略名, 与 strategyCreate.strategy_name 保持一致"
          title: strategy_name
          type: string
        account_id:
          description: "账户代码, 与 accountCreate.account_id 保持一致"
          title: account_id
          type: string
        channel:
          description: "通道代码, 与 channelCreate.code 保持一致"
          title: channel
          type: string
        client_name:
          description: 发单需要填写的 Client Name
          nullable: true
          title: client_name
          type: string
        status:
          $ref: '#/components/schemas/status'
        index:
          description: 基准指数
          example: "000905"
          nullable: true
          title: index
          type: string
        pool:
          description: 票池
          nullable: true
          title: pool
          type: string
        colo_service:
          description: Colo 或本地交易
          nullable: true
          title: colo_service
          type: string
      required:
      - account_id
      - channel
      - strategy_name
      title: programCreate
      type: object
    programUpdate:
      description: 更新 pid 信息
      properties:
        strategy_name:
          description: "策略名, 与 strategyCreate.strategy_name 保持一致"
          title: strategy_name
          type: string
        account_id:
          description: "账户代码, 与 accountCreate.account_id 保持一致"
          title: account_id
          type: string
        channel:
          description: "通道代码, 与 channelCreate.code 保持一致"
          title: channel
          type: string
        client_name:
          description: 发单需要填写的 Client Name
          nullable: true
          title: client_name
          type: string
        status:
          $ref: '#/components/schemas/status'
        index:
          description: 基准指数
          example: "000905"
          nullable: true
          title: index
          type: string
        pool:
          description: 票池
          nullable: true
          title: pool
          type: string
        colo_service:
          description: Colo 或本地交易
          nullable: true
          title: colo_service
          type: string
      title: programUpdate
      type: object
    feeRateInfo:
      description: 费率信息
      properties:
        pid:
          description: pid
          title: pid
          type: integer
        exchange_id:
          $ref: '#/components/schemas/exchange'
        symbol_type:
          $ref: '#/components/schemas/symbolType'
        channel_fee:
          description: 通道费率
          format: float
          title: channel_fee
          type: number
        account_fee:
          description: 券商费率
          format: float
          title: account_fee
          type: number
        flow_fee:
          description: 流量费率
          format: float
          title: flow_fee
          type: number
      required:
      - account_fee
      - channel_fee
      - exchange_id
      - flow_fee
      - pid
      - symbol_type
      title: feeRateInfo
      type: object
    strategyIndicesInfo:
      description: 策略基准指数信息
      properties:
        strategy_id:
          description: 策略 ID
          title: strategy_id
          type: integer
        account_id:
          description: 账户代码
          title: account_id
          type: string
        index:
          description: 基准指数
          example: "000905"
          title: index
          type: string
      required:
      - account_id
      - index
      - strategy_id
      title: strategyIndicesInfo
      type: object
    strategyIndexCreateUpdate:
      description: 新建/更新策略基准指数信息
      properties:
        account_id:
          description: "账户代码, 与 accountCreate.account_id 保持一致"
          title: account_id
          type: string
        strategy_name:
          description: "策略名, 与 strategyCreate.strategy_name 保持一致"
          title: strategy_name
          type: string
        index:
          description: 基准指数
          example: "000905"
          title: index
          type: string
      required:
      - account_id
      - index
      - strategy_name
      title: strategyIndexCreateUpdate
      type: object
    metaInfo:
      properties:
        product:
          items:
            $ref: '#/components/schemas/productInfo'
          title: product
          type: array
        account:
          items:
            $ref: '#/components/schemas/accountInfo'
          title: account
          type: array
        strategy:
          items:
            $ref: '#/components/schemas/strategyInfo'
          title: strategy
          type: array
        strategy_index:
          items:
            $ref: '#/components/schemas/strategyIndicesInfo'
          title: strategy_index
          type: array
        pid:
          items:
            $ref: '#/components/schemas/programInfo'
          title: pid
          type: array
        tax_fee_rate:
          $ref: '#/components/schemas/getMetas_200_response_tax_fee_rate'
        fee_rate:
          items:
            $ref: '#/components/schemas/feeRateInfo'
          title: fee_rate
          type: array
      required:
      - account
      - fee_rate
      - pid
      - product
      - strategy
      - strategy_index
      - tax_fee_rate
      title: metaInfo
      type: object
```

</details>
&nbsp;

# 技术实现
1. 最新数据存在 mysql 或其他结构化数据库，历史数据存在文件系统或其他持久化存储
2. 发生修改时，首先修改 mysql 表中数据，再在文件系统中记录： 

    1. 修改的表当前的 snapshot，以日级别存储
    2. index 文件中记录当天日期，为了查询指定日期数据时快速读取该日 snapshot
# 规则
1. 所有查询接口不填日期时，表示查询当前最新数据（mysql）
2. 按日期查询时，返回给定日期之前（不包含）最近的快照
3. 查询时，status 的 stop/off 状态有传递和继承关系，即若某一节点 status=stop/off，则下层子树所有节点均为 status=stop/off，传递优先级如下：

    * account <- product;
    * pid 
        
        1. <- strategy
        2. <- account
        3. <- product
4. 查询时，非空 index 对下层子树所有 index 为空的节点有传递和继承关系，传递优先级如下： 

    * pid 
        
        1. <- account_strategy
        2. <- product