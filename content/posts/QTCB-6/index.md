+++
date = '2026-12-22T14:07:00+08:00'
draft = false
title = 'QuantTradingCookbook 6 - Client API'
tags = ['QuantTradingCookbook']
+++

之前我们已经介绍了 HFT Query Service、Colo Ctrl Service 服务端的部分，现在就要考虑如何将客户端 API 实现到 RealSDK/LocaltestSDK 中。

# 设计
## 概览
1. 增加 4 个 API：
    1. ConfigAPI，用于管理：
        1. 机器配置（同一 colo 均相同，并且不支持实时更改）
        2. 系统配置
        3. 策略配置
    2. PoolAPI，用于管理票池，包括交易票池、指数票池、概念票池、因子票池
    3. HFTAPI，用于管理：
        1. 交易黑名单
        2. 底仓
        3. 目标仓位
    4. NotificationAPI（仅实盘有），用于接收各类事件的通知
2. 所有 API 均采用工厂（多态）+单例+缓存+代理的设计模式
3. 优先使用网络请求，备用文件形式
## 工厂模式
1. 定义接口，子类不同实现（一个网络实现，一个文件实现）
2. 工厂类根据配置决定使用哪个实现，并且可以实时切换
## 单例模式
1. 工厂类中有一个 `static std::unique_ptr<API>` 私有成员和一个 `static const std::unique_ptr<API>& getInstance()` 公有方法，用户只能通过 `getInstance` 得到对应 API 实例
2. API 的构造函数是 `protected` 的，只能由工厂类进行构造
## 缓存模式
这里缓存有两层意义
1. 数据先缓存在类的成员变量中，调用查询接口时仅从成员变量中获取，减少外部请求数量；因此主要实现逻辑便移至 reload 接口，负责外部请求并更新成员变量
2. 由于文件实现是网络实现的备用，数据需要在文件中进行备份，使得在切换至文件模式后，数据状态是连续的。因此额外需要一个 BackupAPI 提供缓存接口，API 中需要内含一个 BackupAPI，子类需要在 reload 时进行缓存。BackupAPI 提供读取接口，文件实现可以直接使用 BackupAPI 的读取接口，保证存和读统一管理
3. 回测时可以直接使用 FileAPI 
![缓存](api1.png)
## 代理模式
1. API 只提供 public 查询接口，其他接口均为 protected/private
2. Reload 仅发生在构造时和事件通知时，因此需要为 NotificationAPI 创建一个 reload 中介，仅提供 reload 接口
3. 多日回测时，每天的票池和仓位都有特殊的计算方式；批量回测时，每个进程的参数会有不同。因此需要从外部手动设置数据，API 增加 manual 接口，同上，为 LocaltestRuntime 创建一个 manual 中介，仅提供 manual 接口
![代理](api2.png)
# 通知机制
1. 通知事件基本上与 ConfigAPI、PoolAPI 和 HFTAPI 数据变化一一对应，因此收到事件时先调用 reload 方法获取最新数据，再通知下游
2. 下游对于票池类的变化，需要计算新增订阅和取消订阅的集合，分别进行处理
3. 交易票池变化比较特殊，因为票池变化也伴随着底仓和目标仓位的变化，因此同时需要 reload 仓位。此外新增订阅和取消订阅中的步骤顺序（PositionManager, TradeAdapter, DataAdapter）也有讲究
4. 优先使用 Kafka 进行通讯：需要 2 个 topic 负责 request 和 response。通知端发送至 request topic，key 为 pid，value 为 {"event": event, "id": id}，其中 id 为消息唯一标识；策略端消费 request topic，并将消息原样发回至 response topic；通知端消费 response topic，并设置超时。实现相较 http / grpc 更轻、更简单，但由于是异步，稳定性略差，并且网络流量也更多
![通知](api3.png)

# 实现

以下是 PoolAPI 和 HFTAPI 的头文件实现：

<details>
<summary>hft_query_api.h</summary>

