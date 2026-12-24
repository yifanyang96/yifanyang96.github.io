+++
date = '2026-12-17T10:26:00+08:00'
draft = false
title = 'QuantTradingCookbook 2 - PNL Calculation'
tags = ['QuantTradingCookbook']
+++

# 业务背景

1. 交易员需要监控实时交易状态
2. 每日复盘
3. 策略依赖实时交易状态以及历史的交易指标数据

由于 PNL（净利润）是指标中最重要的一个，我们简单地将指标的集合统称为 PNL。实时计算 PNL 的服务称为 PNL Realtime Service，计算每日 PNL 结算状态的服务称为 PNL Settle Service。

# 设计与实现

## PNL 字段

在每个 Meta 层级下（product/account/……），对每个 Meta 实例（product_id=1），PNL 最终表现为一个 dict/struct。

例如以下是一些共有的字段：

```cpp
struct CommonResultFields {
    double total_sell_value{0};
    double total_buy_value{0};
    double fee{0};
    double flow_fee{0};
    int buy_order_count{0};
    int sell_order_count{0};
    double buy_order_value{0};
    double sell_order_value{0};
    int cancel_buy_order_count{0};
    int cancel_sell_order_count{0};
    double cancel_buy_order_value{0};
    double cancel_sell_order_value{0};
    int order_count{0};
    int cancel_order_count{0};
    double cancel_sell_count_rate{0};
    double cancel_buy_count_rate{0};
    double cancel_count_rate{0};
    double order_value{0};
    double cancel_order_value{0};
    double cancel_sell_value_rate{0};
    double cancel_buy_value_rate{0};
    double cancel_value_rate{0};
    double total_net_value{0};
    double total_trade_value{0};
    double yday_pc{0};
    double turnover{0};
    double t0_gross{0};
    double exposure{0};
    double position_capital{0};
    double gross{0};
    double t0_pnl{0};
    double pnl{0};
    double nr{0};
    double interest{0};
    double debt{0};
    double yday_interest{0};
    double today_interest{0};
};
```

## 横向关系：DAG

对于字段之间的横向关系，它们形成了一张 DAG，例如：

![PNL DAG](pnl1.png)

其中箭头表示的是原始外部数据，方块表示的是 PNL 字段。

从实现上来说，我们构建的是一群函数（算子）的 DAG。

## 算子 Functor

首先定义算子：

```cpp
template<typename DataFields, typename ResultFields>
class IFnWrap {
public:
    virtual ~IFnWrap() = default;
    virtual bool call(const DataFields&, ResultFields&) = 0;
};

template<typename DataFields, typename ResultFields, typename Fn>
class FnWrap : public IFnWrap<DataFields, ResultFields> {
public:
    static_assert(std::is_invocable_r_v<bool, Fn, const DataFields&, ResultFields&>);
    FnWrap(Fn p) : func(p) {}
    bool call(const DataFields& data, ResultFields& result) override {return func(data, result);}
private:
    Fn func;
};

template<typename DataFields, typename ResultFields>
class Functor {
public:
    using IFnType=IFnWrap<DataFields, ResultFields>;

    Functor()=delete;
    
    template<typename Fn>
    Functor(const std::vector<std::string>& inputs, Fn f, const std::string& name) :
    inputs(inputs),
    name(name),
    func(std::make_unique<FnWrap<DataFields, ResultFields, Fn>>(f))
    {}

    bool run(const DataFields& data_fields, ResultFields& result_fields) const {
        return func->call(data_fields, result_fields);
    }

    std::vector<std::string> inputs;
    std::string name;
private:
    std::unique_ptr<IFnType> func;
};
```

就像上图所示，一个 PNL 字段会由原始外部数据，即 `DataFields` 和其他 PNL 字段或它本身，即 `ResultFields` ，共同生成。`DataFields` 和 `ResultFields` 对不同的 Meta 层级是不同的，因此这里作为模板参数传入。

算子的参数：
* `name`：一个 `string` 类型的名字作为唯一标识符
* `inputs`：依赖列表，注意可以是另一个算子的名字，也可以是 `DataFields` 某个字段的名字
* `func`：实际的函数对象 (经过 FnWrap 包装)
    
`run` 返回值表示是否产生了副作用（一般表示计算的字段有没有变化）。

下面是一个计算 exposure 的算子的例子：

