# DefiPro Go后端功能概要设计文档

## 文档信息
- **项目名称**: DefiPro
- **文档类型**: Go后端功能概要设计
- **文档版本**: v1.0
- **创建日期**: 2026-01-04
- **目标受众**: 后端开发团队、架构师

---

## 1. 设计概述

### 1.1 设计目标
构建一个高性能、高可用、可扩展的微服务架构后端系统，为DefiPro DEX平台提供完整的后端支持，包括用户管理、代币管理、流动性管理、交易管理、区块链数据同步等功能。

### 1.2 核心原则
- **领域驱动设计(DDD)**: 清晰的领域边界和业务逻辑
- **微服务架构**: 服务解耦，独立部署和扩展
- **高可用性**: 服务冗余，故障自动恢复
- **高性能**: 优化数据库查询，使用缓存
- **可观测性**: 完善的日志、监控和追踪
- **安全性**: 认证授权，数据加密

### 1.3 技术选型
- **语言**: Go 1.21+
- **框架**: Gin (HTTP) + gRPC
- **数据库**: MySQL (关系型) + Redis (缓存) + MongoDB (日志)
- **消息队列**: Kafka
- **区块链客户端**: Go-Ethereum (geth)
- **配置管理**: Viper
- **日志**: Zap
- **追踪**: OpenTelemetry + Jaeger
- **监控**: Prometheus + Grafana
- **容器化**: Docker + Kubernetes

---

## 2. 系统架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        前端 (Rust + Tauri)                   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                       API Gateway                            │
│  - 路由转发                                                   │
│  - 认证授权                                                   │
│  - 限流熔断                                                   │
│  - 负载均衡                                                   │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ User Service │  │Token Service │  │Liquidity     │
│              │  │              │  │Service       │
│ - 用户注册   │  │ - 代币信息   │  │ - 流动性池   │
│ - 用户登录   │  │ - 代币价格   │  │ - LP代币     │
│ - 用户资料   │  │ - 代币列表   │  │ - 流动性统计 │
└──────────────┘  └──────────────┘  └──────────────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────────┐  ┌──────────────┐  ┌──────────────┐
│ Transaction     │  │Blockchain    │  │Notification  │
│ Service         │  │Service       │  │Service       │
│                 │  │              │  │              │
│ - 交易记录      │  │ - 区块同步   │  │ - 消息推送   │
│ - 交易查询      │  │ - 事件监听   │  │ - 邮件通知   │
│ - 交易统计      │  │ - 合约调用   │  │ - 站内信     │
└──────────────────┘  └──────────────┘  └──────────────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   MySQL      │  │   Redis      │  │   Kafka      │
│              │  │              │  │              │
│ - 用户数据   │  │ - 缓存       │  │ - 消息队列   │
│ - 代币数据   │  │ - 会话       │  │ - 事件流     │
│ - 交易数据   │  │ - 限流       │  │ - 异步任务   │
└──────────────┘  └──────────────┘  └──────────────┘
```

### 2.2 微服务划分

| 服务名称 | 职责 | 端口 | 数据库 |
|---------|------|------|--------|
| user-service | 用户管理 | 8001 | MySQL |
| token-service | 代币管理 | 8002 | MySQL + Redis |
| liquidity-service | 流动性管理 | 8003 | MySQL + Redis |
| transaction-service | 交易管理 | 8004 | MySQL + MongoDB |
| blockchain-service | 区块链数据同步 | 8005 | MySQL + Redis |
| notification-service | 消息通知 | 8006 | MySQL |
| api-gateway | API网关 | 8080 | - |

### 2.3 服务通信

- **同步通信**: gRPC (服务间)
- **异步通信**: Kafka (事件驱动)
- **外部通信**: HTTP REST (前端)

---

## 3. 核心服务设计

### 3.1 User Service (用户服务)

#### 3.1.1 服务职责
- 用户注册和登录
- 用户资料管理
- 钱包地址绑定
- 用户权限管理
- KYC/AML验证

#### 3.1.2 核心功能模块

**用户认证模块**
- 用户注册 (邮箱/手机号)
- 用户登录 (JWT Token)
- 密码重置
- 钱包签名验证
- 双因素认证(2FA)

**用户资料模块**
- 用户信息查询
- 用户信息更新
- 头像上传
- 个人资料设置

**钱包管理模块**
- 钱包地址绑定
- 钱包地址验证
- 多钱包管理
- 钱包地址切换

**权限管理模块**
- 角色管理
- 权限分配
- 权限验证
- 操作日志

#### 3.1.3 API接口

```
POST   /api/v1/users/register          # 用户注册
POST   /api/v1/users/login             # 用户登录
POST   /api/v1/users/logout            # 用户登出
POST   /api/v1/users/refresh-token     # 刷新Token
GET    /api/v1/users/profile           # 获取用户资料
PUT    /api/v1/users/profile           # 更新用户资料
POST   /api/v1/users/wallet/bind       # 绑定钱包地址
GET    /api/v1/users/wallet/list       # 获取钱包列表
DELETE /api/v1/users/wallet/{id}       # 删除钱包地址
POST   /api/v1/users/password/reset    # 重置密码
POST   /api/v1/users/kyc/submit        # 提交KYC信息
GET    /api/v1/users/kyc/status         # 查询KYC状态
```

#### 3.1.4 数据模型

```go
// User 用户实体
type User struct {
    ID           uint64    `gorm:"primaryKey" json:"id"`
    Email        string    `gorm:"uniqueIndex;size:255" json:"email"`
    Phone        string    `gorm:"size:20" json:"phone"`
    PasswordHash string    `gorm:"size:255" json:"-"`
    Nickname     string    `gorm:"size:100" json:"nickname"`
    Avatar       string    `gorm:"size:500" json:"avatar"`
    Status       int       `gorm:"default:1" json:"status"` // 1:正常 0:禁用
    KYCStatus    int       `gorm:"default:0" json:"kyc_status"` // 0:未认证 1:审核中 2:已认证 3:已拒绝
    CreatedAt    time.Time `json:"created_at"`
    UpdatedAt    time.Time `json:"updated_at"`
}

