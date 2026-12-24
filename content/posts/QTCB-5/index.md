+++
date = '2026-12-21T15:12:00+08:00'
draft = false
title = 'QuantTradingCookbook 5 - LocaltestSDK / RealSDK'
tags = ['QuantTradingCookbook']
+++

# 中高频回测/实盘平台

回测与实盘都是事件驱动，用户需要实现一个策略类，在策略类实现的各种回调函数（行情回调、事件回调）中，计算因子、信号，并调用发单接口、委托查询接口、仓位查询接口等。

通过修改配置来调整平台的行为，例如订阅票池、行情推送和处理逻辑、风控逻辑等。

回测平台尽可能地模拟了实盘交易所的行为, 提供了历史逐笔行情、orderbook 撮合、模拟交易撮合、仓位资金管理等功能，在回测中还可以通过配置调整账户仓位资金、撮合逻辑等。

回调函数、接口函数在不同环境中完全一致，用户实现的回测策略类、主程序、CMake 可以不用任何修改，直接在不同环境编译并使用：
1. 实盘平台与回测平台完全一致
2. 股票平台和期货平台完全一致

# 编译技巧

## 版本与环境控制

1. 高版本 glibc 和 ABI 环境下编译的程序无法在低版本环境中运行，但反过来可以，而 colo 机一般是低版本，因此编译实盘策略程序时需要一个标准环境，可以打包 RealSDK 和其他依赖库至 docker 镜像供用户运行（当然，固定一台低版本虚拟机也是可以的，显然不方便）。
2. 对于动态链接库，只要 SDK 头文件不变，则最终的可执行文件不需要重新编译，替换 so 文件即可。
3. 实盘会对接多种行情接口和交易接口，甚至同一家券商不同交易所的接口也不一样，例如行情有自研的 exanic 行情、nano 行情、UDP 组播行情，柜台有易达，等等。当然，如果不在 colo 机上，还有 CTP 行情和 CTP 柜台，甚至可以从内部的 Kafka 或 websocket 接收行情。对于每一个环境，都需要针对该环境的行情接口和交易接口单独编译 DataAdapter 和 TradeAdapter 的动态库。但是，用户不需要关心具体的接口实现，策略可执行程序应当只需要编译一次即可在不同环境上运行。
4. 利用上述 2 的特性，需要设计接口的头文件使其保持不变，不同的实现编译成不同版本的带后缀的动态库，例如 libDataAdapter.so.CTP.master，表示 EMI (External Market Interface) 用的是 master 版本的 CTP 实现。不带版本的默认动态库（提供给用户的 docker 镜像中的动态库），例如 libDataAdapter.so，编译的是 DUMMY 版本，即所有接口实现为空。最终部署到实际环境中的动态库是具体的实现版本。

## 项目依赖编译技巧

当前仓库中若需要依赖其他仓库有以下两种做法

### Submodule

对于依赖的项目是固定的，且版本也是固定的情况：

添加 git 的 submodule

### ExternalProject

对于依赖的项目不固定，版本也不固定：

在 CMake 中直接拉取 git 上的 sdk（包含头文件、库文件和 cmake install）并 install 到指定位置
```cmake
include(ExternalProject)
function(add_external_project name repo_url tag)
    set(EXTERNAL_PROJECT_DIR ${CMAKE_BINARY_DIR}/external/${name})
    set(EXTERNAL_INSTALL_PREFIX
        "${CMAKE_INSTALL_PREFIX}/temp/emi/${EMI_VARIANT}"
    )

    ExternalProject_Add(
        ${name}
        PREFIX ${EXTERNAL_PROJECT_DIR}
        GIT_REPOSITORY ${repo_url}
        GIT_TAG ${tag}
        UPDATE_COMMAND ""
        CONFIGURE_COMMAND ""
        BUILD_COMMAND ""
        INSTALL_COMMAND ${CMAKE_COMMAND} --install . --prefix "${EXTERNAL_INSTALL_PREFIX}"
        BUILD_IN_SOURCE 1
    )
    ExternalProject_Get_property(${name} SOURCE_DIR)
    message(STATUS
        "${name} install prefix: ${EXTERNAL_INSTALL_PREFIX}"
    )
    # Add include and lib directories for the external project
    include_directories(${SOURCE_DIR}/include)
endfunction()

set(EMI_INSTALL_PREFIX
    "${CMAKE_INSTALL_PREFIX}/temp/emi/${EMI_VARIANT}"
)
add_library(Target ...)
target_link_directories(
    Target 
    BEFORE PUBLIC
    "${EMI_INSTALL_PREFIX}/lib"
    "${EMI_INSTALL_PREFIX}/lib64"
)
add_external_project(EMI ${EMI_GIT_URL} ${EMI_GIT_VERSION})
add_dependencies(Target EMI)
```
要求依赖的项目中写好 cmake install 脚本。如果项目过大，每次编译拉取时间会比较长。