```cpp
double calc_exposure(int position,
                     int volume_multiple,
                     double price) {
    /// Exposure
    return position * price * volume_multiple;
}

bool is_value_changed(double old_val, double new_val) {
    return std::abs(new_val - old_val) > 1e-5;
}

bool calc_exposure_fn(const TickerDataFields& data_fields, TickerResultFields& result_fields) {
    double result = calc_exposure(result_fields.position,
                                  data_fields.volume_multiple,
                                  result_fields.price);
    bool changed = is_value_changed(result_fields.exposure, result);
    result_fields.exposure = result;
    return changed;
}

Functor(
    std::vector<std::string>{"position", "price"}, //注意到 volume_multiple 不在 inputs 里，意思是这是个静态量
    &calc_exposure_fn,
    "exposure"
);
```

其中 `TickerDataFields` 和 `TickerResultFields` 在别处定义，这里先不需要关心。

## DAG 实现

有了 `Functor` 我们就可以实现 DAG 了：

```cpp
template<typename DataFields, typename ResultFields>
std::unordered_map<std::string, Functor<DataFields, ResultFields>> build_functor_map(
    std::vector<Functor<DataFields, ResultFields>>&& functors
) {
    using FunctorType=Functor<DataFields, ResultFields>;
    std::unordered_map<std::string, FunctorType> functor_map{};
    for (FunctorType& functor : functors) {
        functor_map.try_emplace(functor.name, std::move(functor));
    }
    return functor_map;
}

template<typename DataFields, typename ResultFields>
std::unordered_map<std::string, std::vector<std::string>> build_functor_graph(
    const std::vector<Functor<DataFields, ResultFields>>& functors
) {
    using FunctorType=Functor<DataFields, ResultFields>;
    std::unordered_map<std::string, std::vector<std::string>> functor_graph{};
    for (const FunctorType& functor : functors) {
        for (const std::string& in_functor : functor.inputs) {
            functor_graph[in_functor].push_back(functor.name);
        }
    }
    return functor_graph;
}

template<typename DataFields, typename ResultFields>
void bfs_functor_graph(
    std::queue<std::string>& functor_queue,
    std::unordered_map<std::string, Functor<DataFields, ResultFields>>& functor_map,
    const std::unordered_map<std::string, std::vector<std::string>>& functor_graph,
    const DataFields& data_fields,
    ResultFields& result_fields
) {
    using FunctorType=Functor<DataFields, ResultFields>;
    while (!functor_queue.empty()) {
        auto functor_name = functor_queue.front();
        functor_queue.pop();
        const FunctorType& functor = functor_map.at(functor_name);
        if (functor.run(data_fields, result_fields) && functor_graph.find(functor_name) != functor_graph.end()) {
            for (const std::string& next_functor_name : functor_graph.at(functor_name)) {
                functor_queue.push(next_functor_name);
            }
        }
    }
}
```

这里都是最基础的算法，没有什么特别的。

`build_functor_map` 构建了名字到 `Functor` 对象的映射；

`build_functor_graph` 构建了 DAG，也就是 `Functor` 名字到被它依赖的 `Functor` 名字列表的映射；

`bfs_functor_graph` 就是用最基础的 BFS 算法遍历 DAG，其中根据 `run` 有没有产生副作用来决定是否继续遍历。

## DAG 计算引擎：Transformer

我们现在可以定义 DAG 计算引擎：

```cpp
template<typename DataFields, typename ResultFields>
class SingleTransformer {
public:
    using FunctorType=Functor<DataFields, ResultFields>;
    SingleTransformer()=delete;
    SingleTransformer(std::vector<FunctorType>&& functors) :
    functor_graph(build_functor_graph<DataFields, ResultFields>(functors)),
    functor_map(build_functor_map<DataFields, ResultFields>(std::move(functors))) 
    {}

    void on_data(const std::string& data_type, const DataFields& data_map, ResultFields& result_map, bool start) {
        std::queue<std::string> functor_queue{};
        if (start) {
            if (functor_map.find(data_type) != functor_map.end()) {
                functor_queue.push(data_type);
            }
        }
        else if (functor_graph.find(data_type) != functor_graph.end()) {
            for (const auto& next_functor_name : functor_graph[data_type]) {
                functor_queue.push(next_functor_name);
            }
        }
        bfs_functor_graph(functor_queue,
                          functor_map,
                          functor_graph,
                          data_map,
                          result_map);
    }

    void full_run(const DataFields& data_map, ResultFields& result_map) {
        for (auto& functor_pair : functor_map) {
            on_data(functor_pair.first, data_map, result_map, true);
        }
    }
private:
    std::unordered_map<std::string, std::vector<std::string>> functor_graph;
    std::unordered_map<std::string, FunctorType> functor_map;
};
```