// Wallet 钱包实体
type Wallet struct {
    ID        uint64    `gorm:"primaryKey" json:"id"`
    UserID    uint64    `gorm:"index" json:"user_id"`
    Address   string    `gorm:"uniqueIndex;size:42" json:"address"`
    ChainID   uint64    `gorm:"index" json:"chain_id"`
    IsPrimary bool      `gorm:"default:false" json:"is_primary"`
    CreatedAt time.Time `json:"created_at"`
}

// KYCRecord KYC记录
type KYCRecord struct {
    ID         uint64    `gorm:"primaryKey" json:"id"`
    UserID     uint64    `gorm:"index" json:"user_id"`
    RealName   string    `gorm:"size:100" json:"real_name"`
    IDNumber   string    `gorm:"size:50" json:"id_number"`
    IDType     string    `gorm:"size:20" json:"id_type"`
    IDFrontURL string    `gorm:"size:500" json:"id_front_url"`
    IDBackURL  string    `gorm:"size:500" json:"id_back_url"`
    Status     int       `gorm:"default:1" json:"status"`
    Remark     string    `gorm:"size:500" json:"remark"`
    CreatedAt  time.Time `json:"created_at"`
    UpdatedAt  time.Time `json:"updated_at"`
}
```

#### 3.1.5 技术实现要点

- 使用bcrypt加密密码
- JWT Token认证
- Redis存储会话
- MySQL存储用户数据
- 支持OAuth 2.0第三方登录

---

### 3.2 Token Service (代币服务)

#### 3.2.1 服务职责
- 代币信息管理
- 代币价格获取
- 代币列表查询
- 代币白名单管理
- 代币汇率转换

#### 3.2.2 核心功能模块

**代币信息模块**
- 代币注册
- 代币信息查询
- 代币信息更新
- 代币列表分页
- 代币搜索

**代币价格模块**
- 实时价格获取
- 历史价格查询
- 价格预警
- 价格计算

**代币白名单模块**
- 白名单管理
- 白名单验证
- 白名单查询

**汇率转换模块**
- 汇率计算
- 多币种转换
- 实时汇率更新

#### 3.2.3 API接口

```
GET    /api/v1/tokens                    # 获取代币列表
GET    /api/v1/tokens/{address}          # 获取代币详情
POST   /api/v1/tokens                    # 注册代币
PUT    /api/v1/tokens/{address}          # 更新代币信息
DELETE /api/v1/tokens/{address}          # 删除代币
GET    /api/v1/tokens/{address}/price    # 获取代币价格
GET    /api/v1/tokens/{address}/history  # 获取历史价格
GET    /api/v1/tokens/search             # 搜索代币
POST   /api/v1/tokens/whitelist          # 添加到白名单
DELETE /api/v1/tokens/whitelist/{address} # 从白名单移除
GET    /api/v1/tokens/whitelist          # 获取白名单
GET    /api/v1/tokens/convert            # 汇率转换
```

#### 3.2.4 数据模型

```go
// Token 代币实体
type Token struct {
    Address      string    `gorm:"primaryKey;size:42" json:"address"`
    ChainID      uint64    `gorm:"index" json:"chain_id"`
    Symbol       string    `gorm:"size:20" json:"symbol"`
    Name         string    `gorm:"size:100" json:"name"`
    Decimals     uint8     `json:"decimals"`
    LogoURL      string    `gorm:"size:500" json:"logo_url"`
    TotalSupply  string    `gorm:"size:100" json:"total_supply"`
    IsWhitelisted bool     `gorm:"default:false" json:"is_whitelisted"`
    Status       int       `gorm:"default:1" json:"status"` // 1:正常 0:禁用
    CreatedAt    time.Time `json:"created_at"`
    UpdatedAt    time.Time `json:"updated_at"`
}

// TokenPrice 代币价格
type TokenPrice struct {
    ID        uint64    `gorm:"primaryKey" json:"id"`
    TokenAddress string `gorm:"index;size:42" json:"token_address"`
    Price     string    `gorm:"size:50" json:"price"`
    Change24h string    `gorm:"size:50" json:"change_24h"`
    Volume24h string    `gorm:"size:50" json:"volume_24h"`
    MarketCap string    `gorm:"size:50" json:"market_cap"`
    Timestamp time.Time `gorm:"index" json:"timestamp"`
}