```cpp
#pragma once
#include "internallibs/ini_reader_new.h"
#include "internallibs/types.h"
#include <vector>
#include <string>
#include <optional>
#include <memory>
#include <shared_mutex>

namespace common {
    class Logger;
}
namespace adapter {
template<bool,bool>
class LocaltestRuntime;
}
namespace internallibs{
enum PoolType {
    SECURITY_POOL,
    INDEX_POOL,
    SECTOR_POOL,
    FEAT_POOL,
    BLACK_POOL
};

const char* poolToStr(PoolType pool_type);

struct HFTPositionEntry{
    std::string instrument_id;
    common::OffsetType offset;
    int position;
};

using HFTPoolInfo=std::vector<std::string>;
using HFTPositionInfo=std::vector<HFTPositionEntry>;
struct HFTAccountInfo{
    double available{0};
};

class PoolInfoBackup {
public:
    friend class PoolQueryAPI;
    virtual ~PoolInfoBackup();
    virtual bool serializePoolInfo(const HFTPoolInfo&, PoolType) = 0;
    virtual std::optional<HFTPoolInfo> deserializePoolInfo(PoolType) const = 0;
protected:
    PoolInfoBackup();

    std::shared_ptr<common::Logger> logger;
private:
    virtual bool init(INIReaderNew& global_reader) = 0;
};

class HFTInfoBackup {
public:
    friend class HFTQueryAPI;
    virtual ~HFTInfoBackup();
    virtual bool serializeBlackPoolInfo(const HFTPoolInfo&) = 0;
    virtual std::optional<HFTPoolInfo> deserializeBlackPoolInfo() const = 0;
    virtual bool serializePositionInfo(const HFTPositionInfo&) = 0;
    virtual std::optional<HFTPositionInfo> deserializePositionInfo() const = 0;
    virtual bool serializeTargetPositionInfo(const HFTPositionInfo&) = 0;
    virtual std::optional<HFTPositionInfo> deserializeTargetPositionInfo() const = 0;
    virtual bool serializeAccountInfo(const HFTAccountInfo&) = 0;
    virtual std::optional<HFTAccountInfo> deserializeAccountInfo() const = 0;
protected:
    HFTInfoBackup();

    std::shared_ptr<common::Logger> logger;
private:
    virtual bool init(INIReaderNew& global_reader) = 0;
};

class PoolQueryAPI {
public:
    friend class PoolQueryFactory;
    template<bool> friend class HFTReloadAttorney;
    template<bool> friend class HFTManualAttorney;
    virtual ~PoolQueryAPI();
    std::optional<HFTPoolInfo> getPool(PoolType pool_type) const;
protected:
    PoolQueryAPI();

    std::shared_ptr<common::Logger> logger;
    std::unique_ptr<PoolInfoBackup> backup_api{nullptr};
private:
    bool init(INIReaderNew& global_reader);
    virtual bool initImpl(INIReaderNew& global_reader) = 0;

    bool reloadPool(PoolType pool_type);
    virtual std::optional<HFTPoolInfo> queryPool(PoolType pool_type) const = 0;
    void manualPool(PoolType pool_type, const HFTPoolInfo& pool_info);
    mutable std::shared_mutex security_pool_mutex;
    std::optional<HFTPoolInfo> security_pool;
    mutable std::shared_mutex index_pool_mutex;
    std::optional<HFTPoolInfo> index_pool;
    mutable std::shared_mutex sector_pool_mutex;
    std::optional<HFTPoolInfo> sector_pool;
    mutable std::shared_mutex feat_pool_mutex;
    std::optional<HFTPoolInfo> feat_pool;
};

class HFTQueryAPI {
public:
    friend class HFTQueryFactory;
    template<bool> friend class HFTReloadAttorney;
    template<bool> friend class HFTManualAttorney;
    virtual ~HFTQueryAPI();
    std::optional<HFTPoolInfo> getBlackPool() const;
    std::optional<HFTPositionInfo> getPositions() const;
    std::optional<HFTPositionInfo> getTargetPositions() const;
    std::optional<HFTAccountInfo> getAccount() const;
protected:
    HFTQueryAPI();

    std::shared_ptr<common::Logger> logger;
    std::unique_ptr<HFTInfoBackup> backup_api{nullptr};
private:
    bool init(INIReaderNew& global_reader);
    virtual bool initImpl(INIReaderNew& global_reader) = 0;

    bool reloadBlackPool();
    bool reloadPositions();
    bool reloadTargetPositions();
    bool reloadAccount();
    virtual std::optional<HFTPoolInfo> queryBlackPool() const = 0;
    virtual std::optional<HFTPositionInfo> queryPositions() const = 0;
    virtual std::optional<HFTPositionInfo> queryTargetPositions() const = 0;
    virtual std::optional<HFTAccountInfo> queryAccount() const = 0;

    void manualBlackPool(const HFTPoolInfo& pool_info);
    void manualPositions(const HFTPositionInfo& position_info);
    void manualTargetPositions(const HFTPositionInfo& position_info);
    void manualAccount(const HFTAccountInfo& account_info);

    mutable std::shared_mutex black_pool_mutex;
    std::optional<HFTPoolInfo> black_pool;
    mutable std::shared_mutex position_mutex;
    std::optional<HFTPositionInfo> position;
    mutable std::shared_mutex target_position_mutex;
    std::optional<HFTPositionInfo> target_position;
    mutable std::shared_mutex account_mutex;
    std::optional<HFTAccountInfo> account_info;
};

class PoolQueryFactory {
public:
    static const std::unique_ptr<PoolQueryAPI>& getInstance();
    static bool build(INIReaderNew& global_reader);
private:
#ifdef LOCALTEST_API
    thread_local static std::unique_ptr<PoolQueryAPI> api;
    thread_local static std::shared_mutex api_mutex;
#else
    static std::unique_ptr<PoolQueryAPI> api;
    static std::shared_mutex api_mutex;
#endif
};

class HFTQueryFactory {
public:
    static const std::unique_ptr<HFTQueryAPI>& getInstance();
    static bool build(INIReaderNew& global_reader);
private:
#ifdef LOCALTEST_API
    thread_local static std::unique_ptr<HFTQueryAPI> api;
    thread_local static std::shared_mutex api_mutex;
#else
    static std::unique_ptr<HFTQueryAPI> api;
    static std::shared_mutex api_mutex;
#endif
};

template<bool enable_trade>
class HFTReloadAttorney {
private:
    template<bool> friend class NotificationAPIImpl;
    static bool reloadPool(PoolType pool_type) {
        const auto& api = PoolQueryFactory::getInstance();
        if (api == nullptr)
            return false;
        return api->reloadPool(pool_type);
    }
    template<typename T=void>
    static typename std::enable_if<std::is_same<T, void>::value && enable_trade, bool>::type reloadBlackPool() {
        const auto& api = HFTQueryFactory::getInstance();
        if (api == nullptr)
            return false;
        return api->reloadBlackPool();
    }
    template<typename T=void>
    static typename std::enable_if<std::is_same<T, void>::value && enable_trade, bool>::type reloadPositions() {
        const auto& api = HFTQueryFactory::getInstance();
        if (api == nullptr)
            return false;
        return api->reloadPositions();
    }    
    template<typename T=void>
    static typename std::enable_if<std::is_same<T, void>::value && enable_trade, bool>::type reloadTargetPositions() {
        const auto& api = HFTQueryFactory::getInstance();
        if (api == nullptr)
            return false;
        return api->reloadTargetPositions();
    }
    template<typename T=void>
    static typename std::enable_if<std::is_same<T, void>::value && enable_trade, bool>::type reloadAccount() {
        const auto& api = HFTQueryFactory::getInstance();
        if (api == nullptr)
            return false;
        return api->reloadAccount();
    }
};

template<bool enable_trade>
class HFTManualAttorney {
private:
    template<bool,bool> friend class adapter::LocaltestRuntime;
    static void manualPool(PoolType pool_type, const HFTPoolInfo& pool_info) {
        const auto& api = PoolQueryFactory::getInstance();
        if (api == nullptr)
            return;
        api->manualPool(pool_type, pool_info);
    }
    template<typename T=void>
    static typename std::enable_if<std::is_same<T, void>::value && enable_trade, void>::type manualBlackPool(const HFTPoolInfo& pool_info) {
        const auto& api = HFTQueryFactory::getInstance();
        if (api == nullptr)
            return;
        api->manualBlackPool(pool_info);
    }
    template<typename T=void>
    static typename std::enable_if<std::is_same<T, void>::value && enable_trade, void>::type manualPositions(const HFTPositionInfo& position_info) {
        const auto& api = HFTQueryFactory::getInstance();
        if (api == nullptr)
            return;
        api->manualPositions(position_info);
    }
    template<typename T=void>
    static typename std::enable_if<std::is_same<T, void>::value && enable_trade, void>::type manualTargetPositions(const HFTPositionInfo& position_info) {
        const auto& api = HFTQueryFactory::getInstance();
        if (api == nullptr)
            return;
        api->manualTargetPositions(position_info);
    }
    template<typename T=void>
    static typename std::enable_if<std::is_same<T, void>::value && enable_trade, void>::type manualAccount(const HFTAccountInfo& account_info) {
        const auto& api = HFTQueryFactory::getInstance();
        if (api == nullptr)
            return;
        api->manualAccount(account_info);
    }
};
}
```