`on_data`：给定图上某个节点，从这个节点（可以选择包含或者不包含）往下游进行一次 BFS

`full_run`：对整个图进行一次 BFS 至终态

## 纵向关系

我们已经可以计算单个 Meta 层级下的 PNL，现在需要考虑不同 Meta 层级之间的 PNL 的纵向关系。

在 PNL 计算中，Meta 层级与 MetaService 中定义的有些许不同（回顾 Meta 的映射关系：[层级与对应关系]({{< relref "posts/QTCB-0/index.md#层级与对应关系" >}})）：

1. Ticker 级：某个 pid 下某支票的 PNL 实例
    * 实例的 key 为 (pid, ticker)
    * 下游的 key 为 pid
2. Pid 级：某个 pid 的 PNL 实例
    * 实例的 key 为 pid
    * 下游的 key 为 (account_id, strategy_id)
3. Strategy 级：某个 account 下某个 strategy 的 PNL 实例
    * 实例的 key 为 (account_id, strategy_id)
    * 下游的 key 为 account_id
4. Account 级：某个 account 的 PNL 实例
    * 实例的 key 为 account_id
    * 下游的 key 为 product_id
5. Product 级：某个 product 的 PNL 实例
    * 实例的 key 为 product_id
    * 下游的 key 为空，或者 "Total"
6. Total 级：总 PNL 实例
    * 实例的 key 为空，或者 "Total"
    * 无下游的 key

称它们互为上下游关系。某一级别的 PNL 只依赖当前级别的 `DataFields`、`ResultFields` 和上游 PNL。PNL 字段可以作如下分类：

1. 上游存在相同的字段：
    1. 可以由上游 PNL **直接求和**得到。例如 exposure、gross
    2. **不能**由上游 PNL 直接求和得到，但可以由当前级别 PNL 计算得到，且算子与上游相同（一般是一些比例类字段）。例如 rtn、cancel_value_rate
    3. **不能**由上游 PNL 直接求和得到，但可以由当前级别 PNL 计算得到，但**算子与上游不同**。例如 prev_equity、fee
2. 为当前级别新增，上游没有：
    1. 只需要 `DataFields` 就能计算，例如 cash
    2. 还需要 `ResultFields` 才能计算。例如 equity

## PNL 计算引擎：Aggregator

有了 PNL 上下游的性质，我们现在可以定义某一级别的 PNL 计算引擎：

```cpp
template<typename DataFields, typename ResultFields>
class Aggregator {
public:
    using FunctorType=Functor<DataFields, ResultFields>;
    using TransformerType=SingleTransformer<DataFields, ResultFields>;
    Aggregator()=delete;
    Aggregator(std::vector<FunctorType>&& agg_functors,
               std::vector<FunctorType>&& fwd_functors):
    agg_transformer(std::move(agg_functors)),
    fwd_transformer(std::move(fwd_functors))
    {}

    void pnl_delta_aggregate(const DataFields& data_map,
                             const ResultFields& delta_pnl,
                             ResultFields& result_pnl) {
        result_pnl.update(delta_pnl);
        agg_transformer.full_run(data_map, result_pnl);
    }

    void forward(const std::string& data_type,
                 const DataFields& data_map,
                 ResultFields& result_pnl) {
        fwd_transformer.on_data(data_type, data_map, result_pnl, false);
    }

    void mend(const std::string& field,
              const DataFields& data_map,
              ResultFields& result_pnl) {
        fwd_transformer.on_data(field, data_map, result_pnl, true);
    }
private:
    TransformerType agg_transformer;
    TransformerType fwd_transformer;
};
```

`agg_transformer` 作用是上游 PNL 更新后，更新当前 PNL 至终态。包含上述 1.2、1.3、2.2

`fwd_transformer` 作用是原始外部数据更新（或某个字段强制更新）后，更新当前 PNL 至终态。包含上述 1.3、2.1、2.2

因此现在最关键的就是
1. 定义每个级别的 `DataFields` 和 `ResultFields`
2. 实现与分类每个级别的字段的算子。（当然，在保证召回率为 100% 的情况下，精确率可以不要求 100%，代价就是图上多几个节点，会有一些不必要的重复计算）