// TokenPriceHistory 历史价格
type TokenPriceHistory struct {
    ID        uint64    `gorm:"primaryKey" json:"id"`
    TokenAddress string `gorm:"index;size:42" json:"token_address"`
    Price     string    `gorm:"size:50" json:"price"`
    Timestamp time.Time `gorm:"index" json:"timestamp"`
}
```

#### 3.2.5 技术实现要点

- Redis缓存代币信息
- 定时任务更新价格
- 集成第三方价格API (CoinGecko, CoinMarketCap)
- 支持多链代币
- 价格数据实时推送

---

### 3.3 Liquidity Service (流动性服务)

#### 3.3.1 服务职责
- 流动性池管理
- LP代币管理
- 流动性统计
- 流动性奖励计算
- 无常损失计算

#### 3.3.2 核心功能模块

**流动性池模块**
- 流动性池创建
- 流动性池查询
- 流动性池列表
- 流动性池统计

**LP代币模块**
- LP代币余额查询
- LP代币历史记录
- LP代币收益计算

**流动性统计模块**
- TVL统计
- 交易量统计
- 手续费统计
- 收益统计

**无常损失模块**
- 无常损失计算
- 无常损失历史
- 无常损失预警

#### 3.3.3 API接口

```
GET    /api/v1/liquidity/pools               # 获取流动性池列表
GET    /api/v1/liquidity/pools/{address}      # 获取流动性池详情
GET    /api/v1/liquidity/pools/{address}/stats # 获取流动性池统计
GET    /api/v1/liquidity/user/{userId}         # 获取用户流动性
GET    /api/v1/liquidity/user/{userId}/history # 获取用户流动性历史
GET    /api/v1/liquidity/tvl                  # 获取总锁定价值
GET    /api/v1/liquidity/apr                  # 获取年化收益率
GET    /api/v1/liquidity/impermanent-loss      # 计算无常损失
GET    /api/v1/liquidity/rewards              # 获取流动性奖励
```

#### 3.3.4 数据模型

```go
// LiquidityPool 流动性池
type LiquidityPool struct {
    Address      string    `gorm:"primaryKey;size:42" json:"address"`
    Token0       string    `gorm:"index;size:42" json:"token0"`
    Token1       string    `gorm:"index;size:42" json:"token1"`
    Token0Symbol string    `gorm:"size:20" json:"token0_symbol"`
    Token1Symbol string    `gorm:"size:20" json:"token1_symbol"`
    Reserve0     string    `gorm:"size:100" json:"reserve0"`
    Reserve1     string    `gorm:"size:100" json:"reserve1"`
    TotalSupply  string    `gorm:"size:100" json:"total_supply"`
    TVL          string    `gorm:"size:100" json:"tvl"`
    Volume24h    string    `gorm:"size:100" json:"volume_24h"`
    Fee24h       string    `gorm:"size:100" json:"fee_24h"`
    APR          string    `gorm:"size:50" json:"apr"`
    CreatedAt    time.Time `json:"created_at"`
    UpdatedAt    time.Time `json:"updated_at"`
}

// UserLiquidity 用户流动性
type UserLiquidity struct {
    ID           uint64    `gorm:"primaryKey" json:"id"`
    UserID       uint64    `gorm:"index" json:"user_id"`
    PoolAddress  string    `gorm:"index;size:42" json:"pool_address"`
    LPAmount     string    `gorm:"size:100" json:"lp_amount"`
    Token0Amount string    `gorm:"size:100" json:"token0_amount"`
    Token1Amount string    `gorm:"size:100" json:"token1_amount"`
    Share        string    `gorm:"size:50" json:"share"`
    CreatedAt    time.Time `json:"created_at"`
    UpdatedAt    time.Time `json:"updated_at"`
}

// LiquidityHistory 流动性历史
type LiquidityHistory struct {
    ID          uint64    `gorm:"primaryKey" json:"id"`
    UserID      uint64    `gorm:"index" json:"user_id"`
    PoolAddress string    `gorm:"size:42" json:"pool_address"`
    Type        string    `gorm:"size:20" json:"type"` // add/remove
    Amount0     string    `gorm:"size:100" json:"amount0"`
    Amount1     string    `gorm:"size:100" json:"amount1"`
    LPAmount    string    `gorm:"size:100" json:"lp_amount"`
    TxHash      string    `gorm:"size:66" json:"tx_hash"`
    Timestamp   time.Time `gorm:"index" json:"timestamp"`
}
```

#### 3.3.5 技术实现要点

- Redis缓存流动性数据
- 实时计算TVL和APR
- 定时任务更新统计
- 支持多链流动性池
- 流动性数据实时推送

---

### 3.4 Transaction Service (交易服务)

#### 3.4.1 服务职责
- 交易记录管理
- 交易查询
- 交易统计
- 交易分析
- 交易通知

#### 3.4.2 核心功能模块

**交易记录模块**
- 交易记录创建
- 交易记录查询
- 交易记录更新
- 交易历史查询

**交易查询模块**
- 按用户查询
- 按代币查询
- 按时间范围查询
- 按状态查询

**交易统计模块**
- 交易量统计
- 交易次数统计
- 交易手续费统计
- 用户交易统计

**交易分析模块**
- 交易趋势分析
- 用户行为分析
- 热门代币分析
- 流动性池分析

#### 3.4.3 API接口

```
GET    /api/v1/transactions               # 获取交易列表
GET    /api/v1/transactions/{id}          # 获取交易详情
GET    /api/v1/transactions/user/{userId} # 获取用户交易
GET    /api/v1/transactions/pool/{address} # 获取流动性池交易
GET    /api/v1/transactions/stats         # 获取交易统计
GET    /api/v1/transactions/trend          # 获取交易趋势
GET    /api/v1/transactions/top-tokens     # 获取热门代币
GET    /api/v1/transactions/top-pools      # 获取热门流动性池
```

#### 3.4.4 数据模型

```go
// Transaction 交易记录
type Transaction struct {
    ID          uint64    `gorm:"primaryKey" json:"id"`
    TxHash      string    `gorm:"uniqueIndex;size:66" json:"tx_hash"`
    UserID      uint64    `gorm:"index" json:"user_id"`
    Type        string    `gorm:"size:20;index" json:"type"` // swap/add_liquidity/remove_liquidity
    PoolAddress string    `gorm:"index;size:42" json:"pool_address"`
    TokenIn     string    `gorm:"size:42" json:"token_in"`
    TokenOut    string    `gorm:"size:42" json:"token_out"`
    AmountIn    string    `gorm:"size:100" json:"amount_in"`
    AmountOut   string    `gorm:"size:100" json:"amount_out"`
    Price       string    `gorm:"size:50" json:"price"`
    GasUsed     string    `gorm:"size:50" json:"gas_used"`
    GasPrice    string    `gorm:"size:50" json:"gas_price"`
    Status      int       `gorm:"default:0;index" json:"status"` // 0:pending 1:success 2:failed
    Timestamp   time.Time `gorm:"index" json:"timestamp"`
    CreatedAt   time.Time `json:"created_at"`
}