</details>

其中要注意回测时由于会有多线程并行回测，因此需要加 thread_local 修饰。

以下是 NotificationAPI 的头文件实现：

<details>
<summary>notification_api.h</summary>

```cpp
#pragma once
#include <vector>
#include <functional>
#include <memory>
#include <shared_mutex>
#include <atomic>
#include <type_traits>
#include "internallibs/quick_bind.h"
#include "internallibs/ini_reader_new.h"
#include "internallibs/types.h"
namespace common {
    class Logger;
}
namespace internallibs{

// Helper type traits to detect template member function f
template<typename T, typename = void>
struct has_template_on_notify : std::false_type {};

template<typename T>
struct has_template_on_notify<T, std::void_t<decltype(&T::template OnNotify<>)>> : std::true_type {};

class NotificationAPI {
public:
    friend class NotificationFactory;
    virtual ~NotificationAPI();
    template<typename CLASSPTR>
    inline void addListener(CLASSPTR class_ptr) {
        typedef typename std::remove_pointer<CLASSPTR>::type Classname;
        std::unique_lock<std::shared_mutex> lock(listener_mutex);
        if constexpr (has_template_on_notify<Classname>::value) {
            listeners.push_back(quick_bind(&Classname::template OnNotify<>, class_ptr));
        }
        else {
            listeners.push_back(quick_bind(&Classname::OnNotify, class_ptr));
        }
    }
    void start();
    void stop();
protected:
    NotificationAPI();
    NotificationAPI(NotificationAPI&& other);

    virtual void notify(NotificationEvent event) = 0;

    std::shared_ptr<common::Logger> logger;
    uint32_t poll_interval;
    std::shared_mutex listener_mutex;
    std::vector<std::function<void(NotificationEvent)>> listeners;
private:
    bool init(INIReaderNew& global_reader);
    virtual void poll() = 0;
    virtual bool initImpl(INIReaderNew& global_reader) = 0;
    void consume();
    
    std::atomic_bool running{true};
    std::atomic_bool stopped{true};
};

template<bool enable_trade>
class NotificationAPIImpl: public NotificationAPI {
public:
    friend class NotificationFactory;
    virtual ~NotificationAPIImpl() {}
protected:
    NotificationAPIImpl(): NotificationAPI() {}
    NotificationAPIImpl(NotificationAPI&& other) : NotificationAPI(std::move(other)) {}
    void notify(NotificationEvent event) override;
};

class NotificationFactory {
public:
    static const std::unique_ptr<NotificationAPI>& getInstance();
    template<bool enable_trade>
    static bool build(INIReaderNew& global_reader);
private:
#ifdef LOCALTEST_API
    thread_local static std::unique_ptr<NotificationAPI> api;
    thread_local static std::shared_mutex api_mutex;
#else
    static std::unique_ptr<NotificationAPI> api;
    static std::shared_mutex api_mutex;
#endif
};
}
```

</details>

其中要注意 addListener 时，判断传入的模板类的 OnNotify 函数是否是模板函数。