// TransactionStats 交易统计
type TransactionStats struct {
    ID          uint64    `gorm:"primaryKey" json:"id"`
    Date        time.Time `gorm:"index" json:"date"`
    TotalVolume string    `gorm:"size:100" json:"total_volume"`
    TotalTx     uint64    `json:"total_tx"`
    TotalFee    string    `gorm:"size:100" json:"total_fee"`
    UniqueUsers uint64    `json:"unique_users"`
}

// TransactionTrend 交易趋势
type TransactionTrend struct {
    Timestamp   time.Time `json:"timestamp"`
    Volume      string    `json:"volume"`
    TxCount     uint64    `json:"tx_count"`
    UniqueUsers uint64    `json:"unique_users"`
}
```

#### 3.4.5 技术实现要点

- MongoDB存储交易日志
- MySQL存储交易统计
- Redis缓存热门数据
- 实时推送交易更新
- 支持复杂查询和聚合

---

### 3.5 Blockchain Service (区块链服务)

#### 3.5.1 服务职责
- 区块数据同步
- 事件监听
- 合约调用
- 链上数据查询
- 跨链支持

#### 3.5.2 核心功能模块

**区块同步模块**
- 区块数据同步
- 区块数据存储
- 同步状态监控
- 同步失败重试

**事件监听模块**
- 合约事件监听
- 事件解析
- 事件存储
- 事件推送

**合约调用模块**
- 合约方法调用
- 合约状态查询
- 合约部署
- 合约升级

**链上查询模块**
- 账户余额查询
- 交易查询
- 区块查询
- 日志查询

#### 3.5.3 API接口

```
GET    /api/v1/blockchain/blocks           # 获取区块列表
GET    /api/v1/blockchain/blocks/{number}   # 获取区块详情
GET    /api/v1/blockchain/transactions/{hash} # 获取交易详情
GET    /api/v1/blockchain/balance/{address} # 获取账户余额
GET    /api/v1/blockchain/sync/status      # 获取同步状态
POST   /api/v1/blockchain/sync/start        # 开始同步
POST   /api/v1/blockchain/sync/stop         # 停止同步
GET    /api/v1/blockchain/events            # 获取事件列表
GET    /api/v1/blockchain/chains            # 获取支持的链
```

#### 3.5.4 数据模型

```go
// Block 区块数据
type Block struct {
    Number       uint64    `gorm:"primaryKey" json:"number"`
    Hash         string    `gorm:"uniqueIndex;size:66" json:"hash"`
    ParentHash   string    `gorm:"size:66" json:"parent_hash"`
    Timestamp    time.Time `json:"timestamp"`
    Transactions uint64    `json:"transactions"`
    GasUsed      string    `gorm:"size:50" json:"gas_used"`
    GasLimit     string    `gorm:"size:50" json:"gas_limit"`
    CreatedAt    time.Time `json:"created_at"`
}

// BlockchainEvent 区块链事件
type BlockchainEvent struct {
    ID          uint64    `gorm:"primaryKey" json:"id"`
    BlockNumber uint64    `gorm:"index" json:"block_number"`
    TxHash      string    `gorm:"index;size:66" json:"tx_hash"`
    Contract    string    `gorm:"index;size:42" json:"contract"`
    EventName   string    `gorm:"size:100" json:"event_name"`
    Data        string    `gorm:"type:json" json:"data"`
    Processed   bool      `gorm:"default:false;index" json:"processed"`
    Timestamp   time.Time `gorm:"index" json:"timestamp"`
    CreatedAt   time.Time `json:"created_at"`
}

// SyncStatus 同步状态
type SyncStatus struct {
    ID          uint64    `gorm:"primaryKey" json:"id"`
    ChainID     uint64    `gorm:"index" json:"chain_id"`
    LatestBlock uint64    `json:"latest_block"`
    SyncedBlock uint64    `json:"synced_block"`
    Status      string    `gorm:"size:20" json:"status"` // syncing/synced/error
    Error       string    `gorm:"size:500" json:"error"`
    UpdatedAt   time.Time `json:"updated_at"`
}
```

#### 3.5.5 技术实现要点

- 使用geth客户端连接区块链
- 定时任务同步区块
- WebSocket监听实时事件
- 支持多链(Ethereum, Polygon, BSC)
- 事件处理失败重试机制

---

### 3.6 Notification Service (通知服务)

#### 3.6.1 服务职责
- 消息推送
- 邮件通知
- 站内信
- 通知设置
- 通知历史

#### 3.6.2 核心功能模块

**消息推送模块**
- 推送通知
- 推送历史
- 推送统计

**邮件通知模块**
- 邮件发送
- 邮件模板
- 邮件历史

**站内信模块**
- 站内信发送
- 站内信查询
- 站内信标记

**通知设置模块**
- 通知偏好设置
- 通知渠道管理
- 通知频率控制

#### 3.6.3 API接口

```
POST   /api/v1/notifications/push         # 发送推送通知
POST   /api/v1/notifications/email         # 发送邮件
GET    /api/v1/notifications               # 获取通知列表
GET    /api/v1/notifications/{id}          # 获取通知详情
PUT    /api/v1/notifications/{id}/read     # 标记为已读
GET    /api/v1/notifications/settings     # 获取通知设置
PUT    /api/v1/notifications/settings     # 更新通知设置
```

#### 3.6.4 数据模型

```go
// Notification 通知
type Notification struct {
    ID        uint64    `gorm:"primaryKey" json:"id"`
    UserID    uint64    `gorm:"index" json:"user_id"`
    Type      string    `gorm:"size:20;index" json:"type"` // push/email/inbox
    Title     string    `gorm:"size:200" json:"title"`
    Content   string    `gorm:"type:text" json:"content"`
    IsRead    bool      `gorm:"default:false" json:"is_read"`
    CreatedAt time.Time `json:"created_at"`
}

// NotificationSettings 通知设置
type NotificationSettings struct {
    ID                uint64 `gorm:"primaryKey" json:"id"`
    UserID            uint64 `gorm:"uniqueIndex" json:"user_id"`
    PushEnabled       bool   `gorm:"default:true" json:"push_enabled"`
    EmailEnabled      bool   `gorm:"default:true" json:"email_enabled"`
    InboxEnabled      bool   `gorm:"default:true" json:"inbox_enabled"`
    TransactionNotify bool   `gorm:"default:true" json:"transaction_notify"`
    PriceAlertNotify bool   `gorm:"default:true" json:"price_alert_notify"`
    SystemNotify      bool   `gorm:"default:true" json:"system_notify"`
}
```

#### 3.6.5 技术实现要点

- 集成Firebase Cloud Messaging
- 使用SMTP发送邮件
- 支持邮件模板
- 通知队列异步处理
- 支持批量发送

---

### 3.7 API Gateway (API网关)

#### 3.7.1 网关职责
- 路由转发
- 认证授权
- 限流熔断
- 负载均衡
- 请求日志

#### 3.7.2 核心功能模块

**路由模块**
- 路由规则配置
- 路由转发
- 路由重写

**认证模块**
- JWT验证
- OAuth 2.0
- API Key验证

**限流模块**
- IP限流
- 用户限流
- 接口限流

**熔断模块**
- 熔断规则配置
- 熔断状态监控
- 自动恢复

**日志模块**
- 请求日志记录
- 响应日志记录
- 错误日志记录

#### 3.7.3 技术实现要点

- 使用Gin框架
- 集成gRPC客户端
- 使用Redis限流
- 使用Prometheus监控
- 支持动态路由配置

---

## 4. 数据库设计

### 4.1 MySQL数据库

#### 4.1.1 user-service数据库

```sql
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20),
    password_hash VARCHAR(255) NOT NULL,
    nickname VARCHAR(100),
    avatar VARCHAR(500),
    status TINYINT DEFAULT 1,
    kyc_status TINYINT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE wallets (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    address VARCHAR(42) UNIQUE NOT NULL,
    chain_id BIGINT UNSIGNED NOT NULL,
    is_primary BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_chain_id (chain_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE kyc_records (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    real_name VARCHAR(100),
    id_number VARCHAR(50),
    id_type VARCHAR(20),
    id_front_url VARCHAR(500),
    id_back_url VARCHAR(500),
    status TINYINT DEFAULT 1,
    remark VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### 4.1.2 token-service数据库

```sql
CREATE TABLE tokens (
    address VARCHAR(42) PRIMARY KEY,
    chain_id BIGINT UNSIGNED NOT NULL,
    symbol VARCHAR(20) NOT NULL,
    name VARCHAR(100) NOT NULL,
    decimals TINYINT NOT NULL,
    logo_url VARCHAR(500),
    total_supply VARCHAR(100),
    is_whitelisted BOOLEAN DEFAULT FALSE,
    status TINYINT DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_chain_id (chain_id),
    INDEX idx_symbol (symbol)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE token_prices (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    token_address VARCHAR(42) NOT NULL,
    price VARCHAR(50) NOT NULL,
    change_24h VARCHAR(50),
    volume_24h VARCHAR(50),
    market_cap VARCHAR(50),
    timestamp TIMESTAMP NOT NULL,
    INDEX idx_token_address (token_address),
    INDEX idx_timestamp (timestamp)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE token_price_history (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    token_address VARCHAR(42) NOT NULL,
    price VARCHAR(50) NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    INDEX idx_token_address (token_address),
    INDEX idx_timestamp (timestamp)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### 4.1.3 liquidity-service数据库

```sql
CREATE TABLE liquidity_pools (
    address VARCHAR(42) PRIMARY KEY,
    token0 VARCHAR(42) NOT NULL,
    token1 VARCHAR(42) NOT NULL,
    token0_symbol VARCHAR(20) NOT NULL,
    token1_symbol VARCHAR(20) NOT NULL,
    reserve0 VARCHAR(100) NOT NULL,
    reserve1 VARCHAR(100) NOT NULL,
    total_supply VARCHAR(100) NOT NULL,
    tvl VARCHAR(100),
    volume_24h VARCHAR(100),
    fee_24h VARCHAR(100),
    apr VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_token0 (token0),
    INDEX idx_token1 (token1)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE user_liquidity (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    pool_address VARCHAR(42) NOT NULL,
    lp_amount VARCHAR(100) NOT NULL,
    token0_amount VARCHAR(100) NOT NULL,
    token1_amount VARCHAR(100) NOT NULL,
    share VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_pool_address (pool_address)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE liquidity_history (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    pool_address VARCHAR(42) NOT NULL,
    type VARCHAR(20) NOT NULL,
    amount0 VARCHAR(100) NOT NULL,
    amount1 VARCHAR(100) NOT NULL,
    lp_amount VARCHAR(100) NOT NULL,
    tx_hash VARCHAR(66),
    timestamp TIMESTAMP NOT NULL,
    INDEX idx_user_id (user_id),
    INDEX idx_timestamp (timestamp)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### 4.1.4 transaction-service数据库

```sql
CREATE TABLE transactions (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    tx_hash VARCHAR(66) UNIQUE NOT NULL,
    user_id BIGINT UNSIGNED,
    type VARCHAR(20) NOT NULL,
    pool_address VARCHAR(42),
    token_in VARCHAR(42),
    token_out VARCHAR(42),
    amount_in VARCHAR(100),
    amount_out VARCHAR(100),
    price VARCHAR(50),
    gas_used VARCHAR(50),
    gas_price VARCHAR(50),
    status TINYINT DEFAULT 0,
    timestamp TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_tx_hash (tx_hash),
    INDEX idx_user_id (user_id),
    INDEX idx_type (type),
    INDEX idx_status (status),
    INDEX idx_timestamp (timestamp)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE transaction_stats (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    date DATE NOT NULL,
    total_volume VARCHAR(100) NOT NULL,
    total_tx BIGINT UNSIGNED NOT NULL,
    total_fee VARCHAR(100) NOT NULL,
    unique_users BIGINT UNSIGNED NOT NULL,
    INDEX idx_date (date)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### 4.1.5 blockchain-service数据库

```sql
CREATE TABLE blocks (
    number BIGINT UNSIGNED PRIMARY KEY,
    hash VARCHAR(66) UNIQUE NOT NULL,
    parent_hash VARCHAR(66),
    timestamp TIMESTAMP NOT NULL,
    transactions BIGINT UNSIGNED NOT NULL,
    gas_used VARCHAR(50),
    gas_limit VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE blockchain_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    block_number BIGINT UNSIGNED NOT NULL,
    tx_hash VARCHAR(66) NOT NULL,
    contract VARCHAR(42) NOT NULL,
    event_name VARCHAR(100) NOT NULL,
    data JSON NOT NULL,
    processed BOOLEAN DEFAULT FALSE,
    timestamp TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_block_number (block_number),
    INDEX idx_tx_hash (tx_hash),
    INDEX idx_contract (contract),
    INDEX idx_processed (processed),
    INDEX idx_timestamp (timestamp)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE sync_status (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    chain_id BIGINT UNSIGNED NOT NULL,
    latest_block BIGINT UNSIGNED NOT NULL,
    synced_block BIGINT UNSIGNED NOT NULL,
    status VARCHAR(20) NOT NULL,
    error VARCHAR(500),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_chain_id (chain_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### 4.1.6 notification-service数据库

```sql
CREATE TABLE notifications (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    type VARCHAR(20) NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_type (type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE notification_settings (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED UNIQUE NOT NULL,
    push_enabled BOOLEAN DEFAULT TRUE,
    email_enabled BOOLEAN DEFAULT TRUE,
    inbox_enabled BOOLEAN DEFAULT TRUE,
    transaction_notify BOOLEAN DEFAULT TRUE,
    price_alert_notify BOOLEAN DEFAULT TRUE,
    system_notify BOOLEAN DEFAULT TRUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 4.2 Redis缓存设计

#### 4.2.1 缓存键设计

```
# 用户相关
user:{user_id}                    # 用户信息
user:email:{email}                # 邮箱到用户ID映射
user:wallet:{address}             # 钱包到用户ID映射
user:session:{token}              # 用户会话

# 代币相关
token:{address}                   # 代币信息
token:price:{address}             # 代币价格
token:whitelist                   # 白名单列表
token:popular                     # 热门代币列表

# 流动性相关
pool:{address}                    # 流动性池信息
pool:user:{user_id}               # 用户流动性
pool:tvl                          # 总锁定价值
pool:apr:{address}                # 年化收益率

# 交易相关
transaction:{tx_hash}             # 交易信息
transaction:stats                 # 交易统计
transaction:popular                # 热门交易

# 限流相关
rate:limit:{ip}:{endpoint}        # IP限流
rate:limit:{user_id}:{endpoint}   # 用户限流
```

#### 4.2.2 缓存策略

- **读多写少**: 长期缓存，定期刷新
- **读写均衡**: 中等缓存时间，写时更新
- **写多读少**: 短期缓存，写时失效

---

## 5. 消息队列设计

### 5.1 Kafka主题设计

```
# 区块链事件
blockchain.events                 # 区块链事件
blockchain.blocks                 # 区块数据

# 交易事件
transaction.created               # 交易创建
transaction.updated               # 交易更新
transaction.completed             # 交易完成

# 流动性事件
liquidity.added                   # 流动性添加
liquidity.removed                 # 流动性移除
liquidity.updated                 # 流动性更新

# 通知事件
notification.push                 # 推送通知
notification.email                # 邮件通知
notification.inbox                # 站内信

# 价格事件
price.updated                     # 价格更新
price.alert                       # 价格预警
```

### 5.2 消息格式

```json
{
    "event_type": "transaction.created",
    "data": {
        "tx_hash": "0x...",
        "user_id": 123,
        "type": "swap",
        "amount_in": "1000000000000000000",
        "amount_out": "500000000000000000",
        "timestamp": "2026-01-04T12:00:00Z"
    },
    "timestamp": "2026-01-04T12:00:00Z"
}
```

---

## 6. API设计规范

### 6.1 RESTful API规范

#### 6.1.1 URL设计

```
# 资源命名使用复数名词
GET    /api/v1/tokens              # 获取代币列表
GET    /api/v1/tokens/{address}    # 获取代币详情
POST   /api/v1/tokens              # 创建代币
PUT    /api/v1/tokens/{address}    # 更新代币
DELETE /api/v1/tokens/{address}    # 删除代币

# 嵌套资源
GET    /api/v1/users/{id}/wallets  # 获取用户的钱包列表
POST   /api/v1/users/{id}/wallets  # 创建用户钱包

# 查询参数
GET    /api/v1/tokens?page=1&size=10&sort=symbol
GET    /api/v1/transactions?user_id=123&status=1
```

#### 6.1.2 HTTP方法

- `GET`: 查询资源
- `POST`: 创建资源
- `PUT`: 更新整个资源
- `PATCH`: 部分更新资源
- `DELETE`: 删除资源

#### 6.1.3 状态码

- `200 OK`: 请求成功
- `201 Created`: 资源创建成功
- `204 No Content`: 请求成功，无返回内容
- `400 Bad Request`: 请求参数错误
- `401 Unauthorized`: 未认证
- `403 Forbidden`: 无权限
- `404 Not Found`: 资源不存在
- `429 Too Many Requests`: 请求过于频繁
- `500 Internal Server Error`: 服务器错误

#### 6.1.4 响应格式

```json
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "name": "Bitcoin",
        "symbol": "BTC"
    },
    "timestamp": "2026-01-04T12:00:00Z"
}
```

#### 6.1.5 错误响应

```json
{
    "code": 40001,
    "message": "Invalid parameter",
    "details": {
        "field": "email",
        "error": "Invalid email format"
    },
    "timestamp": "2026-01-04T12:00:00Z"
}
```

### 6.2 gRPC API规范

#### 6.2.1 服务定义

```protobuf
syntax = "proto3";

package defipro.token.v1;

service TokenService {
    rpc GetToken(GetTokenRequest) returns (GetTokenResponse);
    rpc ListTokens(ListTokensRequest) returns (ListTokensResponse);
    rpc CreateToken(CreateTokenRequest) returns (CreateTokenResponse);
    rpc UpdateToken(UpdateTokenRequest) returns (UpdateTokenResponse);
    rpc DeleteToken(DeleteTokenRequest) returns (DeleteTokenResponse);
}

message GetTokenRequest {
    string address = 1;
}

message GetTokenResponse {
    Token token = 1;
}

message Token {
    string address = 1;
    uint64 chain_id = 2;
    string symbol = 3;
    string name = 4;
    uint32 decimals = 5;
    string logo_url = 6;
    string total_supply = 7;
    bool is_whitelisted = 8;
}
```

---

## 7. 安全设计

### 7.1 认证授权

#### 7.1.1 JWT认证

```go
// JWT Claims
type Claims struct {
    UserID   uint64 `json:"user_id"`
    Email    string `json:"email"`
    Role     string `json:"role"`
    jwt.RegisteredClaims
}

// 生成Token
func GenerateToken(userID uint64, email string, role string) (string, error) {
    claims := Claims{
        UserID: userID,
        Email:  email,
        Role:   role,
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(24 * time.Hour)),
            IssuedAt:  jwt.NewNumericDate(time.Now()),
            Issuer:    "defipro",
        },
    }
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    return token.SignedString([]byte(config.JWTSecret))
}
```

#### 7.1.2 权限控制

```go
// 角色定义
const (
    RoleAdmin  = "admin"
    RoleUser   = "user"
    RoleGuest  = "guest"
)

// 权限检查中间件
func AuthMiddleware(requiredRole string) gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("Authorization")
        claims, err := ValidateToken(token)
        if err != nil {
            c.JSON(401, gin.H{"error": "Unauthorized"})
            c.Abort()
            return
        }
        
        if !HasRole(claims.Role, requiredRole) {
            c.JSON(403, gin.H{"error": "Forbidden"})
            c.Abort()
            return
        }
        
        c.Set("user_id", claims.UserID)
        c.Next()
    }
}
```

### 7.2 数据加密

```go
// 密码加密
func HashPassword(password string) (string, error) {
    bytes, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
    return string(bytes), err
}

// 密码验证
func CheckPassword(password, hash string) bool {
    err := bcrypt.CompareHashAndPassword([]byte(hash), []byte(password))
    return err == nil
}

// 数据加密
func EncryptData(data string, key string) (string, error) {
    block, err := aes.NewCipher([]byte(key))
    if err != nil {
        return "", err
    }
    // ... 加密逻辑
    return encrypted, nil
}
```

### 7.3 限流保护

```go
// 限流中间件
func RateLimitMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        key := fmt.Sprintf("rate:limit:%s:%s", c.ClientIP(), c.Request.URL.Path)
        count, err := redis.Incr(key)
        if err != nil {
            c.JSON(500, gin.H{"error": "Internal server error"})
            c.Abort()
            return
        }
        
        if count == 1 {
            redis.Expire(key, time.Minute)
        }
        
        if count > 100 { // 每分钟100次
            c.JSON(429, gin.H{"error": "Too many requests"})
            c.Abort()
            return
        }
        
        c.Next()
    }
}
```

---

## 8. 监控和日志

### 8.1 日志设计

```go
// 使用Zap日志库
import "go.uber.org/zap"

var logger *zap.Logger

func InitLogger() {
    logger, _ = zap.NewProduction()
}

func LogRequest(c *gin.Context) {
    logger.Info("request",
        zap.String("method", c.Request.Method),
        zap.String("path", c.Request.URL.Path),
        zap.String("ip", c.ClientIP()),
        zap.Int("status", c.Writer.Status()),
    )
}
```

### 8.2 监控指标

```go
// 使用Prometheus监控
import "github.com/prometheus/client_golang/prometheus"

var (
    httpRequestsTotal = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total number of HTTP requests",
        },
        []string{"method", "path", "status"},
    )
    
    httpRequestDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name: "http_request_duration_seconds",
            Help: "HTTP request duration in seconds",
        },
        []string{"method", "path"},
    )
)
```

### 8.3 分布式追踪

```go
// 使用OpenTelemetry
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/trace"
)

func TracedHandler(c *gin.Context) {
    tracer := otel.Tracer("defipro")
    ctx, span := tracer.Start(c.Request.Context(), "handler")
    defer span.End()
    
    // 业务逻辑
    c.Next()
}
```

---

## 9. 部署架构

### 9.1 Docker部署

```dockerfile
# Dockerfile示例
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o main ./cmd/server

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/main .
EXPOSE 8080
CMD ["./main"]
```

### 9.2 Docker Compose

```yaml
version: '3.8'

services:
  user-service:
    build: ./user-service
    ports:
      - "8001:8001"
    depends_on:
      - mysql
      - redis
    environment:
      - DB_HOST=mysql
      - REDIS_HOST=redis

  token-service:
    build: ./token-service
    ports:
      - "8002:8002"
    depends_on:
      - mysql
      - redis

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
    volumes:
      - mysql-data:/var/lib/mysql

  redis:
    image: redis:7-alpine
    volumes:
      - redis-data:/data

volumes:
  mysql-data:
  redis-data:
```

### 9.3 Kubernetes部署

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: defipro/user-service:latest
        ports:
        - containerPort: 8001
        env:
        - name: DB_HOST
          value: "mysql-service"
        - name: REDIS_HOST
          value: "redis-service"
---
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service
  ports:
  - port: 8001
    targetPort: 8001
  type: ClusterIP
```

---

## 10. 阶段性开发计划

### 第一阶段: 核心服务(MVP)
- User Service
- Token Service
- Liquidity Service
- API Gateway

**时间**: 4周

**交付物**:
- 完整的服务代码
- API接口文档
- 数据库设计文档
- 部署文档

### 第二阶段: 交易和区块链服务
- Transaction Service
- Blockchain Service
- 事件监听和处理

**时间**: 3周

**交付物**:
- 交易管理功能
- 区块链数据同步
- 事件处理系统

### 第三阶段: 通知和优化
- Notification Service
- 性能优化
- 监控和日志完善

**时间**: 2周

**交付物**:
- 通知系统
- 性能优化报告
- 监控系统

---

## 11. 风险评估

### 11.1 技术风险
- 微服务复杂度高
- 服务间通信延迟
- 数据一致性难以保证
- 区块链数据同步延迟

### 11.2 运维风险
- 服务部署复杂
- 故障排查困难
- 监控告警不及时

### 11.3 缓解措施
- 使用成熟的微服务框架
- 实现服务降级和熔断
- 完善的监控和日志
- 定期进行压力测试

---

## 12. 附录

### 12.1 术语表
- **DDD**: Domain-Driven Design, 领域驱动设计
- **gRPC**: Google Remote Procedure Call, 远程过程调用框架
- **JWT**: JSON Web Token, JSON网络令牌
- **KYC**: Know Your Customer, 了解你的客户
- **AML**: Anti-Money Laundering, 反洗钱
- **TVL**: Total Value Locked, 总锁定价值
- **APR**: Annual Percentage Rate, 年化收益率

### 12.2 参考资料
- Go官方文档: https://go.dev/doc/
- Gin框架文档: https://gin-gonic.com/docs/
- gRPC文档: https://grpc.io/docs/
- DDD参考: https://martinfowler.com/tags/domain%20driven%20design.html
- 微服务架构: https://microservices.io/

---

**文档结束**
