# DefiPro Go后端功能详细设计文档

## 文档信息
- **项目名称**: DefiPro
- **文档类型**: Go后端功能详细设计
- **文档版本**: v1.0
- **创建日期**: 2026-01-04
- **目标受众**: 后端开发团队、架构师

---

## 1. 系统架构详细设计

### 1.1 整体架构

采用微服务架构,基于领域驱动设计(DDD)原则,将系统划分为多个独立的服务。

```
┌─────────────────────────────────────────────────────────────┐
│                        前端 (Rust + Tauri)                   │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTPS/WSS
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                       API Gateway                            │
│  - 路由转发 (Gin)                                            │
│  - 认证授权 (JWT)                                           │
│  - 限流熔断 (Sentinel)                                      │
│  - 负载均衡 (Round Robin)                                   │
│  - 请求日志 (Zap)                                           │
└────────────────────────┬────────────────────────────────────┘
                         │ gRPC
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
                         │ gRPC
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

### 1.2 项目结构

```
defipro-backend/
├── cmd/                          # 应用入口
│   ├── api-gateway/
│   │   └── main.go
│   ├── user-service/
│   │   └── main.go
│   ├── token-service/
│   │   └── main.go
│   ├── liquidity-service/
│   │   └── main.go
│   ├── transaction-service/
│   │   └── main.go
│   ├── blockchain-service/
│   │   └── main.go
│   └── notification-service/
│       └── main.go
├── internal/                     # 私有应用代码
│   ├── api-gateway/
│   │   ├── api/                  # HTTP handlers
│   │   ├── middleware/           # 中间件
│   │   └── config/               # 配置
│   ├── user-service/
│   │   ├── api/                  # HTTP handlers
│   │   ├── application/          # 应用服务
│   │   ├── domain/               # 领域层
│   │   │   ├── entity/           # 实体
│   │   │   ├── repository/       # 仓储接口
│   │   │   └── service/          # 领域服务
│   │   └── infrastructure/       # 基础设施
│   │       ├── persistence/      # 数据访问
│   │       ├── cache/            # 缓存
│   │       └── messaging/        # 消息队列
│   ├── token-service/
│   │   └── ...
│   ├── liquidity-service/
│   │   └── ...
│   ├── transaction-service/
│   │   └── ...
│   ├── blockchain-service/
│   │   └── ...
│   └── notification-service/
│       └── ...
├── pkg/                          # 公共库
│   ├── common/                   # 通用工具
│   ├── logger/                   # 日志
│   ├── config/                   # 配置
│   ├── middleware/               # 公共中间件
│   ├── grpc/                     # gRPC工具
│   ├── database/                 # 数据库工具
│   ├── cache/                    # 缓存工具
│   ├── messaging/                # 消息队列工具
│   └── blockchain/               # 区块链工具
├── proto/                        # Protocol Buffers定义
│   ├── user.proto
│   ├── token.proto
│   ├── liquidity.proto
│   ├── transaction.proto
│   ├── blockchain.proto
│   └── notification.proto
├── config/                       # 配置文件
│   ├── dev.yaml
│   ├── staging.yaml
│   └── prod.yaml
├── scripts/                      # 脚本
│   ├── build.sh
│   ├── deploy.sh
│   └── migrate.sh
├── deployments/                  # 部署配置
│   ├── docker/
│   │   ├── Dockerfile
│   │   └── docker-compose.yml
│   └── kubernetes/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── ingress.yaml
├── go.mod
├── go.sum
└── README.md
```

---

## 2. User Service 详细设计

### 2.1 领域层设计

#### 2.1.1 实体设计

```go
package entity

import (
    "time"
)

// User 用户实体
type User struct {
    ID           uint64
    Email        string
    Phone        string
    PasswordHash string
    Nickname     string
    Avatar       string
    Status       UserStatus
    KYCStatus    KYCStatus
    CreatedAt    time.Time
    UpdatedAt    time.Time
}

// UserStatus 用户状态
type UserStatus int

const (
    UserStatusInactive UserStatus = 0
    UserStatusActive   UserStatus = 1
    UserStatusBanned   UserStatus = 2
)

// KYCStatus KYC状态
type KYCStatus int

const (
    KYCStatusNotSubmitted KYCStatus = 0
    KYCStatusPending      KYCStatus = 1
    KYCStatusApproved     KYCStatus = 2
    KYCStatusRejected     KYCStatus = 3
)

// Wallet 钱包实体
type Wallet struct {
    ID        uint64
    UserID    uint64
    Address   string
    ChainID   uint64
    IsPrimary bool
    CreatedAt time.Time
}

// KYCRecord KYC记录实体
type KYCRecord struct {
    ID         uint64
    UserID     uint64
    RealName   string
    IDNumber   string
    IDType     string
    IDFrontURL string
    IDBackURL  string
    Status     KYCStatus
    Remark     string
    CreatedAt  time.Time
    UpdatedAt  time.Time
}

// Session 会话实体
type Session struct {
    ID        string
    UserID    uint64
    Token     string
    ExpiresAt time.Time
    CreatedAt time.Time
}
```

#### 2.1.2 仓储接口设计

```go
package repository

import (
    "context"
    "defipro-backend/internal/user-service/domain/entity"
)

// UserRepository 用户仓储接口
type UserRepository interface {
    // Create 创建用户
    Create(ctx context.Context, user *entity.User) error
    
    // FindByID 根据ID查找用户
    FindByID(ctx context.Context, id uint64) (*entity.User, error)
    
    // FindByEmail 根据邮箱查找用户
    FindByEmail(ctx context.Context, email string) (*entity.User, error)
    
    // FindByPhone 根据手机号查找用户
    FindByPhone(ctx context.Context, phone string) (*entity.User, error)
    
    // Update 更新用户
    Update(ctx context.Context, user *entity.User) error
    
    // Delete 删除用户
    Delete(ctx context.Context, id uint64) error
    
    // List 分页查询用户列表
    List(ctx context.Context, page, pageSize int) ([]*entity.User, int64, error)
}

// WalletRepository 钱包仓储接口
type WalletRepository interface {
    // Create 创建钱包
    Create(ctx context.Context, wallet *entity.Wallet) error
    
    // FindByID 根据ID查找钱包
    FindByID(ctx context.Context, id uint64) (*entity.Wallet, error)
    
    // FindByAddress 根据地址查找钱包
    FindByAddress(ctx context.Context, address string) (*entity.Wallet, error)
    
    // FindByUserID 根据用户ID查找钱包列表
    FindByUserID(ctx context.Context, userID uint64) ([]*entity.Wallet, error)
    
    // FindPrimaryByUserID 查找用户的主钱包
    FindPrimaryByUserID(ctx context.Context, userID uint64) (*entity.Wallet, error)
    
    // Update 更新钱包
    Update(ctx context.Context, wallet *entity.Wallet) error
    
    // Delete 删除钱包
    Delete(ctx context.Context, id uint64) error
    
    // SetPrimary 设置主钱包
    SetPrimary(ctx context.Context, userID uint64, walletID uint64) error
}

// KYCRepository KYC仓储接口
type KYCRepository interface {
    // Create 创建KYC记录
    Create(ctx context.Context, record *entity.KYCRecord) error
    
    // FindByID 根据ID查找KYC记录
    FindByID(ctx context.Context, id uint64) (*entity.KYCRecord, error)
    
    // FindByUserID 根据用户ID查找KYC记录
    FindByUserID(ctx context.Context, userID uint64) (*entity.KYCRecord, error)
    
    // Update 更新KYC记录
    Update(ctx context.Context, record *entity.KYCRecord) error
    
    // ListPending 查询待审核的KYC列表
    ListPending(ctx context.Context, page, pageSize int) ([]*entity.KYCRecord, int64, error)
}

// SessionRepository 会话仓储接口
type SessionRepository interface {
    // Create 创建会话
    Create(ctx context.Context, session *entity.Session) error
    
    // FindByToken 根据Token查找会话
    FindByToken(ctx context.Context, token string) (*entity.Session, error)
    
    // FindByUserID 根据用户ID查找会话列表
    FindByUserID(ctx context.Context, userID uint64) ([]*entity.Session, error)
    
    // Delete 删除会话
    Delete(ctx context.Context, id string) error
    
    // DeleteByUserID 删除用户的所有会话
    DeleteByUserID(ctx context.Context, userID uint64) error
    
    // DeleteExpired 删除过期会话
    DeleteExpired(ctx context.Context) error
}
```

#### 2.1.3 领域服务设计

```go
package service

import (
    "context"
    "errors"
    "defipro-backend/internal/user-service/domain/entity"
    "defipro-backend/internal/user-service/domain/repository"
    "golang.org/x/crypto/bcrypt"
)

var (
    ErrUserNotFound      = errors.New("user not found")
    ErrUserExists        = errors.New("user already exists")
    ErrInvalidPassword   = errors.New("invalid password")
    ErrInvalidCredentials = errors.New("invalid credentials")
)

// UserDomainService 用户领域服务
type UserDomainService struct {
    userRepo repository.UserRepository
}

// NewUserDomainService 创建用户领域服务
func NewUserDomainService(userRepo repository.UserRepository) *UserDomainService {
    return &UserDomainService{
        userRepo: userRepo,
    }
}

// Register 注册用户
func (s *UserDomainService) Register(ctx context.Context, email, password string) (*entity.User, error) {
    // 检查用户是否已存在
    existingUser, err := s.userRepo.FindByEmail(ctx, email)
    if err == nil && existingUser != nil {
        return nil, ErrUserExists
    }
    
    // 加密密码
    passwordHash, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
    if err != nil {
        return nil, err
    }
    
    // 创建用户
    user := &entity.User{
        Email:        email,
        PasswordHash: string(passwordHash),
        Status:       entity.UserStatusActive,
        KYCStatus:    entity.KYCStatusNotSubmitted,
    }
    
    if err := s.userRepo.Create(ctx, user); err != nil {
        return nil, err
    }
    
    return user, nil
}

// Authenticate 认证用户
func (s *UserDomainService) Authenticate(ctx context.Context, email, password string) (*entity.User, error) {
    // 查找用户
    user, err := s.userRepo.FindByEmail(ctx, email)
    if err != nil {
        return nil, ErrUserNotFound
    }
    
    // 验证密码
    if err := bcrypt.CompareHashAndPassword([]byte(user.PasswordHash), []byte(password)); err != nil {
        return nil, ErrInvalidCredentials
    }
    
    // 检查用户状态
    if user.Status != entity.UserStatusActive {
        return nil, errors.New("user is not active")
    }
    
    return user, nil
}

// UpdateProfile 更新用户资料
func (s *UserDomainService) UpdateProfile(ctx context.Context, userID uint64, nickname, avatar string) error {
    user, err := s.userRepo.FindByID(ctx, userID)
    if err != nil {
        return ErrUserNotFound
    }
    
    user.Nickname = nickname
    user.Avatar = avatar
    
    return s.userRepo.Update(ctx, user)
}

// WalletDomainService 钱包领域服务
type WalletDomainService struct {
    walletRepo repository.WalletRepository
}

// NewWalletDomainService 创建钱包领域服务
func NewWalletDomainService(walletRepo repository.WalletRepository) *WalletDomainService {
    return &WalletDomainService{
        walletRepo: walletRepo,
    }
}

// BindWallet 绑定钱包
func (s *WalletDomainService) BindWallet(ctx context.Context, userID uint64, address string, chainID uint64) (*entity.Wallet, error) {
    // 检查钱包是否已存在
    existingWallet, err := s.walletRepo.FindByAddress(ctx, address)
    if err == nil && existingWallet != nil {
        return nil, errors.New("wallet already exists")
    }
    
    // 检查用户是否已有主钱包
    primaryWallet, err := s.walletRepo.FindPrimaryByUserID(ctx, userID)
    isPrimary := err != nil || primaryWallet == nil
    
    // 创建钱包
    wallet := &entity.Wallet{
        UserID:    userID,
        Address:   address,
        ChainID:   chainID,
        IsPrimary: isPrimary,
    }
    
    if err := s.walletRepo.Create(ctx, wallet); err != nil {
        return nil, err
    }
    
    return wallet, nil
}

// KYCDomainService KYC领域服务
type KYCDomainService struct {
    kycRepo repository.KYCRepository
}

// NewKYCDomainService 创建KYC领域服务
func NewKYCDomainService(kycRepo repository.KYCRepository) *KYCDomainService {
    return &KYCDomainService{
        kycRepo: kycRepo,
    }
}

// SubmitKYC 提交KYC信息
func (s *KYCDomainService) SubmitKYC(ctx context.Context, userID uint64, realName, idNumber, idType, idFrontURL, idBackURL string) (*entity.KYCRecord, error) {
    // 检查是否已有待审核的KYC记录
    existingRecord, err := s.kycRepo.FindByUserID(ctx, userID)
    if err == nil && existingRecord != nil && existingRecord.Status == entity.KYCStatusPending {
        return nil, errors.New("KYC already submitted and pending")
    }
    
    // 创建KYC记录
    record := &entity.KYCRecord{
        UserID:     userID,
        RealName:   realName,
        IDNumber:   idNumber,
        IDType:     idType,
        IDFrontURL: idFrontURL,
        IDBackURL:  idBackURL,
        Status:     entity.KYCStatusPending,
    }
    
    if err := s.kycRepo.Create(ctx, record); err != nil {
        return nil, err
    }
    
    return record, nil
}

// ApproveKYC 审核通过KYC
func (s *KYCDomainService) ApproveKYC(ctx context.Context, recordID uint64) error {
    record, err := s.kycRepo.FindByID(ctx, recordID)
    if err != nil {
        return err
    }
    
    record.Status = entity.KYCStatusApproved
    
    return s.kycRepo.Update(ctx, record)
}

// RejectKYC 审核拒绝KYC
func (s *KYCDomainService) RejectKYC(ctx context.Context, recordID uint64, remark string) error {
    record, err := s.kycRepo.FindByID(ctx, recordID)
    if err != nil {
        return err
    }
    
    record.Status = entity.KYCStatusRejected
    record.Remark = remark
    
    return s.kycRepo.Update(ctx, record)
}
```

### 2.2 应用层设计

#### 2.2.1 应用服务设计

```go
package application

import (
    "context"
    "defipro-backend/internal/user-service/domain/entity"
    "defipro-backend/internal/user-service/domain/repository"
    "defipro-backend/internal/user-service/domain/service"
    "time"
)

// UserApplicationService 用户应用服务
type UserApplicationService struct {
    userDomainService *service.UserDomainService
    walletDomainService *service.WalletDomainService
    kycDomainService *service.KYCDomainService
    sessionRepo repository.SessionRepository
}

// NewUserApplicationService 创建用户应用服务
func NewUserApplicationService(
    userRepo repository.UserRepository,
    walletRepo repository.WalletRepository,
    kycRepo repository.KYCRepository,
    sessionRepo repository.SessionRepository,
) *UserApplicationService {
    return &UserApplicationService{
        userDomainService: service.NewUserDomainService(userRepo),
        walletDomainService: service.NewWalletDomainService(walletRepo),
        kycDomainService: service.NewKYCDomainService(kycRepo),
        sessionRepo: sessionRepo,
    }
}

// RegisterRequest 注册请求
type RegisterRequest struct {
    Email    string `json:"email" binding:"required,email"`
    Password string `json:"password" binding:"required,min=8"`
}

// RegisterResponse 注册响应
type RegisterResponse struct {
    UserID   uint64 `json:"user_id"`
    Email    string `json:"email"`
    Nickname string `json:"nickname"`
}

// Register 注册
func (s *UserApplicationService) Register(ctx context.Context, req *RegisterRequest) (*RegisterResponse, error) {
    user, err := s.userDomainService.Register(ctx, req.Email, req.Password)
    if err != nil {
        return nil, err
    }
    
    return &RegisterResponse{
        UserID:   user.ID,
        Email:    user.Email,
        Nickname: user.Nickname,
    }, nil
}

// LoginRequest 登录请求
type LoginRequest struct {
    Email    string `json:"email" binding:"required,email"`
    Password string `json:"password" binding:"required"`
}

// LoginResponse 登录响应
type LoginResponse struct {
    AccessToken  string `json:"access_token"`
    RefreshToken string `json:"refresh_token"`
    ExpiresIn    int64  `json:"expires_in"`
    User         *UserResponse
}

// UserResponse 用户响应
type UserResponse struct {
    ID        uint64    `json:"id"`
    Email     string    `json:"email"`
    Nickname  string    `json:"nickname"`
    Avatar    string    `json:"avatar"`
    Status    int       `json:"status"`
    KYCStatus int       `json:"kyc_status"`
    CreatedAt time.Time `json:"created_at"`
}

// Login 登录
func (s *UserApplicationService) Login(ctx context.Context, req *LoginRequest) (*LoginResponse, error) {
    // 认证用户
    user, err := s.userDomainService.Authenticate(ctx, req.Email, req.Password)
    if err != nil {
        return nil, err
    }
    
    // 生成Token
    accessToken, err := s.generateToken(user.ID, time.Hour*24)
    if err != nil {
        return nil, err
    }
    
    refreshToken, err := s.generateToken(user.ID, time.Hour*24*30)
    if err != nil {
        return nil, err
    }
    
    // 创建会话
    session := &entity.Session{
        ID:        generateSessionID(),
        UserID:    user.ID,
        Token:     accessToken,
        ExpiresAt: time.Now().Add(time.Hour * 24),
    }
    
    if err := s.sessionRepo.Create(ctx, session); err != nil {
        return nil, err
    }
    
    return &LoginResponse{
        AccessToken:  accessToken,
        RefreshToken: refreshToken,
        ExpiresIn:    86400,
        User:         s.toUserResponse(user),
    }, nil
}

// GetProfile 获取用户资料
func (s *UserApplicationService) GetProfile(ctx context.Context, userID uint64) (*UserResponse, error) {
    user, err := s.userDomainService.userRepo.FindByID(ctx, userID)
    if err != nil {
        return nil, err
    }
    
    return s.toUserResponse(user), nil
}

// UpdateProfileRequest 更新资料请求
type UpdateProfileRequest struct {
    Nickname string `json:"nickname"`
    Avatar   string `json:"avatar"`
}

// UpdateProfile 更新用户资料
func (s *UserApplicationService) UpdateProfile(ctx context.Context, userID uint64, req *UpdateProfileRequest) error {
    return s.userDomainService.UpdateProfile(ctx, userID, req.Nickname, req.Avatar)
}

// BindWalletRequest 绑定钱包请求
type BindWalletRequest struct {
    Address string `json:"address" binding:"required"`
    ChainID uint64 `json:"chain_id" binding:"required"`
}

// BindWallet 绑定钱包
func (s *UserApplicationService) BindWallet(ctx context.Context, userID uint64, req *BindWalletRequest) error {
    _, err := s.walletDomainService.BindWallet(ctx, userID, req.Address, req.ChainID)
    return err
}

// GetWallets 获取钱包列表
func (s *UserApplicationService) GetWallets(ctx context.Context, userID uint64) ([]*entity.Wallet, error) {
    return s.walletDomainService.walletRepo.FindByUserID(ctx, userID)
}

// SubmitKYCRequest 提交KYC请求
type SubmitKYCRequest struct {
    RealName   string `json:"real_name" binding:"required"`
    IDNumber   string `json:"id_number" binding:"required"`
    IDType     string `json:"id_type" binding:"required"`
    IDFrontURL string `json:"id_front_url" binding:"required"`
    IDBackURL  string `json:"id_back_url" binding:"required"`
}

// SubmitKYC 提交KYC
func (s *UserApplicationService) SubmitKYC(ctx context.Context, userID uint64, req *SubmitKYCRequest) error {
    _, err := s.kycDomainService.SubmitKYC(
        ctx,
        userID,
        req.RealName,
        req.IDNumber,
        req.IDType,
        req.IDFrontURL,
        req.IDBackURL,
    )
    return err
}

// GetKYCStatus 获取KYC状态
func (s *UserApplicationService) GetKYCStatus(ctx context.Context, userID uint64) (*entity.KYCRecord, error) {
    return s.kycDomainService.kycRepo.FindByUserID(ctx, userID)
}

// 辅助方法
func (s *UserApplicationService) toUserResponse(user *entity.User) *UserResponse {
    return &UserResponse{
        ID:        user.ID,
        Email:     user.Email,
        Nickname:  user.Nickname,
        Avatar:    user.Avatar,
        Status:    int(user.Status),
        KYCStatus: int(user.KYCStatus),
        CreatedAt: user.CreatedAt,
    }
}

func (s *UserApplicationService) generateToken(userID uint64, duration time.Duration) (string, error) {
    // 实现JWT Token生成
    return "", nil
}

func generateSessionID() string {
    // 生成会话ID
    return ""
}
```

### 2.3 基础设施层设计

#### 2.3.1 数据持久化

```go
package persistence

import (
    "context"
    "defipro-backend/internal/user-service/domain/entity"
    "defipro-backend/internal/user-service/domain/repository"
    "gorm.io/gorm"
)

// UserRepositoryImpl 用户仓储实现
type UserRepositoryImpl struct {
    db *gorm.DB
}

// NewUserRepository 创建用户仓储
func NewUserRepository(db *gorm.DB) repository.UserRepository {
    return &UserRepositoryImpl{db: db}
}

// Create 创建用户
func (r *UserRepositoryImpl) Create(ctx context.Context, user *entity.User) error {
    return r.db.WithContext(ctx).Create(user).Error
}

// FindByID 根据ID查找用户
func (r *UserRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.User, error) {
    var user entity.User
    err := r.db.WithContext(ctx).First(&user, id).Error
    if err != nil {
        return nil, err
    }
    return &user, nil
}

// FindByEmail 根据邮箱查找用户
func (r *UserRepositoryImpl) FindByEmail(ctx context.Context, email string) (*entity.User, error) {
    var user entity.User
    err := r.db.WithContext(ctx).Where("email = ?", email).First(&user).Error
    if err != nil {
        return nil, err
    }
    return &user, nil
}

// FindByPhone 根据手机号查找用户
func (r *UserRepositoryImpl) FindByPhone(ctx context.Context, phone string) (*entity.User, error) {
    var user entity.User
    err := r.db.WithContext(ctx).Where("phone = ?", phone).First(&user).Error
    if err != nil {
        return nil, err
    }
    return &user, nil
}

// Update 更新用户
func (r *UserRepositoryImpl) Update(ctx context.Context, user *entity.User) error {
    return r.db.WithContext(ctx).Save(user).Error
}

// Delete 删除用户
func (r *UserRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.User{}, id).Error
}

// List 分页查询用户列表
func (r *UserRepositoryImpl) List(ctx context.Context, page, pageSize int) ([]*entity.User, int64, error) {
    var users []*entity.User
    var total int64
    
    offset := (page - 1) * pageSize
    
    if err := r.db.WithContext(ctx).Model(&entity.User{}).Count(&total).Error; err != nil {
        return nil, 0, err
    }
    
    if err := r.db.WithContext(ctx).Offset(offset).Limit(pageSize).Find(&users).Error; err != nil {
        return nil, 0, err
    }
    
    return users, total, nil
}

// WalletRepositoryImpl 钱包仓储实现
type WalletRepositoryImpl struct {
    db *gorm.DB
}

// NewWalletRepository 创建钱包仓储
func NewWalletRepository(db *gorm.DB) repository.WalletRepository {
    return &WalletRepositoryImpl{db: db}
}

// Create 创建钱包
func (r *WalletRepositoryImpl) Create(ctx context.Context, wallet *entity.Wallet) error {
    return r.db.WithContext(ctx).Create(wallet).Error
}

// FindByID 根据ID查找钱包
func (r *WalletRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.Wallet, error) {
    var wallet entity.Wallet
    err := r.db.WithContext(ctx).First(&wallet, id).Error
    if err != nil {
        return nil, err
    }
    return &wallet, nil
}

// FindByAddress 根据地址查找钱包
func (r *WalletRepositoryImpl) FindByAddress(ctx context.Context, address string) (*entity.Wallet, error) {
    var wallet entity.Wallet
    err := r.db.WithContext(ctx).Where("address = ?", address).First(&wallet).Error
    if err != nil {
        return nil, err
    }
    return &wallet, nil
}

// FindByUserID 根据用户ID查找钱包列表
func (r *WalletRepositoryImpl) FindByUserID(ctx context.Context, userID uint64) ([]*entity.Wallet, error) {
    var wallets []*entity.Wallet
    err := r.db.WithContext(ctx).Where("user_id = ?", userID).Find(&wallets).Error
    if err != nil {
        return nil, err
    }
    return wallets, nil
}

// FindPrimaryByUserID 查找用户的主钱包
func (r *WalletRepositoryImpl) FindPrimaryByUserID(ctx context.Context, userID uint64) (*entity.Wallet, error) {
    var wallet entity.Wallet
    err := r.db.WithContext(ctx).Where("user_id = ? AND is_primary = ?", userID, true).First(&wallet).Error
    if err != nil {
        return nil, err
    }
    return &wallet, nil
}

// Update 更新钱包
func (r *WalletRepositoryImpl) Update(ctx context.Context, wallet *entity.Wallet) error {
    return r.db.WithContext(ctx).Save(wallet).Error
}

// Delete 删除钱包
func (r *WalletRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.Wallet{}, id).Error
}

// SetPrimary 设置主钱包
func (r *WalletRepositoryImpl) SetPrimary(ctx context.Context, userID uint64, walletID uint64) error {
    return r.db.WithContext(ctx).Transaction(func(tx *gorm.DB) error {
        // 取消所有主钱包
        if err := tx.Model(&entity.Wallet{}).Where("user_id = ?", userID).Update("is_primary", false).Error; err != nil {
            return err
        }
        
        // 设置新的主钱包
        if err := tx.Model(&entity.Wallet{}).Where("id = ? AND user_id = ?", walletID, userID).Update("is_primary", true).Error; err != nil {
            return err
        }
        
        return nil
    })
}

// KYCRepositoryImpl KYC仓储实现
type KYCRepositoryImpl struct {
    db *gorm.DB
}

// NewKYCRepository 创建KYC仓储
func NewKYCRepository(db *gorm.DB) repository.KYCRepository {
    return &KYCRepositoryImpl{db: db}
}

// Create 创建KYC记录
func (r *KYCRepositoryImpl) Create(ctx context.Context, record *entity.KYCRecord) error {
    return r.db.WithContext(ctx).Create(record).Error
}

// FindByID 根据ID查找KYC记录
func (r *KYCRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.KYCRecord, error) {
    var record entity.KYCRecord
    err := r.db.WithContext(ctx).First(&record, id).Error
    if err != nil {
        return nil, err
    }
    return &record, nil
}

// FindByUserID 根据用户ID查找KYC记录
func (r *KYCRepositoryImpl) FindByUserID(ctx context.Context, userID uint64) (*entity.KYCRecord, error) {
    var record entity.KYCRecord
    err := r.db.WithContext(ctx).Where("user_id = ?", userID).Order("created_at DESC").First(&record).Error
    if err != nil {
        return nil, err
    }
    return &record, nil
}

// Update 更新KYC记录
func (r *KYCRepositoryImpl) Update(ctx context.Context, record *entity.KYCRecord) error {
    return r.db.WithContext(ctx).Save(record).Error
}

// ListPending 查询待审核的KYC列表
func (r *KYCRepositoryImpl) ListPending(ctx context.Context, page, pageSize int) ([]*entity.KYCRecord, int64, error) {
    var records []*entity.KYCRecord
    var total int64
    
    offset := (page - 1) * pageSize
    
    if err := r.db.WithContext(ctx).Model(&entity.KYCRecord{}).Where("status = ?", entity.KYCStatusPending).Count(&total).Error; err != nil {
        return nil, 0, err
    }
    
    if err := r.db.WithContext(ctx).Where("status = ?", entity.KYCStatusPending).Offset(offset).Limit(pageSize).Find(&records).Error; err != nil {
        return nil, 0, err
    }
    
    return records, total, nil
}

// SessionRepositoryImpl 会话仓储实现
type SessionRepositoryImpl struct {
    db *gorm.DB
}

// NewSessionRepository 创建会话仓储
func NewSessionRepository(db *gorm.DB) repository.SessionRepository {
    return &SessionRepositoryImpl{db: db}
}

// Create 创建会话
func (r *SessionRepositoryImpl) Create(ctx context.Context, session *entity.Session) error {
    return r.db.WithContext(ctx).Create(session).Error
}

// FindByToken 根据Token查找会话
func (r *SessionRepositoryImpl) FindByToken(ctx context.Context, token string) (*entity.Session, error) {
    var session entity.Session
    err := r.db.WithContext(ctx).Where("token = ?", token).First(&session).Error
    if err != nil {
        return nil, err
    }
    return &session, nil
}

// FindByUserID 根据用户ID查找会话列表
func (r *SessionRepositoryImpl) FindByUserID(ctx context.Context, userID uint64) ([]*entity.Session, error) {
    var sessions []*entity.Session
    err := r.db.WithContext(ctx).Where("user_id = ?", userID).Find(&sessions).Error
    if err != nil {
        return nil, err
    }
    return sessions, nil
}

// Delete 删除会话
func (r *SessionRepositoryImpl) Delete(ctx context.Context, id string) error {
    return r.db.WithContext(ctx).Delete(&entity.Session{}, "id = ?", id).Error
}

// DeleteByUserID 删除用户的所有会话
func (r *SessionRepositoryImpl) DeleteByUserID(ctx context.Context, userID uint64) error {
    return r.db.WithContext(ctx).Where("user_id = ?", userID).Delete(&entity.Session{}).Error
}

// DeleteExpired 删除过期会话
func (r *SessionRepositoryImpl) DeleteExpired(ctx context.Context) error {
    return r.db.WithContext(ctx).Where("expires_at < ?", time.Now()).Delete(&entity.Session{}).Error
}
```

#### 2.3.2 缓存实现

```go
package cache

import (
    "context"
    "encoding/json"
    "fmt"
    "time"
    "github.com/redis/go-redis/v9"
)

// Cache 缓存接口
type Cache interface {
    // Set 设置缓存
    Set(ctx context.Context, key string, value interface{}, expiration time.Duration) error
    
    // Get 获取缓存
    Get(ctx context.Context, key string, dest interface{}) error
    
    // Delete 删除缓存
    Delete(ctx context.Context, keys ...string) error
    
    // Exists 检查缓存是否存在
    Exists(ctx context.Context, keys ...string) (bool, error)
    
    // Expire 设置过期时间
    Expire(ctx context.Context, key string, expiration time.Duration) error
}

// RedisCache Redis缓存实现
type RedisCache struct {
    client *redis.Client
}

// NewRedisCache 创建Redis缓存
func NewRedisCache(client *redis.Client) Cache {
    return &RedisCache{client: client}
}

// Set 设置缓存
func (c *RedisCache) Set(ctx context.Context, key string, value interface{}, expiration time.Duration) error {
    data, err := json.Marshal(value)
    if err != nil {
        return err
    }
    
    return c.client.Set(ctx, key, data, expiration).Err()
}

// Get 获取缓存
func (c *RedisCache) Get(ctx context.Context, key string, dest interface{}) error {
    data, err := c.client.Get(ctx, key).Bytes()
    if err != nil {
        return err
    }
    
    return json.Unmarshal(data, dest)
}

// Delete 删除缓存
func (c *RedisCache) Delete(ctx context.Context, keys ...string) error {
    if len(keys) == 0 {
        return nil
    }
    
    return c.client.Del(ctx, keys...).Err()
}

// Exists 检查缓存是否存在
func (c *RedisCache) Exists(ctx context.Context, keys ...string) (bool, error) {
    if len(keys) == 0 {
        return false, nil
    }
    
    result, err := c.client.Exists(ctx, keys...).Result()
    if err != nil {
        return false, err
    }
    
    return result > 0, nil
}

// Expire 设置过期时间
func (c *RedisCache) Expire(ctx context.Context, key string, expiration time.Duration) error {
    return c.client.Expire(ctx, key, expiration).Err()
}

// UserCache 用户缓存
type UserCache struct {
    cache Cache
}

// NewUserCache 创建用户缓存
func NewUserCache(cache Cache) *UserCache {
    return &UserCache{cache: cache}
}

// GetUserKey 获取用户缓存键
func (c *UserCache) GetUserKey(userID uint64) string {
    return fmt.Sprintf("user:%d", userID)
}

// SetUser 设置用户缓存
func (c *UserCache) SetUser(ctx context.Context, userID uint64, user interface{}, expiration time.Duration) error {
    key := c.GetUserKey(userID)
    return c.cache.Set(ctx, key, user, expiration)
}

// GetUser 获取用户缓存
func (c *UserCache) GetUser(ctx context.Context, userID uint64, dest interface{}) error {
    key := c.GetUserKey(userID)
    return c.cache.Get(ctx, key, dest)
}

// DeleteUser 删除用户缓存
func (c *UserCache) DeleteUser(ctx context.Context, userID uint64) error {
    key := c.GetUserKey(userID)
    return c.cache.Delete(ctx, key)
}

// SessionCache 会话缓存
type SessionCache struct {
    cache Cache
}

// NewSessionCache 创建会话缓存
func NewSessionCache(cache Cache) *SessionCache {
    return &SessionCache{cache: cache}
}

// GetSessionKey 获取会话缓存键
func (c *SessionCache) GetSessionKey(token string) string {
    return fmt.Sprintf("session:%s", token)
}

// SetSession 设置会话缓存
func (c *SessionCache) SetSession(ctx context.Context, token string, session interface{}, expiration time.Duration) error {
    key := c.GetSessionKey(token)
    return c.cache.Set(ctx, key, session, expiration)
}

// GetSession 获取会话缓存
func (c *SessionCache) GetSession(ctx context.Context, token string, dest interface{}) error {
    key := c.GetSessionKey(token)
    return c.cache.Get(ctx, key, dest)
}

// DeleteSession 删除会话缓存
func (c *SessionCache) DeleteSession(ctx context.Context, token string) error {
    key := c.GetSessionKey(token)
    return c.cache.Delete(ctx, key)
}
```

### 2.4 API层设计

#### 2.4.1 HTTP处理器

```go
package api

import (
    "defipro-backend/internal/user-service/application"
    "github.com/gin-gonic/gin"
    "net/http"
    "strconv"
)

// UserHandler 用户处理器
type UserHandler struct {
    appService *application.UserApplicationService
}

// NewUserHandler 创建用户处理器
func NewUserHandler(appService *application.UserApplicationService) *UserHandler {
    return &UserHandler{appService: appService}
}

// RegisterRoutes 注册路由
func (h *UserHandler) RegisterRoutes(router *gin.Engine) {
    api := router.Group("/api/v1/users")
    {
        api.POST("/register", h.Register)
        api.POST("/login", h.Login)
        api.POST("/logout", h.Logout)
        api.POST("/refresh-token", h.RefreshToken)
        api.GET("/profile", h.GetProfile)
        api.PUT("/profile", h.UpdateProfile)
        api.POST("/wallet/bind", h.BindWallet)
        api.GET("/wallet/list", h.GetWallets)
        api.DELETE("/wallet/:id", h.DeleteWallet)
        api.POST("/password/reset", h.ResetPassword)
        api.POST("/kyc/submit", h.SubmitKYC)
        api.GET("/kyc/status", h.GetKYCStatus)
    }
}

// Register 注册
func (h *UserHandler) Register(c *gin.Context) {
    var req application.RegisterRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    resp, err := h.appService.Register(c.Request.Context(), &req)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, resp)
}

// Login 登录
func (h *UserHandler) Login(c *gin.Context) {
    var req application.LoginRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    resp, err := h.appService.Login(c.Request.Context(), &req)
    if err != nil {
        c.JSON(http.StatusUnauthorized, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, resp)
}

// Logout 登出
func (h *UserHandler) Logout(c *gin.Context) {
    userID := c.GetUint64("user_id")
    
    // 删除用户的所有会话
    if err := h.appService.Logout(c.Request.Context(), userID); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "logout success"})
}

// RefreshToken 刷新Token
func (h *UserHandler) RefreshToken(c *gin.Context) {
    var req struct {
        RefreshToken string `json:"refresh_token" binding:"required"`
    }
    
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    resp, err := h.appService.RefreshToken(c.Request.Context(), req.RefreshToken)
    if err != nil {
        c.JSON(http.StatusUnauthorized, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, resp)
}

// GetProfile 获取用户资料
func (h *UserHandler) GetProfile(c *gin.Context) {
    userID := c.GetUint64("user_id")
    
    resp, err := h.appService.GetProfile(c.Request.Context(), userID)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, resp)
}

// UpdateProfile 更新用户资料
func (h *UserHandler) UpdateProfile(c *gin.Context) {
    userID := c.GetUint64("user_id")
    
    var req application.UpdateProfileRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    if err := h.appService.UpdateProfile(c.Request.Context(), userID, &req); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "profile updated"})
}

// BindWallet 绑定钱包
func (h *UserHandler) BindWallet(c *gin.Context) {
    userID := c.GetUint64("user_id")
    
    var req application.BindWalletRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    if err := h.appService.BindWallet(c.Request.Context(), userID, &req); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "wallet bound"})
}

// GetWallets 获取钱包列表
func (h *UserHandler) GetWallets(c *gin.Context) {
    userID := c.GetUint64("user_id")
    
    wallets, err := h.appService.GetWallets(c.Request.Context(), userID)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"wallets": wallets})
}

// DeleteWallet 删除钱包
func (h *UserHandler) DeleteWallet(c *gin.Context) {
    walletIDStr := c.Param("id")
    walletID, err := strconv.ParseUint(walletIDStr, 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid wallet id"})
        return
    }
    
    if err := h.appService.DeleteWallet(c.Request.Context(), walletID); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "wallet deleted"})
}

// ResetPassword 重置密码
func (h *UserHandler) ResetPassword(c *gin.Context) {
    var req struct {
        Email string `json:"email" binding:"required,email"`
    }
    
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    if err := h.appService.ResetPassword(c.Request.Context(), req.Email); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "password reset email sent"})
}

// SubmitKYC 提交KYC
func (h *UserHandler) SubmitKYC(c *gin.Context) {
    userID := c.GetUint64("user_id")
    
    var req application.SubmitKYCRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    if err := h.appService.SubmitKYC(c.Request.Context(), userID, &req); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "KYC submitted"})
}

// GetKYCStatus 获取KYC状态
func (h *UserHandler) GetKYCStatus(c *gin.Context) {
    userID := c.GetUint64("user_id")
    
    record, err := h.appService.GetKYCStatus(c.Request.Context(), userID)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, record)
}
```

---

## 3. Token Service 详细设计

### 3.1 领域层设计

#### 3.1.1 实体设计

```go
package entity

import (
    "time"
)

// Token 代币实体
type Token struct {
    Address       string
    ChainID       uint64
    Symbol        string
    Name          string
    Decimals      uint8
    LogoURL       string
    TotalSupply   string
    IsWhitelisted bool
    Status        TokenStatus
    CreatedAt     time.Time
    UpdatedAt     time.Time
}

// TokenStatus 代币状态
type TokenStatus int

const (
    TokenStatusInactive TokenStatus = 0
    TokenStatusActive   TokenStatus = 1
)

// TokenPrice 代币价格
type TokenPrice struct {
    ID           uint64
    TokenAddress string
    Price        string
    Change24h    string
    Volume24h    string
    MarketCap    string
    Timestamp    time.Time
}

// TokenPriceHistory 历史价格
type TokenPriceHistory struct {
    ID           uint64
    TokenAddress string
    Price        string
    Timestamp    time.Time
}
```

#### 3.1.2 仓储接口设计

```go
package repository

import (
    "context"
    "defipro-backend/internal/token-service/domain/entity"
)

// TokenRepository 代币仓储接口
type TokenRepository interface {
    // Create 创建代币
    Create(ctx context.Context, token *entity.Token) error
    
    // FindByAddress 根据地址查找代币
    FindByAddress(ctx context.Context, address string) (*entity.Token, error)
    
    // FindBySymbol 根据符号查找代币
    FindBySymbol(ctx context.Context, symbol string) (*entity.Token, error)
    
    // Update 更新代币
    Update(ctx context.Context, token *entity.Token) error
    
    // Delete 删除代币
    Delete(ctx context.Context, address string) error
    
    // List 分页查询代币列表
    List(ctx context.Context, page, pageSize int) ([]*entity.Token, int64, error)
    
    // Search 搜索代币
    Search(ctx context.Context, keyword string, page, pageSize int) ([]*entity.Token, int64, error)
    
    // GetWhitelist 获取白名单
    GetWhitelist(ctx context.Context) ([]*entity.Token, error)
    
    // SetWhitelist 设置白名单
    SetWhitelist(ctx context.Context, address string, isWhitelisted bool) error
}

// TokenPriceRepository 代币价格仓储接口
type TokenPriceRepository interface {
    // Create 创建价格
    Create(ctx context.Context, price *entity.TokenPrice) error
    
    // FindLatest 查找最新价格
    FindLatest(ctx context.Context, tokenAddress string) (*entity.TokenPrice, error)
    
    // FindByTokenAddress 根据代币地址查找价格列表
    FindByTokenAddress(ctx context.Context, tokenAddress string, limit int) ([]*entity.TokenPrice, error)
    
    // FindByTimeRange 根据时间范围查找价格
    FindByTimeRange(ctx context.Context, tokenAddress string, startTime, endTime time.Time) ([]*entity.TokenPrice, error)
    
    // DeleteOld 删除旧价格
    DeleteOld(ctx context.Context, beforeTime time.Time) error
}

// TokenPriceHistoryRepository 历史价格仓储接口
type TokenPriceHistoryRepository interface {
    // Create 创建历史价格
    Create(ctx context.Context, history *entity.TokenPriceHistory) error
    
    // FindByTokenAddress 根据代币地址查找历史价格
    FindByTokenAddress(ctx context.Context, tokenAddress string, startTime, endTime time.Time, interval string) ([]*entity.TokenPriceHistory, error)
    
    // DeleteOld 删除旧历史价格
    DeleteOld(ctx context.Context, beforeTime time.Time) error
}
```

#### 3.1.3 领域服务设计

```go
package service

import (
    "context"
    "errors"
    "defipro-backend/internal/token-service/domain/entity"
    "defipro-backend/internal/token-service/domain/repository"
    "math/big"
)

var (
    ErrTokenNotFound    = errors.New("token not found")
    ErrTokenExists      = errors.New("token already exists")
    ErrInvalidToken     = errors.New("invalid token")
)

// TokenDomainService 代币领域服务
type TokenDomainService struct {
    tokenRepo repository.TokenRepository
}

// NewTokenDomainService 创建代币领域服务
func NewTokenDomainService(tokenRepo repository.TokenRepository) *TokenDomainService {
    return &TokenDomainService{
        tokenRepo: tokenRepo,
    }
}

// RegisterToken 注册代币
func (s *TokenDomainService) RegisterToken(ctx context.Context, address, symbol, name string, decimals uint8, totalSupply string, chainID uint64) (*entity.Token, error) {
    // 检查代币是否已存在
    existingToken, err := s.tokenRepo.FindByAddress(ctx, address)
    if err == nil && existingToken != nil {
        return nil, ErrTokenExists
    }
    
    // 创建代币
    token := &entity.Token{
        Address:     address,
        ChainID:     chainID,
        Symbol:      symbol,
        Name:        name,
        Decimals:    decimals,
        TotalSupply: totalSupply,
        Status:      entity.TokenStatusActive,
    }
    
    if err := s.tokenRepo.Create(ctx, token); err != nil {
        return nil, err
    }
    
    return token, nil
}

// GetToken 获取代币
func (s *TokenDomainService) GetToken(ctx context.Context, address string) (*entity.Token, error) {
    token, err := s.tokenRepo.FindByAddress(ctx, address)
    if err != nil {
        return nil, ErrTokenNotFound
    }
    
    return token, nil
}

// UpdateToken 更新代币
func (s *TokenDomainService) UpdateToken(ctx context.Context, token *entity.Token) error {
    return s.tokenRepo.Update(ctx, token)
}

// SearchTokens 搜索代币
func (s *TokenDomainService) SearchTokens(ctx context.Context, keyword string, page, pageSize int) ([]*entity.Token, int64, error) {
    return s.tokenRepo.Search(ctx, keyword, page, pageSize)
}

// AddToWhitelist 添加到白名单
func (s *TokenDomainService) AddToWhitelist(ctx context.Context, address string) error {
    return s.tokenRepo.SetWhitelist(ctx, address, true)
}

// RemoveFromWhitelist 从白名单移除
func (s *TokenDomainService) RemoveFromWhitelist(ctx context.Context, address string) error {
    return s.tokenRepo.SetWhitelist(ctx, address, false)
}

// PriceDomainService 价格领域服务
type PriceDomainService struct {
    priceRepo repository.TokenPriceRepository
}

// NewPriceDomainService 创建价格领域服务
func NewPriceDomainService(priceRepo repository.TokenPriceRepository) *PriceDomainService {
    return &PriceDomainService{
        priceRepo: priceRepo,
    }
}

// UpdatePrice 更新价格
func (s *PriceDomainService) UpdatePrice(ctx context.Context, tokenAddress, price, change24h, volume24h, marketCap string) error {
    priceEntity := &entity.TokenPrice{
        TokenAddress: tokenAddress,
        Price:        price,
        Change24h:    change24h,
        Volume24h:    volume24h,
        MarketCap:    marketCap,
    }
    
    return s.priceRepo.Create(ctx, priceEntity)
}

// GetLatestPrice 获取最新价格
func (s *PriceDomainService) GetLatestPrice(ctx context.Context, tokenAddress string) (*entity.TokenPrice, error) {
    price, err := s.priceRepo.FindLatest(ctx, tokenAddress)
    if err != nil {
        return nil, err
    }
    
    return price, nil
}

// GetPriceHistory 获取价格历史
func (s *PriceDomainService) GetPriceHistory(ctx context.Context, tokenAddress string, limit int) ([]*entity.TokenPrice, error) {
    return s.priceRepo.FindByTokenAddress(ctx, tokenAddress, limit)
}

// ConversionDomainService 汇率转换领域服务
type ConversionDomainService struct {
    priceRepo repository.TokenPriceRepository
}

// NewConversionDomainService 创建汇率转换领域服务
func NewConversionDomainService(priceRepo repository.TokenPriceRepository) *ConversionDomainService {
    return &ConversionDomainService{
        priceRepo: priceRepo,
    }
}

// Convert 转换汇率
func (s *ConversionDomainService) Convert(ctx context.Context, fromToken, toToken string, amount string) (string, error) {
    // 获取源代币价格
    fromPrice, err := s.priceRepo.FindLatest(ctx, fromToken)
    if err != nil {
        return "", err
    }
    
    // 获取目标代币价格
    toPrice, err := s.priceRepo.FindLatest(ctx, toToken)
    if err != nil {
        return "", err
    }
    
    // 转换为big.Int
    amountBig := new(big.Int)
    _, ok := amountBig.SetString(amount, 10)
    if !ok {
        return "", ErrInvalidToken
    }
    
    fromPriceBig := new(big.Int)
    _, ok = fromPriceBig.SetString(fromPrice.Price, 10)
    if !ok {
        return "", ErrInvalidToken
    }
    
    toPriceBig := new(big.Int)
    _, ok = toPriceBig.SetString(toPrice.Price, 10)
    if !ok {
        return "", ErrInvalidToken
    }
    
    // 计算转换结果
    result := new(big.Int).Mul(amountBig, fromPriceBig)
    result.Div(result, toPriceBig)
    
    return result.String(), nil
}
```

### 3.2 应用层设计

#### 3.2.1 应用服务设计

```go
package application

import (
    "context"
    "defipro-backend/internal/token-service/domain/entity"
    "defipro-backend/internal/token-service/domain/repository"
    "defipro-backend/internal/token-service/domain/service"
)

// TokenApplicationService 代币应用服务
type TokenApplicationService struct {
    tokenDomainService    *service.TokenDomainService
    priceDomainService    *service.PriceDomainService
    conversionDomainService *service.ConversionDomainService
}

// NewTokenApplicationService 创建代币应用服务
func NewTokenApplicationService(
    tokenRepo repository.TokenRepository,
    priceRepo repository.TokenPriceRepository,
) *TokenApplicationService {
    return &TokenApplicationService{
        tokenDomainService: service.NewTokenDomainService(tokenRepo),
        priceDomainService: service.NewPriceDomainService(priceRepo),
        conversionDomainService: service.NewConversionDomainService(priceRepo),
    }
}

// GetTokens 获取代币列表
func (s *TokenApplicationService) GetTokens(ctx context.Context, page, pageSize int) ([]*entity.Token, int64, error) {
    return s.tokenDomainService.tokenRepo.List(ctx, page, pageSize)
}

// GetToken 获取代币详情
func (s *TokenApplicationService) GetToken(ctx context.Context, address string) (*entity.Token, error) {
    return s.tokenDomainService.GetToken(ctx, address)
}

// RegisterTokenRequest 注册代币请求
type RegisterTokenRequest struct {
    Address     string `json:"address" binding:"required"`
    Symbol      string `json:"symbol" binding:"required"`
    Name        string `json:"name" binding:"required"`
    Decimals    uint8  `json:"decimals" binding:"required"`
    TotalSupply string `json:"total_supply" binding:"required"`
    ChainID     uint64 `json:"chain_id" binding:"required"`
}

// RegisterToken 注册代币
func (s *TokenApplicationService) RegisterToken(ctx context.Context, req *RegisterTokenRequest) (*entity.Token, error) {
    return s.tokenDomainService.RegisterToken(
        ctx,
        req.Address,
        req.Symbol,
        req.Name,
        req.Decimals,
        req.TotalSupply,
        req.ChainID,
    )
}

// UpdateTokenRequest 更新代币请求
type UpdateTokenRequest struct {
    Symbol      string `json:"symbol"`
    Name        string `json:"name"`
    LogoURL     string `json:"logo_url"`
    IsWhitelisted bool `json:"is_whitelisted"`
    Status      int    `json:"status"`
}

// UpdateToken 更新代币
func (s *TokenApplicationService) UpdateToken(ctx context.Context, address string, req *UpdateTokenRequest) error {
    token, err := s.tokenDomainService.GetToken(ctx, address)
    if err != nil {
        return err
    }
    
    if req.Symbol != "" {
        token.Symbol = req.Symbol
    }
    if req.Name != "" {
        token.Name = req.Name
    }
    if req.LogoURL != "" {
        token.LogoURL = req.LogoURL
    }
    token.IsWhitelisted = req.IsWhitelisted
    token.Status = entity.TokenStatus(req.Status)
    
    return s.tokenDomainService.UpdateToken(ctx, token)
}

// DeleteToken 删除代币
func (s *TokenApplicationService) DeleteToken(ctx context.Context, address string) error {
    return s.tokenDomainService.tokenRepo.Delete(ctx, address)
}

// SearchTokens 搜索代币
func (s *TokenApplicationService) SearchTokens(ctx context.Context, keyword string, page, pageSize int) ([]*entity.Token, int64, error) {
    return s.tokenDomainService.SearchTokens(ctx, keyword, page, pageSize)
}

// GetTokenPrice 获取代币价格
func (s *TokenApplicationService) GetTokenPrice(ctx context.Context, address string) (*entity.TokenPrice, error) {
    return s.priceDomainService.GetLatestPrice(ctx, address)
}

// GetTokenPriceHistory 获取代币历史价格
func (s *TokenApplicationService) GetTokenPriceHistory(ctx context.Context, address string, limit int) ([]*entity.TokenPrice, error) {
    return s.priceDomainService.GetPriceHistory(ctx, address, limit)
}

// GetWhitelist 获取白名单
func (s *TokenApplicationService) GetWhitelist(ctx context.Context) ([]*entity.Token, error) {
    return s.tokenDomainService.tokenRepo.GetWhitelist(ctx)
}

// AddToWhitelist 添加到白名单
func (s *TokenApplicationService) AddToWhitelist(ctx context.Context, address string) error {
    return s.tokenDomainService.AddToWhitelist(ctx, address)
}

// RemoveFromWhitelist 从白名单移除
func (s *TokenApplicationService) RemoveFromWhitelist(ctx context.Context, address string) error {
    return s.tokenDomainService.RemoveFromWhitelist(ctx, address)
}

// ConvertRequest 汇率转换请求
type ConvertRequest struct {
    FromToken string `json:"from_token" binding:"required"`
    ToToken   string `json:"to_token" binding:"required"`
    Amount    string `json:"amount" binding:"required"`
}

// Convert 汇率转换
func (s *TokenApplicationService) Convert(ctx context.Context, req *ConvertRequest) (string, error) {
    return s.conversionDomainService.Convert(ctx, req.FromToken, req.ToToken, req.Amount)
}
```

### 3.3 基础设施层设计

#### 3.3.1 数据持久化

```go
package persistence

import (
    "context"
    "defipro-backend/internal/token-service/domain/entity"
    "defipro-backend/internal/token-service/domain/repository"
    "gorm.io/gorm"
)

// TokenRepositoryImpl 代币仓储实现
type TokenRepositoryImpl struct {
    db *gorm.DB
}

// NewTokenRepository 创建代币仓储
func NewTokenRepository(db *gorm.DB) repository.TokenRepository {
    return &TokenRepositoryImpl{db: db}
}

// Create 创建代币
func (r *TokenRepositoryImpl) Create(ctx context.Context, token *entity.Token) error {
    return r.db.WithContext(ctx).Create(token).Error
}

// FindByAddress 根据地址查找代币
func (r *TokenRepositoryImpl) FindByAddress(ctx context.Context, address string) (*entity.Token, error) {
    var token entity.Token
    err := r.db.WithContext(ctx).Where("address = ?", address).First(&token).Error
    if err != nil {
        return nil, err
    }
    return &token, nil
}

// FindBySymbol 根据符号查找代币
func (r *TokenRepositoryImpl) FindBySymbol(ctx context.Context, symbol string) (*entity.Token, error) {
    var token entity.Token
    err := r.db.WithContext(ctx).Where("symbol = ?", symbol).First(&token).Error
    if err != nil {
        return nil, err
    }
    return &token, nil
}

// Update 更新代币
func (r *TokenRepositoryImpl) Update(ctx context.Context, token *entity.Token) error {
    return r.db.WithContext(ctx).Save(token).Error
}

// Delete 删除代币
func (r *TokenRepositoryImpl) Delete(ctx context.Context, address string) error {
    return r.db.WithContext(ctx).Where("address = ?", address).Delete(&entity.Token{}).Error
}

// List 分页查询代币列表
func (r *TokenRepositoryImpl) List(ctx context.Context, page, pageSize int) ([]*entity.Token, int64, error) {
    var tokens []*entity.Token
    var total int64
    
    offset := (page - 1) * pageSize
    
    if err := r.db.WithContext(ctx).Model(&entity.Token{}).Count(&total).Error; err != nil {
        return nil, 0, err
    }
    
    if err := r.db.WithContext(ctx).Offset(offset).Limit(pageSize).Find(&tokens).Error; err != nil {
        return nil, 0, err
    }
    
    return tokens, total, nil
}

// Search 搜索代币
func (r *TokenRepositoryImpl) Search(ctx context.Context, keyword string, page, pageSize int) ([]*entity.Token, int64, error) {
    var tokens []*entity.Token
    var total int64
    
    offset := (page - 1) * pageSize
    searchPattern := "%" + keyword + "%"
    
    query := r.db.WithContext(ctx).Model(&entity.Token{}).Where("symbol LIKE ? OR name LIKE ?", searchPattern, searchPattern)
    
    if err := query.Count(&total).Error; err != nil {
        return nil, 0, err
    }
    
    if err := query.Offset(offset).Limit(pageSize).Find(&tokens).Error; err != nil {
        return nil, 0, err
    }
    
    return tokens, total, nil
}

// GetWhitelist 获取白名单
func (r *TokenRepositoryImpl) GetWhitelist(ctx context.Context) ([]*entity.Token, error) {
    var tokens []*entity.Token
    err := r.db.WithContext(ctx).Where("is_whitelisted = ?", true).Find(&tokens).Error
    if err != nil {
        return nil, err
    }
    return tokens, nil
}

// SetWhitelist 设置白名单
func (r *TokenRepositoryImpl) SetWhitelist(ctx context.Context, address string, isWhitelisted bool) error {
    return r.db.WithContext(ctx).Model(&entity.Token{}).Where("address = ?", address).Update("is_whitelisted", isWhitelisted).Error
}

// TokenPriceRepositoryImpl 代币价格仓储实现
type TokenPriceRepositoryImpl struct {
    db *gorm.DB
}

// NewTokenPriceRepository 创建代币价格仓储
func NewTokenPriceRepository(db *gorm.DB) repository.TokenPriceRepository {
    return &TokenPriceRepositoryImpl{db: db}
}

// Create 创建价格
func (r *TokenPriceRepositoryImpl) Create(ctx context.Context, price *entity.TokenPrice) error {
    return r.db.WithContext(ctx).Create(price).Error
}

// FindLatest 查找最新价格
func (r *TokenPriceRepositoryImpl) FindLatest(ctx context.Context, tokenAddress string) (*entity.TokenPrice, error) {
    var price entity.TokenPrice
    err := r.db.WithContext(ctx).Where("token_address = ?", tokenAddress).Order("timestamp DESC").First(&price).Error
    if err != nil {
        return nil, err
    }
    return &price, nil
}

// FindByTokenAddress 根据代币地址查找价格列表
func (r *TokenPriceRepositoryImpl) FindByTokenAddress(ctx context.Context, tokenAddress string, limit int) ([]*entity.TokenPrice, error) {
    var prices []*entity.TokenPrice
    err := r.db.WithContext(ctx).Where("token_address = ?", tokenAddress).Order("timestamp DESC").Limit(limit).Find(&prices).Error
    if err != nil {
        return nil, err
    }
    return prices, nil
}

// FindByTimeRange 根据时间范围查找价格
func (r *TokenPriceRepositoryImpl) FindByTimeRange(ctx context.Context, tokenAddress string, startTime, endTime time.Time) ([]*entity.TokenPrice, error) {
    var prices []*entity.TokenPrice
    err := r.db.WithContext(ctx).Where("token_address = ? AND timestamp BETWEEN ? AND ?", tokenAddress, startTime, endTime).Order("timestamp ASC").Find(&prices).Error
    if err != nil {
        return nil, err
    }
    return prices, nil
}

// DeleteOld 删除旧价格
func (r *TokenPriceRepositoryImpl) DeleteOld(ctx context.Context, beforeTime time.Time) error {
    return r.db.WithContext(ctx).Where("timestamp < ?", beforeTime).Delete(&entity.TokenPrice{}).Error
}
```

### 3.4 API层设计

#### 3.4.1 HTTP处理器

```go
package api

import (
    "defipro-backend/internal/token-service/application"
    "github.com/gin-gonic/gin"
    "net/http"
    "strconv"
)

// TokenHandler 代币处理器
type TokenHandler struct {
    appService *application.TokenApplicationService
}

// NewTokenHandler 创建代币处理器
func NewTokenHandler(appService *application.TokenApplicationService) *TokenHandler {
    return &TokenHandler{appService: appService}
}

// RegisterRoutes 注册路由
func (h *TokenHandler) RegisterRoutes(router *gin.Engine) {
    api := router.Group("/api/v1/tokens")
    {
        api.GET("", h.GetTokens)
        api.GET("/:address", h.GetToken)
        api.POST("", h.RegisterToken)
        api.PUT("/:address", h.UpdateToken)
        api.DELETE("/:address", h.DeleteToken)
        api.GET("/:address/price", h.GetTokenPrice)
        api.GET("/:address/history", h.GetTokenPriceHistory)
        api.GET("/search", h.SearchTokens)
        api.POST("/whitelist", h.AddToWhitelist)
        api.DELETE("/whitelist/:address", h.RemoveFromWhitelist)
        api.GET("/whitelist", h.GetWhitelist)
        api.GET("/convert", h.Convert)
    }
}

// GetTokens 获取代币列表
func (h *TokenHandler) GetTokens(c *gin.Context) {
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    tokens, total, err := h.appService.GetTokens(c.Request.Context(), page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "tokens": tokens,
        "total":  total,
        "page":   page,
        "page_size": pageSize,
    })
}

// GetToken 获取代币详情
func (h *TokenHandler) GetToken(c *gin.Context) {
    address := c.Param("address")
    
    token, err := h.appService.GetToken(c.Request.Context(), address)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, token)
}

// RegisterToken 注册代币
func (h *TokenHandler) RegisterToken(c *gin.Context) {
    var req application.RegisterTokenRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    token, err := h.appService.RegisterToken(c.Request.Context(), &req)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, token)
}

// UpdateToken 更新代币
func (h *TokenHandler) UpdateToken(c *gin.Context) {
    address := c.Param("address")
    
    var req application.UpdateTokenRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    if err := h.appService.UpdateToken(c.Request.Context(), address, &req); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "token updated"})
}

// DeleteToken 删除代币
func (h *TokenHandler) DeleteToken(c *gin.Context) {
    address := c.Param("address")
    
    if err := h.appService.DeleteToken(c.Request.Context(), address); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "token deleted"})
}

// GetTokenPrice 获取代币价格
func (h *TokenHandler) GetTokenPrice(c *gin.Context) {
    address := c.Param("address")
    
    price, err := h.appService.GetTokenPrice(c.Request.Context(), address)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, price)
}

// GetTokenPriceHistory 获取代币历史价格
func (h *TokenHandler) GetTokenPriceHistory(c *gin.Context) {
    address := c.Param("address")
    limit, _ := strconv.Atoi(c.DefaultQuery("limit", "100"))
    
    prices, err := h.appService.GetTokenPriceHistory(c.Request.Context(), address, limit)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"prices": prices})
}

// SearchTokens 搜索代币
func (h *TokenHandler) SearchTokens(c *gin.Context) {
    keyword := c.Query("keyword")
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    tokens, total, err := h.appService.SearchTokens(c.Request.Context(), keyword, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "tokens": tokens,
        "total":  total,
        "page":   page,
        "page_size": pageSize,
    })
}

// AddToWhitelist 添加到白名单
func (h *TokenHandler) AddToWhitelist(c *gin.Context) {
    var req struct {
        Address string `json:"address" binding:"required"`
    }
    
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    if err := h.appService.AddToWhitelist(c.Request.Context(), req.Address); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "token added to whitelist"})
}

// RemoveFromWhitelist 从白名单移除
func (h *TokenHandler) RemoveFromWhitelist(c *gin.Context) {
    address := c.Param("address")
    
    if err := h.appService.RemoveFromWhitelist(c.Request.Context(), address); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "token removed from whitelist"})
}

// GetWhitelist 获取白名单
func (h *TokenHandler) GetWhitelist(c *gin.Context) {
    tokens, err := h.appService.GetWhitelist(c.Request.Context())
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"tokens": tokens})
}

// Convert 汇率转换
func (h *TokenHandler) Convert(c *gin.Context) {
    var req application.ConvertRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    result, err := h.appService.Convert(c.Request.Context(), &req)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "result": result,
    })
}
```

---

## 4. Liquidity Service 详细设计

### 4.1 领域层设计

#### 4.1.1 实体设计

```go
package entity

import (
    "time"
    "math/big"
)

// LiquidityPool 流动性池实体
type LiquidityPool struct {
    ID              uint64
    PairAddress     string
    Token0Address   string
    Token1Address   string
    Token0Symbol    string
    Token1Symbol    string
    Token0Decimals  uint8
    Token1Decimals  uint8
    Reserve0        string
    Reserve1        string
    TotalSupply     string
    FeeRate         uint64
    CreatedAt       time.Time
    UpdatedAt       time.Time
}

// LiquidityPosition 流动性仓位实体
type LiquidityPosition struct {
    ID           uint64
    PoolID       uint64
    UserID       uint64
    LPBalance    string
    Share        string
    Token0Amount string
    Token1Amount string
    CreatedAt    time.Time
    UpdatedAt    time.Time
}

// LiquidityEvent 流动性事件实体
type LiquidityEvent struct {
    ID          uint64
    PoolID      uint64
    UserID      uint64
    EventType   LiquidityEventType
    Amount0     string
    Amount1     string
    LPAmount    string
    TxHash      string
    BlockNumber uint64
    CreatedAt   time.Time
}

// LiquidityEventType 流动性事件类型
type LiquidityEventType int

const (
    LiquidityEventTypeAdd    LiquidityEventType = 0
    LiquidityEventTypeRemove  LiquidityEventType = 1
    LiquidityEventTypeSwap   LiquidityEventType = 2
)

// PoolStatistics 流动性池统计
type PoolStatistics struct {
    PoolID          uint64
    TotalVolume24h  string
    TotalVolume7d   string
    TotalVolume30d  string
    TotalFees24h    string
    TotalFees7d     string
    TotalFees30d    string
    APY             string
    TVL             string
    TxCount24h      uint64
    TxCount7d       uint64
    TxCount30d      uint64
    UpdatedAt       time.Time
}
```

#### 4.1.2 仓储接口设计

```go
package repository

import (
    "context"
    "defipro-backend/internal/liquidity-service/domain/entity"
)

// LiquidityPoolRepository 流动性池仓储接口
type LiquidityPoolRepository interface {
    // Create 创建流动性池
    Create(ctx context.Context, pool *entity.LiquidityPool) error
    
    // FindByID 根据ID查找流动性池
    FindByID(ctx context.Context, id uint64) (*entity.LiquidityPool, error)
    
    // FindByPairAddress 根据交易对地址查找流动性池
    FindByPairAddress(ctx context.Context, pairAddress string) (*entity.LiquidityPool, error)
    
    // FindByTokenPair 根据代币对查找流动性池
    FindByTokenPair(ctx context.Context, token0Address, token1Address string) (*entity.LiquidityPool, error)
    
    // Update 更新流动性池
    Update(ctx context.Context, pool *entity.LiquidityPool) error
    
    // Delete 删除流动性池
    Delete(ctx context.Context, id uint64) error
    
    // List 分页查询流动性池列表
    List(ctx context.Context, page, pageSize int) ([]*entity.LiquidityPool, int64, error)
    
    // GetTopPoolsByTVL 获取TVL排名前N的流动性池
    GetTopPoolsByTVL(ctx context.Context, limit int) ([]*entity.LiquidityPool, error)
    
    // GetTopPoolsByVolume 获取交易量排名前N的流动性池
    GetTopPoolsByVolume(ctx context.Context, limit int) ([]*entity.LiquidityPool, error)
}

// LiquidityPositionRepository 流动性仓位仓储接口
type LiquidityPositionRepository interface {
    // Create 创建流动性仓位
    Create(ctx context.Context, position *entity.LiquidityPosition) error
    
    // FindByID 根据ID查找流动性仓位
    FindByID(ctx context.Context, id uint64) (*entity.LiquidityPosition, error)
    
    // FindByUserID 根据用户ID查找流动性仓位列表
    FindByUserID(ctx context.Context, userID uint64) ([]*entity.LiquidityPosition, error)
    
    // FindByPoolID 根据流动性池ID查找仓位列表
    FindByPoolID(ctx context.Context, poolID uint64) ([]*entity.LiquidityPosition, error)
    
    // FindByUserAndPool 根据用户ID和流动性池ID查找仓位
    FindByUserAndPool(ctx context.Context, userID, poolID uint64) (*entity.LiquidityPosition, error)
    
    // Update 更新流动性仓位
    Update(ctx context.Context, position *entity.LiquidityPosition) error
    
    // Delete 删除流动性仓位
    Delete(ctx context.Context, id uint64) error
    
    // UpdatePosition 更新仓位余额
    UpdatePosition(ctx context.Context, positionID uint64, lpBalance, share, token0Amount, token1Amount string) error
}

// LiquidityEventRepository 流动性事件仓储接口
type LiquidityEventRepository interface {
    // Create 创建流动性事件
    Create(ctx context.Context, event *entity.LiquidityEvent) error
    
    // FindByID 根据ID查找流动性事件
    FindByID(ctx context.Context, id uint64) (*entity.LiquidityEvent, error)
    
    // FindByPoolID 根据流动性池ID查找事件列表
    FindByPoolID(ctx context.Context, poolID uint64, page, pageSize int) ([]*entity.LiquidityEvent, int64, error)
    
    // FindByUserID 根据用户ID查找事件列表
    FindByUserID(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.LiquidityEvent, int64, error)
    
    // FindByTxHash 根据交易哈希查找事件
    FindByTxHash(ctx context.Context, txHash string) (*entity.LiquidityEvent, error)
    
    // Delete 删除流动性事件
    Delete(ctx context.Context, id uint64) error
    
    // DeleteOld 删除旧事件
    DeleteOld(ctx context.Context, beforeTime time.Time) error
}

// PoolStatisticsRepository 流动性池统计仓储接口
type PoolStatisticsRepository interface {
    // Create 创建统计数据
    Create(ctx context.Context, statistics *entity.PoolStatistics) error
    
    // FindByPoolID 根据流动性池ID查找统计数据
    FindByPoolID(ctx context.Context, poolID uint64) (*entity.PoolStatistics, error)
    
    // Update 更新统计数据
    Update(ctx context.Context, statistics *entity.PoolStatistics) error
    
    // Delete 删除统计数据
    Delete(ctx context.Context, poolID uint64) error
    
    // UpdateDailyStats 更新每日统计数据
    UpdateDailyStats(ctx context.Context, poolID uint64, volume24h, fees24h string, txCount24h uint64) error
}
```

#### 4.1.3 领域服务设计

```go
package service

import (
    "context"
    "errors"
    "defipro-backend/internal/liquidity-service/domain/entity"
    "defipro-backend/internal/liquidity-service/domain/repository"
    "math/big"
)

var (
    ErrPoolNotFound      = errors.New("pool not found")
    ErrPoolExists        = errors.New("pool already exists")
    ErrInvalidAmount     = errors.New("invalid amount")
    ErrInsufficientLiquidity = errors.New("insufficient liquidity")
)

// LiquidityPoolDomainService 流动性池领域服务
type LiquidityPoolDomainService struct {
    poolRepo repository.LiquidityPoolRepository
    positionRepo repository.LiquidityPositionRepository
    eventRepo repository.LiquidityEventRepository
}

// NewLiquidityPoolDomainService 创建流动性池领域服务
func NewLiquidityPoolDomainService(
    poolRepo repository.LiquidityPoolRepository,
    positionRepo repository.LiquidityPositionRepository,
    eventRepo repository.LiquidityEventRepository,
) *LiquidityPoolDomainService {
    return &LiquidityPoolDomainService{
        poolRepo: poolRepo,
        positionRepo: positionRepo,
        eventRepo: eventRepo,
    }
}

// CreatePool 创建流动性池
func (s *LiquidityPoolDomainService) CreatePool(
    ctx context.Context,
    pairAddress string,
    token0Address, token1Address string,
    token0Symbol, token1Symbol string,
    token0Decimals, token1Decimals uint8,
    feeRate uint64,
) (*entity.LiquidityPool, error) {
    // 检查流动性池是否已存在
    existingPool, err := s.poolRepo.FindByTokenPair(ctx, token0Address, token1Address)
    if err == nil && existingPool != nil {
        return nil, ErrPoolExists
    }
    
    // 创建流动性池
    pool := &entity.LiquidityPool{
        PairAddress:    pairAddress,
        Token0Address:  token0Address,
        Token1Address:  token1Address,
        Token0Symbol:   token0Symbol,
        Token1Symbol:   token1Symbol,
        Token0Decimals: token0Decimals,
        Token1Decimals: token1Decimals,
        Reserve0:       "0",
        Reserve1:       "0",
        TotalSupply:    "0",
        FeeRate:        feeRate,
    }
    
    if err := s.poolRepo.Create(ctx, pool); err != nil {
        return nil, err
    }
    
    return pool, nil
}

// UpdateReserves 更新储备量
func (s *LiquidityPoolDomainService) UpdateReserves(
    ctx context.Context,
    poolID uint64,
    reserve0, reserve1, totalSupply string,
) error {
    pool, err := s.poolRepo.FindByID(ctx, poolID)
    if err != nil {
        return ErrPoolNotFound
    }
    
    pool.Reserve0 = reserve0
    pool.Reserve1 = reserve1
    pool.TotalSupply = totalSupply
    
    return s.poolRepo.Update(ctx, pool)
}

// AddLiquidity 添加流动性
func (s *LiquidityPoolDomainService) AddLiquidity(
    ctx context.Context,
    poolID uint64,
    userID uint64,
    amount0, amount1 string,
    lpAmount string,
    txHash string,
    blockNumber uint64,
) (*entity.LiquidityPosition, error) {
    pool, err := s.poolRepo.FindByID(ctx, poolID)
    if err != nil {
        return nil, ErrPoolNotFound
    }
    
    // 查找或创建仓位
    position, err := s.positionRepo.FindByUserAndPool(ctx, userID, poolID)
    if err != nil {
        // 创建新仓位
        position = &entity.LiquidityPosition{
            PoolID:       poolID,
            UserID:      userID,
            LPBalance:   lpAmount,
            Share:       lpAmount,
            Token0Amount: amount0,
            Token1Amount: amount1,
        }
        if err := s.positionRepo.Create(ctx, position); err != nil {
            return nil, err
        }
    } else {
        // 更新现有仓位
        newLPBalance := new(big.Int)
        oldLPBalance, _ := new(big.Int).SetString(position.LPBalance, 10)
        newLPAmount, _ := new(big.Int).SetString(lpAmount, 10)
        newLPBalance.Add(oldLPBalance, newLPAmount)
        
        newToken0Amount := new(big.Int)
        oldToken0Amount, _ := new(big.Int).SetString(position.Token0Amount, 10)
        newAmount0, _ := new(big.Int).SetString(amount0, 10)
        newToken0Amount.Add(oldToken0Amount, newAmount0)
        
        newToken1Amount := new(big.Int)
        oldToken1Amount, _ := new(big.Int).SetString(position.Token1Amount, 10)
        newAmount1, _ := new(big.Int).SetString(amount1, 10)
        newToken1Amount.Add(oldToken1Amount, newAmount1)
        
        if err := s.positionRepo.UpdatePosition(ctx, position.ID, newLPBalance.String(), newLPBalance.String(), newToken0Amount.String(), newToken1Amount.String()); err != nil {
            return nil, err
        }
    }
    
    // 创建流动性事件
    event := &entity.LiquidityEvent{
        PoolID:      poolID,
        UserID:      userID,
        EventType:   entity.LiquidityEventTypeAdd,
        Amount0:     amount0,
        Amount1:     amount1,
        LPAmount:    lpAmount,
        TxHash:      txHash,
        BlockNumber: blockNumber,
    }
    
    if err := s.eventRepo.Create(ctx, event); err != nil {
        return nil, err
    }
    
    return position, nil
}

// RemoveLiquidity 移除流动性
func (s *LiquidityPoolDomainService) RemoveLiquidity(
    ctx context.Context,
    poolID uint64,
    userID uint64,
    lpAmount string,
    amount0, amount1 string,
    txHash string,
    blockNumber uint64,
) error {
    position, err := s.positionRepo.FindByUserAndPool(ctx, userID, poolID)
    if err != nil {
        return errors.New("position not found")
    }
    
    // 检查LP余额是否足够
    lpBalance, _ := new(big.Int).SetString(position.LPBalance, 10)
    removeLP, _ := new(big.Int).SetString(lpAmount, 10)
    if lpBalance.Cmp(removeLP) < 0 {
        return ErrInsufficientLiquidity
    }
    
    // 更新仓位
    newLPBalance := new(big.Int).Sub(lpBalance, removeLP)
    newToken0Amount := new(big.Int)
    oldToken0Amount, _ := new(big.Int).SetString(position.Token0Amount, 10)
    removeAmount0, _ := new(big.Int).SetString(amount0, 10)
    newToken0Amount.Sub(oldToken0Amount, removeAmount0)
    
    newToken1Amount := new(big.Int)
    oldToken1Amount, _ := new(big.Int).SetString(position.Token1Amount, 10)
    removeAmount1, _ := new(big.Int).SetString(amount1, 10)
    newToken1Amount.Sub(oldToken1Amount, removeAmount1)
    
    if err := s.positionRepo.UpdatePosition(ctx, position.ID, newLPBalance.String(), newLPBalance.String(), newToken0Amount.String(), newToken1Amount.String()); err != nil {
        return err
    }
    
    // 创建流动性事件
    event := &entity.LiquidityEvent{
        PoolID:      poolID,
        UserID:      userID,
        EventType:   entity.LiquidityEventTypeRemove,
        Amount0:     amount0,
        Amount1:     amount1,
        LPAmount:    lpAmount,
        TxHash:      txHash,
        BlockNumber: blockNumber,
    }
    
    return s.eventRepo.Create(ctx, event)
}

// CalculateShare 计算份额
func (s *LiquidityPoolDomainService) CalculateShare(
    ctx context.Context,
    poolID uint64,
    lpAmount string,
) (string, error) {
    pool, err := s.poolRepo.FindByID(ctx, poolID)
    if err != nil {
        return "", ErrPoolNotFound
    }
    
    totalSupply, _ := new(big.Int).SetString(pool.TotalSupply, 10)
    lpBalance, _ := new(big.Int).SetString(lpAmount, 10)
    
    if totalSupply.Cmp(big.NewInt(0)) == 0 {
        return lpAmount, nil
    }
    
    share := new(big.Float).Quo(
        new(big.Float).SetInt(lpBalance),
        new(big.Float).SetInt(totalSupply),
    )
    
    return share.Text('f', 18), nil
}

// CalculateAPY 计算APY
func (s *LiquidityPoolDomainService) CalculateAPY(
    ctx context.Context,
    poolID uint64,
) (string, error) {
    // 这里需要从统计数据中获取手续费收入和TVL
    // APY = (年化手续费收入 / TVL) * 100
    // 简化实现，实际需要更复杂的计算
    return "0", nil
}
```

### 4.2 应用层设计

#### 4.2.1 应用服务设计

```go
package application

import (
    "context"
    "defipro-backend/internal/liquidity-service/domain/entity"
    "defipro-backend/internal/liquidity-service/domain/repository"
    "defipro-backend/internal/liquidity-service/domain/service"
)

// LiquidityApplicationService 流动性应用服务
type LiquidityApplicationService struct {
    poolDomainService *service.LiquidityPoolDomainService
    poolRepo repository.LiquidityPoolRepository
    positionRepo repository.LiquidityPositionRepository
    eventRepo repository.LiquidityEventRepository
    statisticsRepo repository.PoolStatisticsRepository
}

// NewLiquidityApplicationService 创建流动性应用服务
func NewLiquidityApplicationService(
    poolRepo repository.LiquidityPoolRepository,
    positionRepo repository.LiquidityPositionRepository,
    eventRepo repository.LiquidityEventRepository,
    statisticsRepo repository.PoolStatisticsRepository,
) *LiquidityApplicationService {
    return &LiquidityApplicationService{
        poolDomainService: service.NewLiquidityPoolDomainService(poolRepo, positionRepo, eventRepo),
        poolRepo: poolRepo,
        positionRepo: positionRepo,
        eventRepo: eventRepo,
        statisticsRepo: statisticsRepo,
    }
}

// GetPool 获取流动性池详情
func (s *LiquidityApplicationService) GetPool(ctx context.Context, poolID uint64) (*entity.LiquidityPool, error) {
    return s.poolRepo.FindByID(ctx, poolID)
}

// GetPoolByPair 根据代币对获取流动性池
func (s *LiquidityApplicationService) GetPoolByPair(ctx context.Context, token0Address, token1Address string) (*entity.LiquidityPool, error) {
    return s.poolRepo.FindByTokenPair(ctx, token0Address, token1Address)
}

// ListPools 获取流动性池列表
func (s *LiquidityApplicationService) ListPools(ctx context.Context, page, pageSize int) ([]*entity.LiquidityPool, int64, error) {
    return s.poolRepo.List(ctx, page, pageSize)
}

// GetTopPoolsByTVL 获取TVL排名前N的流动性池
func (s *LiquidityApplicationService) GetTopPoolsByTVL(ctx context.Context, limit int) ([]*entity.LiquidityPool, error) {
    return s.poolRepo.GetTopPoolsByTVL(ctx, limit)
}

// GetTopPoolsByVolume 获取交易量排名前N的流动性池
func (s *LiquidityApplicationService) GetTopPoolsByVolume(ctx context.Context, limit int) ([]*entity.LiquidityPool, error) {
    return s.poolRepo.GetTopPoolsByVolume(ctx, limit)
}

// CreatePoolRequest 创建流动性池请求
type CreatePoolRequest struct {
    PairAddress     string `json:"pair_address" binding:"required"`
    Token0Address   string `json:"token0_address" binding:"required"`
    Token1Address   string `json:"token1_address" binding:"required"`
    Token0Symbol    string `json:"token0_symbol" binding:"required"`
    Token1Symbol    string `json:"token1_symbol" binding:"required"`
    Token0Decimals  uint8  `json:"token0_decimals" binding:"required"`
    Token1Decimals  uint8  `json:"token1_decimals" binding:"required"`
    FeeRate         uint64 `json:"fee_rate" binding:"required"`
}

// CreatePool 创建流动性池
func (s *LiquidityApplicationService) CreatePool(ctx context.Context, req *CreatePoolRequest) (*entity.LiquidityPool, error) {
    return s.poolDomainService.CreatePool(
        ctx,
        req.PairAddress,
        req.Token0Address,
        req.Token1Address,
        req.Token0Symbol,
        req.Token1Symbol,
        req.Token0Decimals,
        req.Token1Decimals,
        req.FeeRate,
    )
}

// AddLiquidityRequest 添加流动性请求
type AddLiquidityRequest struct {
    PoolID      uint64 `json:"pool_id" binding:"required"`
    UserID      uint64 `json:"user_id" binding:"required"`
    Amount0     string `json:"amount0" binding:"required"`
    Amount1     string `json:"amount1" binding:"required"`
    LPAmount    string `json:"lp_amount" binding:"required"`
    TxHash      string `json:"tx_hash" binding:"required"`
    BlockNumber uint64 `json:"block_number" binding:"required"`
}

// AddLiquidity 添加流动性
func (s *LiquidityApplicationService) AddLiquidity(ctx context.Context, req *AddLiquidityRequest) (*entity.LiquidityPosition, error) {
    return s.poolDomainService.AddLiquidity(
        ctx,
        req.PoolID,
        req.UserID,
        req.Amount0,
        req.Amount1,
        req.LPAmount,
        req.TxHash,
        req.BlockNumber,
    )
}

// RemoveLiquidityRequest 移除流动性请求
type RemoveLiquidityRequest struct {
    PoolID      uint64 `json:"pool_id" binding:"required"`
    UserID      uint64 `json:"user_id" binding:"required"`
    LPAmount    string `json:"lp_amount" binding:"required"`
    Amount0     string `json:"amount0" binding:"required"`
    Amount1     string `json:"amount1" binding:"required"`
    TxHash      string `json:"tx_hash" binding:"required"`
    BlockNumber uint64 `json:"block_number" binding:"required"`
}

// RemoveLiquidity 移除流动性
func (s *LiquidityApplicationService) RemoveLiquidity(ctx context.Context, req *RemoveLiquidityRequest) error {
    return s.poolDomainService.RemoveLiquidity(
        ctx,
        req.PoolID,
        req.UserID,
        req.LPAmount,
        req.Amount0,
        req.Amount1,
        req.TxHash,
        req.BlockNumber,
    )
}

// GetUserPositions 获取用户流动性仓位列表
func (s *LiquidityApplicationService) GetUserPositions(ctx context.Context, userID uint64) ([]*entity.LiquidityPosition, error) {
    return s.positionRepo.FindByUserID(ctx, userID)
}

// GetPoolPositions 获取流动性池仓位列表
func (s *LiquidityApplicationService) GetPoolPositions(ctx context.Context, poolID uint64) ([]*entity.LiquidityPosition, error) {
    return s.positionRepo.FindByPoolID(ctx, poolID)
}

// GetPosition 获取流动性仓位详情
func (s *LiquidityApplicationService) GetPosition(ctx context.Context, positionID uint64) (*entity.LiquidityPosition, error) {
    return s.positionRepo.FindByID(ctx, positionID)
}

// GetPoolEvents 获取流动性池事件列表
func (s *LiquidityApplicationService) GetPoolEvents(ctx context.Context, poolID uint64, page, pageSize int) ([]*entity.LiquidityEvent, int64, error) {
    return s.eventRepo.FindByPoolID(ctx, poolID, page, pageSize)
}

// GetUserEvents 获取用户流动性事件列表
func (s *LiquidityApplicationService) GetUserEvents(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.LiquidityEvent, int64, error) {
    return s.eventRepo.FindByUserID(ctx, userID, page, pageSize)
}

// GetEventByTxHash 根据交易哈希获取事件
func (s *LiquidityApplicationService) GetEventByTxHash(ctx context.Context, txHash string) (*entity.LiquidityEvent, error) {
    return s.eventRepo.FindByTxHash(ctx, txHash)
}

// GetPoolStatistics 获取流动性池统计数据
func (s *LiquidityApplicationService) GetPoolStatistics(ctx context.Context, poolID uint64) (*entity.PoolStatistics, error) {
    return s.statisticsRepo.FindByPoolID(ctx, poolID)
}

// CalculateShare 计算份额
func (s *LiquidityApplicationService) CalculateShare(ctx context.Context, poolID uint64, lpAmount string) (string, error) {
    return s.poolDomainService.CalculateShare(ctx, poolID, lpAmount)
}

// CalculateAPY 计算APY
func (s *LiquidityApplicationService) CalculateAPY(ctx context.Context, poolID uint64) (string, error) {
    return s.poolDomainService.CalculateAPY(ctx, poolID)
}
```

### 4.3 基础设施层设计

#### 4.3.1 数据持久化

```go
package persistence

import (
    "context"
    "defipro-backend/internal/liquidity-service/domain/entity"
    "defipro-backend/internal/liquidity-service/domain/repository"
    "gorm.io/gorm"
)

// LiquidityPoolRepositoryImpl 流动性池仓储实现
type LiquidityPoolRepositoryImpl struct {
    db *gorm.DB
}

// NewLiquidityPoolRepository 创建流动性池仓储
func NewLiquidityPoolRepository(db *gorm.DB) repository.LiquidityPoolRepository {
    return &LiquidityPoolRepositoryImpl{db: db}
}

// Create 创建流动性池
func (r *LiquidityPoolRepositoryImpl) Create(ctx context.Context, pool *entity.LiquidityPool) error {
    return r.db.WithContext(ctx).Create(pool).Error
}

// FindByID 根据ID查找流动性池
func (r *LiquidityPoolRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.LiquidityPool, error) {
    var pool entity.LiquidityPool
    err := r.db.WithContext(ctx).Where("id = ?", id).First(&pool).Error
    if err != nil {
        return nil, err
    }
    return &pool, nil
}

// FindByPairAddress 根据交易对地址查找流动性池
func (r *LiquidityPoolRepositoryImpl) FindByPairAddress(ctx context.Context, pairAddress string) (*entity.LiquidityPool, error) {
    var pool entity.LiquidityPool
    err := r.db.WithContext(ctx).Where("pair_address = ?", pairAddress).First(&pool).Error
    if err != nil {
        return nil, err
    }
    return &pool, nil
}

// FindByTokenPair 根据代币对查找流动性池
func (r *LiquidityPoolRepositoryImpl) FindByTokenPair(ctx context.Context, token0Address, token1Address string) (*entity.LiquidityPool, error) {
    var pool entity.LiquidityPool
    err := r.db.WithContext(ctx).Where("(token0_address = ? AND token1_address = ?) OR (token0_address = ? AND token1_address = ?)", 
        token0Address, token1Address, token1Address, token0Address).First(&pool).Error
    if err != nil {
        return nil, err
    }
    return &pool, nil
}

// Update 更新流动性池
func (r *LiquidityPoolRepositoryImpl) Update(ctx context.Context, pool *entity.LiquidityPool) error {
    return r.db.WithContext(ctx).Save(pool).Error
}

// Delete 删除流动性池
func (r *LiquidityPoolRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Where("id = ?", id).Delete(&entity.LiquidityPool{}).Error
}

// List 分页查询流动性池列表
func (r *LiquidityPoolRepositoryImpl) List(ctx context.Context, page, pageSize int) ([]*entity.LiquidityPool, int64, error) {
    var pools []*entity.LiquidityPool
    var total int64
    
    offset := (page - 1) * pageSize
    
    if err := r.db.WithContext(ctx).Model(&entity.LiquidityPool{}).Count(&total).Error; err != nil {
        return nil, 0, err
    }
    
    if err := r.db.WithContext(ctx).Offset(offset).Limit(pageSize).Find(&pools).Error; err != nil {
        return nil, 0, err
    }
    
    return pools, total, nil
}

// GetTopPoolsByTVL 获取TVL排名前N的流动性池
func (r *LiquidityPoolRepositoryImpl) GetTopPoolsByTVL(ctx context.Context, limit int) ([]*entity.LiquidityPool, error) {
    var pools []*entity.LiquidityPool
    err := r.db.WithContext(ctx).Order("(reserve0 + reserve1) DESC").Limit(limit).Find(&pools).Error
    if err != nil {
        return nil, err
    }
    return pools, nil
}

// GetTopPoolsByVolume 获取交易量排名前N的流动性池
func (r *LiquidityPoolRepositoryImpl) GetTopPoolsByVolume(ctx context.Context, limit int) ([]*entity.LiquidityPool, error) {
    // 这里需要关联统计数据表
    var pools []*entity.LiquidityPool
    err := r.db.WithContext(ctx).Order("id DESC").Limit(limit).Find(&pools).Error
    if err != nil {
        return nil, err
    }
    return pools, nil
}

// LiquidityPositionRepositoryImpl 流动性仓位仓储实现
type LiquidityPositionRepositoryImpl struct {
    db *gorm.DB
}

// NewLiquidityPositionRepository 创建流动性仓位仓储
func NewLiquidityPositionRepository(db *gorm.DB) repository.LiquidityPositionRepository {
    return &LiquidityPositionRepositoryImpl{db: db}
}

// Create 创建流动性仓位
func (r *LiquidityPositionRepositoryImpl) Create(ctx context.Context, position *entity.LiquidityPosition) error {
    return r.db.WithContext(ctx).Create(position).Error
}

// FindByID 根据ID查找流动性仓位
func (r *LiquidityPositionRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.LiquidityPosition, error) {
    var position entity.LiquidityPosition
    err := r.db.WithContext(ctx).Where("id = ?", id).First(&position).Error
    if err != nil {
        return nil, err
    }
    return &position, nil
}

// FindByUserID 根据用户ID查找流动性仓位列表
func (r *LiquidityPositionRepositoryImpl) FindByUserID(ctx context.Context, userID uint64) ([]*entity.LiquidityPosition, error) {
    var positions []*entity.LiquidityPosition
    err := r.db.WithContext(ctx).Where("user_id = ?", userID).Find(&positions).Error
    if err != nil {
        return nil, err
    }
    return positions, nil
}

// FindByPoolID 根据流动性池ID查找仓位列表
func (r *LiquidityPositionRepositoryImpl) FindByPoolID(ctx context.Context, poolID uint64) ([]*entity.LiquidityPosition, error) {
    var positions []*entity.LiquidityPosition
    err := r.db.WithContext(ctx).Where("pool_id = ?", poolID).Find(&positions).Error
    if err != nil {
        return nil, err
    }
    return positions, nil
}

// FindByUserAndPool 根据用户ID和流动性池ID查找仓位
func (r *LiquidityPositionRepositoryImpl) FindByUserAndPool(ctx context.Context, userID, poolID uint64) (*entity.LiquidityPosition, error) {
    var position entity.LiquidityPosition
    err := r.db.WithContext(ctx).Where("user_id = ? AND pool_id = ?", userID, poolID).First(&position).Error
    if err != nil {
        return nil, err
    }
    return &position, nil
}

// Update 更新流动性仓位
func (r *LiquidityPositionRepositoryImpl) Update(ctx context.Context, position *entity.LiquidityPosition) error {
    return r.db.WithContext(ctx).Save(position).Error
}

// Delete 删除流动性仓位
func (r *LiquidityPositionRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Where("id = ?", id).Delete(&entity.LiquidityPosition{}).Error
}

// UpdatePosition 更新仓位余额
func (r *LiquidityPositionRepositoryImpl) UpdatePosition(ctx context.Context, positionID uint64, lpBalance, share, token0Amount, token1Amount string) error {
    return r.db.WithContext(ctx).Model(&entity.LiquidityPosition{}).Where("id = ?", positionID).Updates(map[string]interface{}{
        "lp_balance":    lpBalance,
        "share":         share,
        "token0_amount": token0Amount,
        "token1_amount": token1Amount,
    }).Error
}

// LiquidityEventRepositoryImpl 流动性事件仓储实现
type LiquidityEventRepositoryImpl struct {
    db *gorm.DB
}

// NewLiquidityEventRepository 创建流动性事件仓储
func NewLiquidityEventRepository(db *gorm.DB) repository.LiquidityEventRepository {
    return &LiquidityEventRepositoryImpl{db: db}
}

// Create 创建流动性事件
func (r *LiquidityEventRepositoryImpl) Create(ctx context.Context, event *entity.LiquidityEvent) error {
    return r.db.WithContext(ctx).Create(event).Error
}

// FindByID 根据ID查找流动性事件
func (r *LiquidityEventRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.LiquidityEvent, error) {
    var event entity.LiquidityEvent
    err := r.db.WithContext(ctx).Where("id = ?", id).First(&event).Error
    if err != nil {
        return nil, err
    }
    return &event, nil
}

// FindByPoolID 根据流动性池ID查找事件列表
func (r *LiquidityEventRepositoryImpl) FindByPoolID(ctx context.Context, poolID uint64, page, pageSize int) ([]*entity.LiquidityEvent, int64, error) {
    var events []*entity.LiquidityEvent
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.LiquidityEvent{}).Where("pool_id = ?", poolID)
    
    if err := query.Count(&total).Error; err != nil {
        return nil, 0, err
    }
    
    if err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&events).Error; err != nil {
        return nil, 0, err
    }
    
    return events, total, nil
}

// FindByUserID 根据用户ID查找事件列表
func (r *LiquidityEventRepositoryImpl) FindByUserID(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.LiquidityEvent, int64, error) {
    var events []*entity.LiquidityEvent
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.LiquidityEvent{}).Where("user_id = ?", userID)
    
    if err := query.Count(&total).Error; err != nil {
        return nil, 0, err
    }
    
    if err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&events).Error; err != nil {
        return nil, 0, err
    }
    
    return events, total, nil
}

// FindByTxHash 根据交易哈希查找事件
func (r *LiquidityEventRepositoryImpl) FindByTxHash(ctx context.Context, txHash string) (*entity.LiquidityEvent, error) {
    var event entity.LiquidityEvent
    err := r.db.WithContext(ctx).Where("tx_hash = ?", txHash).First(&event).Error
    if err != nil {
        return nil, err
    }
    return &event, nil
}

// Delete 删除流动性事件
func (r *LiquidityEventRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Where("id = ?", id).Delete(&entity.LiquidityEvent{}).Error
}

// DeleteOld 删除旧事件
func (r *LiquidityEventRepositoryImpl) DeleteOld(ctx context.Context, beforeTime time.Time) error {
    return r.db.WithContext(ctx).Where("created_at < ?", beforeTime).Delete(&entity.LiquidityEvent{}).Error
}

// PoolStatisticsRepositoryImpl 流动性池统计仓储实现
type PoolStatisticsRepositoryImpl struct {
    db *gorm.DB
}

// NewPoolStatisticsRepository 创建流动性池统计仓储
func NewPoolStatisticsRepository(db *gorm.DB) repository.PoolStatisticsRepository {
    return &PoolStatisticsRepositoryImpl{db: db}
}

// Create 创建统计数据
func (r *PoolStatisticsRepositoryImpl) Create(ctx context.Context, statistics *entity.PoolStatistics) error {
    return r.db.WithContext(ctx).Create(statistics).Error
}

// FindByPoolID 根据流动性池ID查找统计数据
func (r *PoolStatisticsRepositoryImpl) FindByPoolID(ctx context.Context, poolID uint64) (*entity.PoolStatistics, error) {
    var statistics entity.PoolStatistics
    err := r.db.WithContext(ctx).Where("pool_id = ?", poolID).First(&statistics).Error
    if err != nil {
        return nil, err
    }
    return &statistics, nil
}

// Update 更新统计数据
func (r *PoolStatisticsRepositoryImpl) Update(ctx context.Context, statistics *entity.PoolStatistics) error {
    return r.db.WithContext(ctx).Save(statistics).Error
}

// Delete 删除统计数据
func (r *PoolStatisticsRepositoryImpl) Delete(ctx context.Context, poolID uint64) error {
    return r.db.WithContext(ctx).Where("pool_id = ?", poolID).Delete(&entity.PoolStatistics{}).Error
}

// UpdateDailyStats 更新每日统计数据
func (r *PoolStatisticsRepositoryImpl) UpdateDailyStats(ctx context.Context, poolID uint64, volume24h, fees24h string, txCount24h uint64) error {
    return r.db.WithContext(ctx).Model(&entity.PoolStatistics{}).Where("pool_id = ?", poolID).Updates(map[string]interface{}{
        "total_volume_24h": volume24h,
        "total_fees_24h":   fees24h,
        "tx_count_24h":     txCount24h,
    }).Error
}
```

### 4.4 API层设计

#### 4.4.1 HTTP处理器

```go
package api

import (
    "defipro-backend/internal/liquidity-service/application"
    "github.com/gin-gonic/gin"
    "net/http"
    "strconv"
)

// LiquidityHandler 流动性处理器
type LiquidityHandler struct {
    appService *application.LiquidityApplicationService
}

// NewLiquidityHandler 创建流动性处理器
func NewLiquidityHandler(appService *application.LiquidityApplicationService) *LiquidityHandler {
    return &LiquidityHandler{appService: appService}
}

// RegisterRoutes 注册路由
func (h *LiquidityHandler) RegisterRoutes(router *gin.Engine) {
    api := router.Group("/api/v1/liquidity")
    {
        // 流动性池相关
        api.GET("/pools", h.ListPools)
        api.GET("/pools/:id", h.GetPool)
        api.GET("/pools/pair", h.GetPoolByPair)
        api.POST("/pools", h.CreatePool)
        api.GET("/pools/top/tvl", h.GetTopPoolsByTVL)
        api.GET("/pools/top/volume", h.GetTopPoolsByVolume)
        
        // 流动性仓位相关
        api.GET("/positions", h.GetUserPositions)
        api.GET("/positions/:id", h.GetPosition)
        api.GET("/pools/:poolId/positions", h.GetPoolPositions)
        api.POST("/positions/add", h.AddLiquidity)
        api.POST("/positions/remove", h.RemoveLiquidity)
        
        // 流动性事件相关
        api.GET("/pools/:poolId/events", h.GetPoolEvents)
        api.GET("/events", h.GetUserEvents)
        api.GET("/events/tx/:txHash", h.GetEventByTxHash)
        
        // 统计数据相关
        api.GET("/pools/:poolId/statistics", h.GetPoolStatistics)
        api.GET("/pools/:poolId/share", h.CalculateShare)
        api.GET("/pools/:poolId/apy", h.CalculateAPY)
    }
}

// ListPools 获取流动性池列表
func (h *LiquidityHandler) ListPools(c *gin.Context) {
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    pools, total, err := h.appService.ListPools(c.Request.Context(), page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "pools":     pools,
        "total":     total,
        "page":      page,
        "page_size": pageSize,
    })
}

// GetPool 获取流动性池详情
func (h *LiquidityHandler) GetPool(c *gin.Context) {
    poolID, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid pool id"})
        return
    }
    
    pool, err := h.appService.GetPool(c.Request.Context(), poolID)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, pool)
}

// GetPoolByPair 根据代币对获取流动性池
func (h *LiquidityHandler) GetPoolByPair(c *gin.Context) {
    token0Address := c.Query("token0")
    token1Address := c.Query("token1")
    
    if token0Address == "" || token1Address == "" {
        c.JSON(http.StatusBadRequest, gin.H{"error": "token0 and token1 are required"})
        return
    }
    
    pool, err := h.appService.GetPoolByPair(c.Request.Context(), token0Address, token1Address)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, pool)
}

// CreatePool 创建流动性池
func (h *LiquidityHandler) CreatePool(c *gin.Context) {
    var req application.CreatePoolRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    pool, err := h.appService.CreatePool(c.Request.Context(), &req)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, pool)
}

// GetTopPoolsByTVL 获取TVL排名前N的流动性池
func (h *LiquidityHandler) GetTopPoolsByTVL(c *gin.Context) {
    limit, _ := strconv.Atoi(c.DefaultQuery("limit", "10"))
    
    pools, err := h.appService.GetTopPoolsByTVL(c.Request.Context(), limit)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"pools": pools})
}

// GetTopPoolsByVolume 获取交易量排名前N的流动性池
func (h *LiquidityHandler) GetTopPoolsByVolume(c *gin.Context) {
    limit, _ := strconv.Atoi(c.DefaultQuery("limit", "10"))
    
    pools, err := h.appService.GetTopPoolsByVolume(c.Request.Context(), limit)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"pools": pools})
}

// GetUserPositions 获取用户流动性仓位列表
func (h *LiquidityHandler) GetUserPositions(c *gin.Context) {
    userID, err := strconv.ParseUint(c.Query("user_id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid user id"})
        return
    }
    
    positions, err := h.appService.GetUserPositions(c.Request.Context(), userID)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"positions": positions})
}

// GetPosition 获取流动性仓位详情
func (h *LiquidityHandler) GetPosition(c *gin.Context) {
    positionID, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid position id"})
        return
    }
    
    position, err := h.appService.GetPosition(c.Request.Context(), positionID)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, position)
}

// GetPoolPositions 获取流动性池仓位列表
func (h *LiquidityHandler) GetPoolPositions(c *gin.Context) {
    poolID, err := strconv.ParseUint(c.Param("poolId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid pool id"})
        return
    }
    
    positions, err := h.appService.GetPoolPositions(c.Request.Context(), poolID)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"positions": positions})
}

// AddLiquidity 添加流动性
func (h *LiquidityHandler) AddLiquidity(c *gin.Context) {
    var req application.AddLiquidityRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    position, err := h.appService.AddLiquidity(c.Request.Context(), &req)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, position)
}

// RemoveLiquidity 移除流动性
func (h *LiquidityHandler) RemoveLiquidity(c *gin.Context) {
    var req application.RemoveLiquidityRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    if err := h.appService.RemoveLiquidity(c.Request.Context(), &req); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "liquidity removed successfully"})
}

// GetPoolEvents 获取流动性池事件列表
func (h *LiquidityHandler) GetPoolEvents(c *gin.Context) {
    poolID, err := strconv.ParseUint(c.Param("poolId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid pool id"})
        return
    }
    
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    events, total, err := h.appService.GetPoolEvents(c.Request.Context(), poolID, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "events":     events,
        "total":      total,
        "page":       page,
        "page_size":  pageSize,
    })
}

// GetUserEvents 获取用户流动性事件列表
func (h *LiquidityHandler) GetUserEvents(c *gin.Context) {
    userID, err := strconv.ParseUint(c.Query("user_id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid user id"})
        return
    }
    
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    events, total, err := h.appService.GetUserEvents(c.Request.Context(), userID, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "events":     events,
        "total":      total,
        "page":       page,
        "page_size":  pageSize,
    })
}

// GetEventByTxHash 根据交易哈希获取事件
func (h *LiquidityHandler) GetEventByTxHash(c *gin.Context) {
    txHash := c.Param("txHash")
    
    event, err := h.appService.GetEventByTxHash(c.Request.Context(), txHash)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, event)
}

// GetPoolStatistics 获取流动性池统计数据
func (h *LiquidityHandler) GetPoolStatistics(c *gin.Context) {
    poolID, err := strconv.ParseUint(c.Param("poolId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid pool id"})
        return
    }
    
    statistics, err := h.appService.GetPoolStatistics(c.Request.Context(), poolID)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, statistics)
}

// CalculateShare 计算份额
func (h *LiquidityHandler) CalculateShare(c *gin.Context) {
    poolID, err := strconv.ParseUint(c.Param("poolId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid pool id"})
        return
    }
    
    lpAmount := c.Query("lp_amount")
    if lpAmount == "" {
        c.JSON(http.StatusBadRequest, gin.H{"error": "lp_amount is required"})
        return
    }
    
    share, err := h.appService.CalculateShare(c.Request.Context(), poolID, lpAmount)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"share": share})
}

// CalculateAPY 计算APY
func (h *LiquidityHandler) CalculateAPY(c *gin.Context) {
    poolID, err := strconv.ParseUint(c.Param("poolId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid pool id"})
        return
    }
    
    apy, err := h.appService.CalculateAPY(c.Request.Context(), poolID)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"apy": apy})
}
```

---

## 5. Transaction Service 详细设计

### 5.1 领域层设计

#### 5.1.1 实体设计

```go
package entity

import (
    "time"
)

// Transaction 交易实体
type Transaction struct {
    ID              uint64
    TxHash          string
    FromAddress     string
    ToAddress       string
    BlockNumber     uint64
    BlockHash       string
    TransactionIndex uint32
    Value           string
    GasUsed         uint64
    GasPrice        string
    GasFee          string
    Status          TransactionStatus
    TxType          TransactionType
    CreatedAt       time.Time
    UpdatedAt       time.Time
}

// TransactionStatus 交易状态
type TransactionStatus int

const (
    TransactionStatusPending   TransactionStatus = 0
    TransactionStatusConfirmed TransactionStatus = 1
    TransactionStatusFailed    TransactionStatus = 2
    TransactionStatusReverted  TransactionStatus = 3
)

// TransactionType 交易类型
type TransactionType int

const (
    TransactionTypeSwap      TransactionType = 0
    TransactionTypeAddLiquidity TransactionType = 1
    TransactionTypeRemoveLiquidity TransactionType = 2
    TransactionTypeTransfer  TransactionType = 3
    TransactionTypeApprove   TransactionType = 4
)

// Swap 交换交易实体
type Swap struct {
    ID              uint64
    TxHash          string
    PoolID          uint64
    PairAddress     string
    TokenInAddress  string
    TokenOutAddress string
    TokenInSymbol   string
    TokenOutSymbol  string
    TokenInDecimals uint8
    TokenOutDecimals uint8
    AmountIn        string
    AmountOut       string
    AmountInUSD     string
    AmountOutUSD    string
    Price           string
    Slippage        string
    Sender          string
    Recipient       string
    BlockNumber     uint64
    BlockTimestamp  time.Time
    CreatedAt       time.Time
}

// Order 订单实体
type Order struct {
    ID              uint64
    OrderID         string
    UserID          uint64
    UserAddress     string
    PoolID          uint64
    OrderType       OrderType
    OrderSide       OrderSide
    TokenInAddress  string
    TokenOutAddress string
    TokenInSymbol   string
    TokenOutSymbol  string
    AmountIn        string
    AmountOut       string
    Price           string
    MinAmountOut    string
    Status          OrderStatus
    TxHash          string
    CreatedAt       time.Time
    UpdatedAt       time.Time
    FilledAt        *time.Time
}

// OrderType 订单类型
type OrderType int

const (
    OrderTypeLimit  OrderType = 0
    OrderTypeMarket OrderType = 1
)

// OrderSide 订单方向
type OrderSide int

const (
    OrderSideBuy  OrderSide = 0
    OrderSideSell OrderSide = 1
)

// OrderStatus 订单状态
type OrderStatus int

const (
    OrderStatusPending   OrderStatus = 0
    OrderStatusOpen      OrderStatus = 1
    OrderStatusFilled    OrderStatus = 2
    OrderStatusPartial   OrderStatus = 3
    OrderStatusCancelled OrderStatus = 4
    OrderStatusExpired   OrderStatus = 5
)

// TransactionStatistics 交易统计实体
type TransactionStatistics struct {
    ID              uint64
    Date            time.Time
    TotalTxCount    uint64
    SwapTxCount     uint64
    LiquidityTxCount uint64
    TransferTxCount uint64
    TotalVolumeUSD  string
    SwapVolumeUSD   string
    TotalFeesUSD    string
    CreatedAt       time.Time
    UpdatedAt       time.Time
}
```

#### 5.1.2 仓储接口设计

```go
package repository

import (
    "context"
    "defipro-backend/internal/transaction-service/domain/entity"
)

// TransactionRepository 交易仓储接口
type TransactionRepository interface {
    Create(ctx context.Context, transaction *entity.Transaction) error
    FindByID(ctx context.Context, id uint64) (*entity.Transaction, error)
    FindByTxHash(ctx context.Context, txHash string) (*entity.Transaction, error)
    FindByAddress(ctx context.Context, address string, page, pageSize int) ([]*entity.Transaction, int64, error)
    FindByBlockNumber(ctx context.Context, blockNumber uint64) ([]*entity.Transaction, error)
    FindByStatus(ctx context.Context, status entity.TransactionStatus, page, pageSize int) ([]*entity.Transaction, int64, error)
    UpdateStatus(ctx context.Context, id uint64, status entity.TransactionStatus) error
    Update(ctx context.Context, transaction *entity.Transaction) error
    Delete(ctx context.Context, id uint64) error
    List(ctx context.Context, page, pageSize int) ([]*entity.Transaction, int64, error)
    GetStatistics(ctx context.Context, startTime, endTime time.Time) (*entity.TransactionStatistics, error)
}

// SwapRepository 交换仓储接口
type SwapRepository interface {
    Create(ctx context.Context, swap *entity.Swap) error
    FindByID(ctx context.Context, id uint64) (*entity.Swap, error)
    FindByTxHash(ctx context.Context, txHash string) (*entity.Swap, error)
    FindByPoolID(ctx context.Context, poolID uint64, page, pageSize int) ([]*entity.Swap, int64, error)
    FindByAddress(ctx context.Context, address string, page, pageSize int) ([]*entity.Swap, int64, error)
    FindByTimeRange(ctx context.Context, startTime, endTime time.Time, page, pageSize int) ([]*entity.Swap, int64, error)
    FindByTokenPair(ctx context.Context, token0, token1 string, page, pageSize int) ([]*entity.Swap, int64, error)
    Update(ctx context.Context, swap *entity.Swap) error
    Delete(ctx context.Context, id uint64) error
    List(ctx context.Context, page, pageSize int) ([]*entity.Swap, int64, error)
    GetVolumeByPool(ctx context.Context, poolID uint64, startTime, endTime time.Time) (string, error)
    GetTopSwaps(ctx context.Context, limit int) ([]*entity.Swap, error)
}

// OrderRepository 订单仓储接口
type OrderRepository interface {
    Create(ctx context.Context, order *entity.Order) error
    FindByID(ctx context.Context, id uint64) (*entity.Order, error)
    FindByOrderID(ctx context.Context, orderID string) (*entity.Order, error)
    FindByUserID(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.Order, int64, error)
    FindByAddress(ctx context.Context, address string, page, pageSize int) ([]*entity.Order, int64, error)
    FindByPoolID(ctx context.Context, poolID uint64, page, pageSize int) ([]*entity.Order, int64, error)
    FindByStatus(ctx context.Context, status entity.OrderStatus, page, pageSize int) ([]*entity.Order, int64, error)
    FindOpenOrders(ctx context.Context, page, pageSize int) ([]*entity.Order, int64, error)
    UpdateStatus(ctx context.Context, id uint64, status entity.OrderStatus) error
    Update(ctx context.Context, order *entity.Order) error
    Delete(ctx context.Context, id uint64) error
    List(ctx context.Context, page, pageSize int) ([]*entity.Order, int64, error)
    CancelOrder(ctx context.Context, id uint64) error
    FillOrder(ctx context.Context, id uint64, filledAmount string) error
}

// TransactionStatisticsRepository 交易统计仓储接口
type TransactionStatisticsRepository interface {
    Create(ctx context.Context, statistics *entity.TransactionStatistics) error
    FindByDate(ctx context.Context, date time.Time) (*entity.TransactionStatistics, error)
    FindByTimeRange(ctx context.Context, startTime, endTime time.Time) ([]*entity.TransactionStatistics, error)
    Update(ctx context.Context, statistics *entity.TransactionStatistics) error
    Delete(ctx context.Context, date time.Time) error
    GetLatest(ctx context.Context) (*entity.TransactionStatistics, error)
    UpdateDailyStats(ctx context.Context, date time.Time, txCount, swapCount, liquidityCount, transferCount uint64, volumeUSD, feesUSD string) error
}
```

#### 5.1.3 领域服务设计

```go
package service

import (
    "context"
    "defipro-backend/internal/transaction-service/domain/entity"
    "defipro-backend/internal/transaction-service/domain/repository"
    "errors"
    "math/big"
)

var (
    ErrTransactionNotFound = errors.New("transaction not found")
    ErrSwapNotFound        = errors.New("swap not found")
    ErrOrderNotFound       = errors.New("order not found")
    ErrInvalidOrder        = errors.New("invalid order")
    ErrOrderExpired        = errors.New("order expired")
    ErrInsufficientBalance = errors.New("insufficient balance")
)

// TransactionDomainService 交易领域服务
type TransactionDomainService struct {
    txRepo repository.TransactionRepository
}

// NewTransactionDomainService 创建交易领域服务
func NewTransactionDomainService(txRepo repository.TransactionRepository) *TransactionDomainService {
    return &TransactionDomainService{txRepo: txRepo}
}

// CreateTransaction 创建交易
func (s *TransactionDomainService) CreateTransaction(
    ctx context.Context,
    txHash string,
    fromAddress, toAddress string,
    blockNumber uint64,
    blockHash string,
    txIndex uint32,
    value string,
    gasUsed uint64,
    gasPrice string,
    txType entity.TransactionType,
) (*entity.Transaction, error) {
    gasFee := new(big.Int)
    gasUsedBig := big.NewInt(int64(gasUsed))
    gasPriceBig, _ := new(big.Int).SetString(gasPrice, 10)
    gasFee.Mul(gasUsedBig, gasPriceBig)
    
    transaction := &entity.Transaction{
        TxHash:           txHash,
        FromAddress:      fromAddress,
        ToAddress:        toAddress,
        BlockNumber:      blockNumber,
        BlockHash:        blockHash,
        TransactionIndex: txIndex,
        Value:            value,
        GasUsed:          gasUsed,
        GasPrice:         gasPrice,
        GasFee:           gasFee.String(),
        Status:           entity.TransactionStatusPending,
        TxType:           txType,
    }
    
    if err := s.txRepo.Create(ctx, transaction); err != nil {
        return nil, err
    }
    
    return transaction, nil
}

// ConfirmTransaction 确认交易
func (s *TransactionDomainService) ConfirmTransaction(ctx context.Context, txHash string) error {
    tx, err := s.txRepo.FindByTxHash(ctx, txHash)
    if err != nil {
        return ErrTransactionNotFound
    }
    
    return s.txRepo.UpdateStatus(ctx, tx.ID, entity.TransactionStatusConfirmed)
}

// FailTransaction 标记交易失败
func (s *TransactionDomainService) FailTransaction(ctx context.Context, txHash string) error {
    tx, err := s.txRepo.FindByTxHash(ctx, txHash)
    if err != nil {
        return ErrTransactionNotFound
    }
    
    return s.txRepo.UpdateStatus(ctx, tx.ID, entity.TransactionStatusFailed)
}

// SwapDomainService 交换领域服务
type SwapDomainService struct {
    swapRepo repository.SwapRepository
}

// NewSwapDomainService 创建交换领域服务
func NewSwapDomainService(swapRepo repository.SwapRepository) *SwapDomainService {
    return &SwapDomainService{swapRepo: swapRepo}
}

// CreateSwap 创建交换记录
func (s *SwapDomainService) CreateSwap(
    ctx context.Context,
    txHash string,
    poolID uint64,
    pairAddress string,
    tokenInAddress, tokenOutAddress string,
    tokenInSymbol, tokenOutSymbol string,
    tokenInDecimals, tokenOutDecimals uint8,
    amountIn, amountOut string,
    amountInUSD, amountOutUSD string,
    price string,
    slippage string,
    sender, recipient string,
    blockNumber uint64,
    blockTimestamp time.Time,
) (*entity.Swap, error) {
    swap := &entity.Swap{
        TxHash:          txHash,
        PoolID:          poolID,
        PairAddress:     pairAddress,
        TokenInAddress:  tokenInAddress,
        TokenOutAddress: tokenOutAddress,
        TokenInSymbol:   tokenInSymbol,
        TokenOutSymbol:  tokenOutSymbol,
        TokenInDecimals: tokenInDecimals,
        TokenOutDecimals: tokenOutDecimals,
        AmountIn:        amountIn,
        AmountOut:       amountOut,
        AmountInUSD:     amountInUSD,
        AmountOutUSD:    amountOutUSD,
        Price:           price,
        Slippage:        slippage,
        Sender:          sender,
        Recipient:       recipient,
        BlockNumber:     blockNumber,
        BlockTimestamp:  blockTimestamp,
    }
    
    if err := s.swapRepo.Create(ctx, swap); err != nil {
        return nil, err
    }
    
    return swap, nil
}

// CalculatePrice 计算价格
func (s *SwapDomainService) CalculatePrice(amountIn, amountOut string) string {
    amountInBig, _ := new(big.Int).SetString(amountIn, 10)
    amountOutBig, _ := new(big.Int).SetString(amountOut, 10)
    
    price := new(big.Float).Quo(
        new(big.Float).SetInt(amountOutBig),
        new(big.Float).SetInt(amountInBig),
    )
    
    return price.Text('f', 18)
}

// CalculateSlippage 计算滑点
func (s *SwapDomainService) CalculateSlippage(expectedPrice, actualPrice string) string {
    expectedBig, _ := new(big.Float).SetString(expectedPrice)
    actualBig, _ := new(big.Float).SetString(actualPrice)
    
    diff := new(big.Float).Sub(expectedBig, actualBig)
    slippage := new(big.Float).Quo(diff, expectedBig)
    
    return slippage.Text('f', 6)
}

// OrderDomainService 订单领域服务
type OrderDomainService struct {
    orderRepo repository.OrderRepository
}

// NewOrderDomainService 创建订单领域服务
func NewOrderDomainService(orderRepo repository.OrderRepository) *OrderDomainService {
    return &OrderDomainService{orderRepo: orderRepo}
}

// CreateOrder 创建订单
func (s *OrderDomainService) CreateOrder(
    ctx context.Context,
    orderID string,
    userID uint64,
    userAddress string,
    poolID uint64,
    orderType entity.OrderType,
    orderSide entity.OrderSide,
    tokenInAddress, tokenOutAddress string,
    tokenInSymbol, tokenOutSymbol string,
    amountIn, amountOut string,
    price string,
    minAmountOut string,
) (*entity.Order, error) {
    order := &entity.Order{
        OrderID:         orderID,
        UserID:          userID,
        UserAddress:     userAddress,
        PoolID:          poolID,
        OrderType:       orderType,
        OrderSide:       orderSide,
        TokenInAddress:  tokenInAddress,
        TokenOutAddress: tokenOutAddress,
        TokenInSymbol:   tokenInSymbol,
        TokenOutSymbol:  tokenOutSymbol,
        AmountIn:        amountIn,
        AmountOut:       amountOut,
        Price:           price,
        MinAmountOut:    minAmountOut,
        Status:          entity.OrderStatusPending,
    }
    
    if err := s.orderRepo.Create(ctx, order); err != nil {
        return nil, err
    }
    
    return order, nil
}

// CancelOrder 取消订单
func (s *OrderDomainService) CancelOrder(ctx context.Context, orderID string) error {
    order, err := s.orderRepo.FindByOrderID(ctx, orderID)
    if err != nil {
        return ErrOrderNotFound
    }
    
    if order.Status != entity.OrderStatusOpen && order.Status != entity.OrderStatusPending {
        return ErrInvalidOrder
    }
    
    return s.orderRepo.CancelOrder(ctx, order.ID)
}

// FillOrder 填充订单
func (s *OrderDomainService) FillOrder(ctx context.Context, orderID string, filledAmount string) error {
    order, err := s.orderRepo.FindByOrderID(ctx, orderID)
    if err != nil {
        return ErrOrderNotFound
    }
    
    if order.Status != entity.OrderStatusOpen && order.Status != entity.OrderStatusPending {
        return ErrInvalidOrder
    }
    
    return s.orderRepo.FillOrder(ctx, order.ID, filledAmount)
}

// ValidateOrder 验证订单
func (s *OrderDomainService) ValidateOrder(order *entity.Order) error {
    if order.AmountIn == "" || order.AmountOut == "" {
        return ErrInvalidOrder
    }
    
    if order.Price == "" {
        return ErrInvalidOrder
    }
    
    return nil
}
```

### 5.2 应用层设计

#### 5.2.1 应用服务设计

```go
package application

import (
    "context"
    "defipro-backend/internal/transaction-service/domain/entity"
    "defipro-backend/internal/transaction-service/domain/repository"
    "defipro-backend/internal/transaction-service/domain/service"
    "time"
)

// TransactionApplicationService 交易应用服务
type TransactionApplicationService struct {
    txRepo         repository.TransactionRepository
    swapRepo       repository.SwapRepository
    orderRepo      repository.OrderRepository
    statsRepo      repository.TransactionStatisticsRepository
    txDomainSvc    *service.TransactionDomainService
    swapDomainSvc  *service.SwapDomainService
    orderDomainSvc *service.OrderDomainService
}

// NewTransactionApplicationService 创建交易应用服务
func NewTransactionApplicationService(
    txRepo repository.TransactionRepository,
    swapRepo repository.SwapRepository,
    orderRepo repository.OrderRepository,
    statsRepo repository.TransactionStatisticsRepository,
) *TransactionApplicationService {
    return &TransactionApplicationService{
        txRepo:         txRepo,
        swapRepo:       swapRepo,
        orderRepo:      orderRepo,
        statsRepo:      statsRepo,
        txDomainSvc:    service.NewTransactionDomainService(txRepo),
        swapDomainSvc:  service.NewSwapDomainService(swapRepo),
        orderDomainSvc: service.NewOrderDomainService(orderRepo),
    }
}

// CreateTransaction 创建交易
func (s *TransactionApplicationService) CreateTransaction(ctx context.Context, req *CreateTransactionRequest) (*entity.Transaction, error) {
    return s.txDomainSvc.CreateTransaction(
        ctx,
        req.TxHash,
        req.FromAddress,
        req.ToAddress,
        req.BlockNumber,
        req.BlockHash,
        req.TransactionIndex,
        req.Value,
        req.GasUsed,
        req.GasPrice,
        req.TxType,
    )
}

// GetTransaction 获取交易详情
func (s *TransactionApplicationService) GetTransaction(ctx context.Context, id uint64) (*entity.Transaction, error) {
    return s.txRepo.FindByID(ctx, id)
}

// GetTransactionByHash 根据交易哈希获取交易
func (s *TransactionApplicationService) GetTransactionByHash(ctx context.Context, txHash string) (*entity.Transaction, error) {
    return s.txRepo.FindByTxHash(ctx, txHash)
}

// ListTransactions 获取交易列表
func (s *TransactionApplicationService) ListTransactions(ctx context.Context, page, pageSize int) ([]*entity.Transaction, int64, error) {
    return s.txRepo.List(ctx, page, pageSize)
}

// GetTransactionsByAddress 获取地址的交易列表
func (s *TransactionApplicationService) GetTransactionsByAddress(ctx context.Context, address string, page, pageSize int) ([]*entity.Transaction, int64, error) {
    return s.txRepo.FindByAddress(ctx, address, page, pageSize)
}

// CreateSwap 创建交换记录
func (s *TransactionApplicationService) CreateSwap(ctx context.Context, req *CreateSwapRequest) (*entity.Swap, error) {
    return s.swapDomainSvc.CreateSwap(
        ctx,
        req.TxHash,
        req.PoolID,
        req.PairAddress,
        req.TokenInAddress,
        req.TokenOutAddress,
        req.TokenInSymbol,
        req.TokenOutSymbol,
        req.TokenInDecimals,
        req.TokenOutDecimals,
        req.AmountIn,
        req.AmountOut,
        req.AmountInUSD,
        req.AmountOutUSD,
        req.Price,
        req.Slippage,
        req.Sender,
        req.Recipient,
        req.BlockNumber,
        req.BlockTimestamp,
    )
}

// GetSwap 获取交换详情
func (s *TransactionApplicationService) GetSwap(ctx context.Context, id uint64) (*entity.Swap, error) {
    return s.swapRepo.FindByID(ctx, id)
}

// GetSwapByTxHash 根据交易哈希获取交换
func (s *TransactionApplicationService) GetSwapByTxHash(ctx context.Context, txHash string) (*entity.Swap, error) {
    return s.swapRepo.FindByTxHash(ctx, txHash)
}

// ListSwaps 获取交换列表
func (s *TransactionApplicationService) ListSwaps(ctx context.Context, page, pageSize int) ([]*entity.Swap, int64, error) {
    return s.swapRepo.List(ctx, page, pageSize)
}

// GetSwapsByPool 获取流动性池的交换列表
func (s *TransactionApplicationService) GetSwapsByPool(ctx context.Context, poolID uint64, page, pageSize int) ([]*entity.Swap, int64, error) {
    return s.swapRepo.FindByPoolID(ctx, poolID, page, pageSize)
}

// GetSwapsByAddress 获取地址的交换列表
func (s *TransactionApplicationService) GetSwapsByAddress(ctx context.Context, address string, page, pageSize int) ([]*entity.Swap, int64, error) {
    return s.swapRepo.FindByAddress(ctx, address, page, pageSize)
}

// GetSwapsByTimeRange 获取时间范围内的交换列表
func (s *TransactionApplicationService) GetSwapsByTimeRange(ctx context.Context, startTime, endTime time.Time, page, pageSize int) ([]*entity.Swap, int64, error) {
    return s.swapRepo.FindByTimeRange(ctx, startTime, endTime, page, pageSize)
}

// GetTopSwaps 获取热门交换
func (s *TransactionApplicationService) GetTopSwaps(ctx context.Context, limit int) ([]*entity.Swap, error) {
    return s.swapRepo.GetTopSwaps(ctx, limit)
}

// CreateOrder 创建订单
func (s *TransactionApplicationService) CreateOrder(ctx context.Context, req *CreateOrderRequest) (*entity.Order, error) {
    return s.orderDomainSvc.CreateOrder(
        ctx,
        req.OrderID,
        req.UserID,
        req.UserAddress,
        req.PoolID,
        req.OrderType,
        req.OrderSide,
        req.TokenInAddress,
        req.TokenOutAddress,
        req.TokenInSymbol,
        req.TokenOutSymbol,
        req.AmountIn,
        req.AmountOut,
        req.Price,
        req.MinAmountOut,
    )
}

// GetOrder 获取订单详情
func (s *TransactionApplicationService) GetOrder(ctx context.Context, id uint64) (*entity.Order, error) {
    return s.orderRepo.FindByID(ctx, id)
}

// GetOrderByID 根据订单ID获取订单
func (s *TransactionApplicationService) GetOrderByID(ctx context.Context, orderID string) (*entity.Order, error) {
    return s.orderRepo.FindByOrderID(ctx, orderID)
}

// ListOrders 获取订单列表
func (s *TransactionApplicationService) ListOrders(ctx context.Context, page, pageSize int) ([]*entity.Order, int64, error) {
    return s.orderRepo.List(ctx, page, pageSize)
}

// GetOrdersByUser 获取用户的订单列表
func (s *TransactionApplicationService) GetOrdersByUser(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.Order, int64, error) {
    return s.orderRepo.FindByUserID(ctx, userID, page, pageSize)
}

// GetOrdersByAddress 获取地址的订单列表
func (s *TransactionApplicationService) GetOrdersByAddress(ctx context.Context, address string, page, pageSize int) ([]*entity.Order, int64, error) {
    return s.orderRepo.FindByAddress(ctx, address, page, pageSize)
}

// GetOpenOrders 获取开放订单列表
func (s *TransactionApplicationService) GetOpenOrders(ctx context.Context, page, pageSize int) ([]*entity.Order, int64, error) {
    return s.orderRepo.FindOpenOrders(ctx, page, pageSize)
}

// CancelOrder 取消订单
func (s *TransactionApplicationService) CancelOrder(ctx context.Context, orderID string) error {
    return s.orderDomainSvc.CancelOrder(ctx, orderID)
}

// FillOrder 填充订单
func (s *TransactionApplicationService) FillOrder(ctx context.Context, orderID string, filledAmount string) error {
    return s.orderDomainSvc.FillOrder(ctx, orderID, filledAmount)
}

// GetStatistics 获取统计数据
func (s *TransactionApplicationService) GetStatistics(ctx context.Context, startTime, endTime time.Time) (*entity.TransactionStatistics, error) {
    return s.txRepo.GetStatistics(ctx, startTime, endTime)
}

// GetDailyStatistics 获取每日统计数据
func (s *TransactionApplicationService) GetDailyStatistics(ctx context.Context, date time.Time) (*entity.TransactionStatistics, error) {
    return s.statsRepo.FindByDate(ctx, date)
}

// GetStatisticsByTimeRange 获取时间范围内的统计数据
func (s *TransactionApplicationService) GetStatisticsByTimeRange(ctx context.Context, startTime, endTime time.Time) ([]*entity.TransactionStatistics, error) {
    return s.statsRepo.FindByTimeRange(ctx, startTime, endTime)
}
```

#### 5.2.2 请求/响应模型设计

```go
package application

import (
    "defipro-backend/internal/transaction-service/domain/entity"
    "time"
)

// CreateTransactionRequest 创建交易请求
type CreateTransactionRequest struct {
    TxHash           string
    FromAddress      string
    ToAddress        string
    BlockNumber      uint64
    BlockHash        string
    TransactionIndex uint32
    Value            string
    GasUsed          uint64
    GasPrice         string
    TxType           entity.TransactionType
}

// CreateSwapRequest 创建交换请求
type CreateSwapRequest struct {
    TxHash          string
    PoolID          uint64
    PairAddress     string
    TokenInAddress  string
    TokenOutAddress string
    TokenInSymbol   string
    TokenOutSymbol  string
    TokenInDecimals uint8
    TokenOutDecimals uint8
    AmountIn        string
    AmountOut       string
    AmountInUSD     string
    AmountOutUSD    string
    Price           string
    Slippage        string
    Sender          string
    Recipient       string
    BlockNumber     uint64
    BlockTimestamp  time.Time
}

// CreateOrderRequest 创建订单请求
type CreateOrderRequest struct {
    OrderID         string
    UserID          uint64
    UserAddress     string
    PoolID          uint64
    OrderType       entity.OrderType
    OrderSide       entity.OrderSide
    TokenInAddress  string
    TokenOutAddress string
    TokenInSymbol   string
    TokenOutSymbol  string
    AmountIn        string
    AmountOut       string
    Price           string
    MinAmountOut    string
}

// TransactionResponse 交易响应
type TransactionResponse struct {
    ID              uint64
    TxHash          string
    FromAddress     string
    ToAddress       string
    BlockNumber     uint64
    BlockHash       string
    TransactionIndex uint32
    Value           string
    GasUsed         uint64
    GasPrice        string
    GasFee          string
    Status          entity.TransactionStatus
    TxType          entity.TransactionType
    CreatedAt       time.Time
    UpdatedAt       time.Time
}

// SwapResponse 交换响应
type SwapResponse struct {
    ID              uint64
    TxHash          string
    PoolID          uint64
    PairAddress     string
    TokenInAddress  string
    TokenOutAddress string
    TokenInSymbol   string
    TokenOutSymbol  string
    TokenInDecimals uint8
    TokenOutDecimals uint8
    AmountIn        string
    AmountOut       string
    AmountInUSD     string
    AmountOutUSD    string
    Price           string
    Slippage        string
    Sender          string
    Recipient       string
    BlockNumber     uint64
    BlockTimestamp  time.Time
    CreatedAt       time.Time
}

// OrderResponse 订单响应
type OrderResponse struct {
    ID              uint64
    OrderID         string
    UserID          uint64
    UserAddress     string
    PoolID          uint64
    OrderType       entity.OrderType
    OrderSide       entity.OrderSide
    TokenInAddress  string
    TokenOutAddress string
    TokenInSymbol   string
    TokenOutSymbol  string
    AmountIn        string
    AmountOut       string
    Price           string
    MinAmountOut    string
    Status          entity.OrderStatus
    TxHash          string
    CreatedAt       time.Time
    UpdatedAt       time.Time
    FilledAt        *time.Time
}

// StatisticsResponse 统计响应
type StatisticsResponse struct {
    Date               time.Time
    TotalTxCount       uint64
    SwapTxCount        uint64
    LiquidityTxCount   uint64
    TransferTxCount    uint64
    TotalVolumeUSD     string
    SwapVolumeUSD      string
    TotalFeesUSD       string
}
```

### 5.3 基础设施层设计

#### 5.3.1 数据库实现

```go
package persistence

import (
    "context"
    "defipro-backend/internal/transaction-service/domain/entity"
    "defipro-backend/internal/transaction-service/domain/repository"
    "gorm.io/gorm"
    "time"
)

// TransactionRepositoryImpl 交易仓储实现
type TransactionRepositoryImpl struct {
    db *gorm.DB
}

// NewTransactionRepository 创建交易仓储
func NewTransactionRepository(db *gorm.DB) repository.TransactionRepository {
    return &TransactionRepositoryImpl{db: db}
}

// Create 创建交易
func (r *TransactionRepositoryImpl) Create(ctx context.Context, transaction *entity.Transaction) error {
    return r.db.WithContext(ctx).Create(transaction).Error
}

// FindByID 根据ID查找交易
func (r *TransactionRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.Transaction, error) {
    var transaction entity.Transaction
    err := r.db.WithContext(ctx).First(&transaction, id).Error
    if err != nil {
        return nil, err
    }
    return &transaction, nil
}

// FindByTxHash 根据交易哈希查找交易
func (r *TransactionRepositoryImpl) FindByTxHash(ctx context.Context, txHash string) (*entity.Transaction, error) {
    var transaction entity.Transaction
    err := r.db.WithContext(ctx).Where("tx_hash = ?", txHash).First(&transaction).Error
    if err != nil {
        return nil, err
    }
    return &transaction, nil
}

// FindByAddress 根据地址查找交易
func (r *TransactionRepositoryImpl) FindByAddress(ctx context.Context, address string, page, pageSize int) ([]*entity.Transaction, int64, error) {
    var transactions []*entity.Transaction
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Transaction{}).Where("from_address = ? OR to_address = ?", address, address)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&transactions).Error
    
    return transactions, total, err
}

// FindByBlockNumber 根据区块号查找交易
func (r *TransactionRepositoryImpl) FindByBlockNumber(ctx context.Context, blockNumber uint64) ([]*entity.Transaction, error) {
    var transactions []*entity.Transaction
    err := r.db.WithContext(ctx).Where("block_number = ?", blockNumber).Find(&transactions).Error
    return transactions, err
}

// FindByStatus 根据状态查找交易
func (r *TransactionRepositoryImpl) FindByStatus(ctx context.Context, status entity.TransactionStatus, page, pageSize int) ([]*entity.Transaction, int64, error) {
    var transactions []*entity.Transaction
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Transaction{}).Where("status = ?", status)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&transactions).Error
    
    return transactions, total, err
}

// UpdateStatus 更新交易状态
func (r *TransactionRepositoryImpl) UpdateStatus(ctx context.Context, id uint64, status entity.TransactionStatus) error {
    return r.db.WithContext(ctx).Model(&entity.Transaction{}).Where("id = ?", id).Update("status", status).Error
}

// Update 更新交易
func (r *TransactionRepositoryImpl) Update(ctx context.Context, transaction *entity.Transaction) error {
    return r.db.WithContext(ctx).Save(transaction).Error
}

// Delete 删除交易
func (r *TransactionRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.Transaction{}, id).Error
}

// List 获取交易列表
func (r *TransactionRepositoryImpl) List(ctx context.Context, page, pageSize int) ([]*entity.Transaction, int64, error) {
    var transactions []*entity.Transaction
    var total int64
    
    offset := (page - 1) * pageSize
    
    r.db.WithContext(ctx).Model(&entity.Transaction{}).Count(&total)
    err := r.db.WithContext(ctx).Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&transactions).Error
    
    return transactions, total, err
}

// GetStatistics 获取统计数据
func (r *TransactionRepositoryImpl) GetStatistics(ctx context.Context, startTime, endTime time.Time) (*entity.TransactionStatistics, error) {
    var stats entity.TransactionStatistics
    err := r.db.WithContext(ctx).
        Where("date >= ? AND date <= ?", startTime, endTime).
        First(&stats).Error
    if err != nil {
        return nil, err
    }
    return &stats, nil
}

// SwapRepositoryImpl 交换仓储实现
type SwapRepositoryImpl struct {
    db *gorm.DB
}

// NewSwapRepository 创建交换仓储
func NewSwapRepository(db *gorm.DB) repository.SwapRepository {
    return &SwapRepositoryImpl{db: db}
}

// Create 创建交换
func (r *SwapRepositoryImpl) Create(ctx context.Context, swap *entity.Swap) error {
    return r.db.WithContext(ctx).Create(swap).Error
}

// FindByID 根据ID查找交换
func (r *SwapRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.Swap, error) {
    var swap entity.Swap
    err := r.db.WithContext(ctx).First(&swap, id).Error
    if err != nil {
        return nil, err
    }
    return &swap, nil
}

// FindByTxHash 根据交易哈希查找交换
func (r *SwapRepositoryImpl) FindByTxHash(ctx context.Context, txHash string) (*entity.Swap, error) {
    var swap entity.Swap
    err := r.db.WithContext(ctx).Where("tx_hash = ?", txHash).First(&swap).Error
    if err != nil {
        return nil, err
    }
    return &swap, nil
}

// FindByPoolID 根据流动性池ID查找交换
func (r *SwapRepositoryImpl) FindByPoolID(ctx context.Context, poolID uint64, page, pageSize int) ([]*entity.Swap, int64, error) {
    var swaps []*entity.Swap
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Swap{}).Where("pool_id = ?", poolID)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&swaps).Error
    
    return swaps, total, err
}

// FindByAddress 根据地址查找交换
func (r *SwapRepositoryImpl) FindByAddress(ctx context.Context, address string, page, pageSize int) ([]*entity.Swap, int64, error) {
    var swaps []*entity.Swap
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Swap{}).Where("sender = ? OR recipient = ?", address, address)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&swaps).Error
    
    return swaps, total, err
}

// FindByTimeRange 根据时间范围查找交换
func (r *SwapRepositoryImpl) FindByTimeRange(ctx context.Context, startTime, endTime time.Time, page, pageSize int) ([]*entity.Swap, int64, error) {
    var swaps []*entity.Swap
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Swap{}).Where("block_timestamp >= ? AND block_timestamp <= ?", startTime, endTime)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("block_timestamp DESC").Find(&swaps).Error
    
    return swaps, total, err
}

// FindByTokenPair 根据代币对查找交换
func (r *SwapRepositoryImpl) FindByTokenPair(ctx context.Context, token0, token1 string, page, pageSize int) ([]*entity.Swap, int64, error) {
    var swaps []*entity.Swap
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Swap{}).Where(
        "(token_in_address = ? AND token_out_address = ?) OR (token_in_address = ? AND token_out_address = ?)",
        token0, token1, token1, token0,
    )
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&swaps).Error
    
    return swaps, total, err
}

// Update 更新交换
func (r *SwapRepositoryImpl) Update(ctx context.Context, swap *entity.Swap) error {
    return r.db.WithContext(ctx).Save(swap).Error
}

// Delete 删除交换
func (r *SwapRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.Swap{}, id).Error
}

// List 获取交换列表
func (r *SwapRepositoryImpl) List(ctx context.Context, page, pageSize int) ([]*entity.Swap, int64, error) {
    var swaps []*entity.Swap
    var total int64
    
    offset := (page - 1) * pageSize
    
    r.db.WithContext(ctx).Model(&entity.Swap{}).Count(&total)
    err := r.db.WithContext(ctx).Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&swaps).Error
    
    return swaps, total, err
}

// GetVolumeByPool 获取流动性池的交易量
func (r *SwapRepositoryImpl) GetVolumeByPool(ctx context.Context, poolID uint64, startTime, endTime time.Time) (string, error) {
    var volume string
    err := r.db.WithContext(ctx).Model(&entity.Swap{}).
        Select("COALESCE(SUM(amount_out_usd), '0')").
        Where("pool_id = ? AND block_timestamp >= ? AND block_timestamp <= ?", poolID, startTime, endTime).
        Scan(&volume).Error
    return volume, err
}

// GetTopSwaps 获取热门交换
func (r *SwapRepositoryImpl) GetTopSwaps(ctx context.Context, limit int) ([]*entity.Swap, error) {
    var swaps []*entity.Swap
    err := r.db.WithContext(ctx).
        Order("amount_out_usd DESC").
        Limit(limit).
        Find(&swaps).Error
    return swaps, err
}

// OrderRepositoryImpl 订单仓储实现
type OrderRepositoryImpl struct {
    db *gorm.DB
}

// NewOrderRepository 创建订单仓储
func NewOrderRepository(db *gorm.DB) repository.OrderRepository {
    return &OrderRepositoryImpl{db: db}
}

// Create 创建订单
func (r *OrderRepositoryImpl) Create(ctx context.Context, order *entity.Order) error {
    return r.db.WithContext(ctx).Create(order).Error
}

// FindByID 根据ID查找订单
func (r *OrderRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.Order, error) {
    var order entity.Order
    err := r.db.WithContext(ctx).First(&order, id).Error
    if err != nil {
        return nil, err
    }
    return &order, nil
}

// FindByOrderID 根据订单ID查找订单
func (r *OrderRepositoryImpl) FindByOrderID(ctx context.Context, orderID string) (*entity.Order, error) {
    var order entity.Order
    err := r.db.WithContext(ctx).Where("order_id = ?", orderID).First(&order).Error
    if err != nil {
        return nil, err
    }
    return &order, nil
}

// FindByUserID 根据用户ID查找订单
func (r *OrderRepositoryImpl) FindByUserID(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.Order, int64, error) {
    var orders []*entity.Order
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Order{}).Where("user_id = ?", userID)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&orders).Error
    
    return orders, total, err
}

// FindByAddress 根据地址查找订单
func (r *OrderRepositoryImpl) FindByAddress(ctx context.Context, address string, page, pageSize int) ([]*entity.Order, int64, error) {
    var orders []*entity.Order
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Order{}).Where("user_address = ?", address)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&orders).Error
    
    return orders, total, err
}

// FindByPoolID 根据流动性池ID查找订单
func (r *OrderRepositoryImpl) FindByPoolID(ctx context.Context, poolID uint64, page, pageSize int) ([]*entity.Order, int64, error) {
    var orders []*entity.Order
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Order{}).Where("pool_id = ?", poolID)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&orders).Error
    
    return orders, total, err
}

// FindByStatus 根据状态查找订单
func (r *OrderRepositoryImpl) FindByStatus(ctx context.Context, status entity.OrderStatus, page, pageSize int) ([]*entity.Order, int64, error) {
    var orders []*entity.Order
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Order{}).Where("status = ?", status)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&orders).Error
    
    return orders, total, err
}

// FindOpenOrders 查找开放订单
func (r *OrderRepositoryImpl) FindOpenOrders(ctx context.Context, page, pageSize int) ([]*entity.Order, int64, error) {
    var orders []*entity.Order
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Order{}).Where("status = ? OR status = ?", entity.OrderStatusOpen, entity.OrderStatusPending)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&orders).Error
    
    return orders, total, err
}

// UpdateStatus 更新订单状态
func (r *OrderRepositoryImpl) UpdateStatus(ctx context.Context, id uint64, status entity.OrderStatus) error {
    now := time.Now()
    updates := map[string]interface{}{
        "status": status,
    }
    
    if status == entity.OrderStatusFilled {
        updates["filled_at"] = &now
    }
    
    return r.db.WithContext(ctx).Model(&entity.Order{}).Where("id = ?", id).Updates(updates).Error
}

// Update 更新订单
func (r *OrderRepositoryImpl) Update(ctx context.Context, order *entity.Order) error {
    return r.db.WithContext(ctx).Save(order).Error
}

// Delete 删除订单
func (r *OrderRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.Order{}, id).Error
}

// List 获取订单列表
func (r *OrderRepositoryImpl) List(ctx context.Context, page, pageSize int) ([]*entity.Order, int64, error) {
    var orders []*entity.Order
    var total int64
    
    offset := (page - 1) * pageSize
    
    r.db.WithContext(ctx).Model(&entity.Order{}).Count(&total)
    err := r.db.WithContext(ctx).Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&orders).Error
    
    return orders, total, err
}

// CancelOrder 取消订单
func (r *OrderRepositoryImpl) CancelOrder(ctx context.Context, id uint64) error {
    return r.UpdateStatus(ctx, id, entity.OrderStatusCancelled)
}

// FillOrder 填充订单
func (r *OrderRepositoryImpl) FillOrder(ctx context.Context, id uint64, filledAmount string) error {
    now := time.Now()
    return r.db.WithContext(ctx).Model(&entity.Order{}).Where("id = ?", id).Updates(map[string]interface{}{
        "status":    entity.OrderStatusFilled,
        "filled_at": &now,
    }).Error
}

// TransactionStatisticsRepositoryImpl 交易统计仓储实现
type TransactionStatisticsRepositoryImpl struct {
    db *gorm.DB
}

// NewTransactionStatisticsRepository 创建交易统计仓储
func NewTransactionStatisticsRepository(db *gorm.DB) repository.TransactionStatisticsRepository {
    return &TransactionStatisticsRepositoryImpl{db: db}
}

// Create 创建统计数据
func (r *TransactionStatisticsRepositoryImpl) Create(ctx context.Context, statistics *entity.TransactionStatistics) error {
    return r.db.WithContext(ctx).Create(statistics).Error
}

// FindByDate 根据日期查找统计数据
func (r *TransactionStatisticsRepositoryImpl) FindByDate(ctx context.Context, date time.Time) (*entity.TransactionStatistics, error) {
    var statistics entity.TransactionStatistics
    err := r.db.WithContext(ctx).Where("date = ?", date).First(&statistics).Error
    if err != nil {
        return nil, err
    }
    return &statistics, nil
}

// FindByTimeRange 根据时间范围查找统计数据
func (r *TransactionStatisticsRepositoryImpl) FindByTimeRange(ctx context.Context, startTime, endTime time.Time) ([]*entity.TransactionStatistics, error) {
    var statistics []*entity.TransactionStatistics
    err := r.db.WithContext(ctx).
        Where("date >= ? AND date <= ?", startTime, endTime).
        Order("date ASC").
        Find(&statistics).Error
    return statistics, err
}

// Update 更新统计数据
func (r *TransactionStatisticsRepositoryImpl) Update(ctx context.Context, statistics *entity.TransactionStatistics) error {
    return r.db.WithContext(ctx).Save(statistics).Error
}

// Delete 删除统计数据
func (r *TransactionStatisticsRepositoryImpl) Delete(ctx context.Context, date time.Time) error {
    return r.db.WithContext(ctx).Where("date = ?", date).Delete(&entity.TransactionStatistics{}).Error
}

// GetLatest 获取最新统计数据
func (r *TransactionStatisticsRepositoryImpl) GetLatest(ctx context.Context) (*entity.TransactionStatistics, error) {
    var statistics entity.TransactionStatistics
    err := r.db.WithContext(ctx).Order("date DESC").First(&statistics).Error
    if err != nil {
        return nil, err
    }
    return &statistics, nil
}

// UpdateDailyStats 更新每日统计数据
func (r *TransactionStatisticsRepositoryImpl) UpdateDailyStats(ctx context.Context, date time.Time, txCount, swapCount, liquidityCount, transferCount uint64, volumeUSD, feesUSD string) error {
    return r.db.WithContext(ctx).Model(&entity.TransactionStatistics{}).Where("date = ?", date).Updates(map[string]interface{}{
        "total_tx_count":     txCount,
        "swap_tx_count":      swapCount,
        "liquidity_tx_count": liquidityCount,
        "transfer_tx_count":  transferCount,
        "total_volume_usd":   volumeUSD,
        "swap_volume_usd":    volumeUSD,
        "total_fees_usd":     feesUSD,
    }).Error
}
```

### 5.4 API层设计

#### 5.4.1 HTTP处理器

```go
package api

import (
    "defipro-backend/internal/transaction-service/application"
    "github.com/gin-gonic/gin"
    "net/http"
    "strconv"
    "time"
)

// TransactionHandler 交易处理器
type TransactionHandler struct {
    appService *application.TransactionApplicationService
}

// NewTransactionHandler 创建交易处理器
func NewTransactionHandler(appService *application.TransactionApplicationService) *TransactionHandler {
    return &TransactionHandler{appService: appService}
}

// RegisterRoutes 注册路由
func (h *TransactionHandler) RegisterRoutes(router *gin.Engine) {
    api := router.Group("/api/v1/transactions")
    {
        // 交易相关
        api.GET("", h.ListTransactions)
        api.GET("/:id", h.GetTransaction)
        api.GET("/hash/:txHash", h.GetTransactionByHash)
        api.GET("/address/:address", h.GetTransactionsByAddress)
        api.GET("/statistics", h.GetStatistics)
        api.GET("/statistics/daily", h.GetDailyStatistics)
        api.GET("/statistics/range", h.GetStatisticsByTimeRange)
        
        // 交换相关
        api.GET("/swaps", h.ListSwaps)
        api.GET("/swaps/:id", h.GetSwap)
        api.GET("/swaps/hash/:txHash", h.GetSwapByTxHash)
        api.GET("/swaps/pool/:poolId", h.GetSwapsByPool)
        api.GET("/swaps/address/:address", h.GetSwapsByAddress)
        api.GET("/swaps/top", h.GetTopSwaps)
        api.GET("/swaps/range", h.GetSwapsByTimeRange)
        
        // 订单相关
        api.GET("/orders", h.ListOrders)
        api.GET("/orders/:id", h.GetOrder)
        api.GET("/orders/id/:orderId", h.GetOrderByID)
        api.GET("/orders/user/:userId", h.GetOrdersByUser)
        api.GET("/orders/address/:address", h.GetOrdersByAddress)
        api.GET("/orders/open", h.GetOpenOrders)
        api.POST("/orders", h.CreateOrder)
        api.POST("/orders/:orderId/cancel", h.CancelOrder)
        api.POST("/orders/:orderId/fill", h.FillOrder)
    }
}

// ListTransactions 获取交易列表
func (h *TransactionHandler) ListTransactions(c *gin.Context) {
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    transactions, total, err := h.appService.ListTransactions(c.Request.Context(), page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "transactions": transactions,
        "total":        total,
        "page":         page,
        "page_size":    pageSize,
    })
}

// GetTransaction 获取交易详情
func (h *TransactionHandler) GetTransaction(c *gin.Context) {
    id, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid transaction id"})
        return
    }
    
    transaction, err := h.appService.GetTransaction(c.Request.Context(), id)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, transaction)
}

// GetTransactionByHash 根据交易哈希获取交易
func (h *TransactionHandler) GetTransactionByHash(c *gin.Context) {
    txHash := c.Param("txHash")
    
    transaction, err := h.appService.GetTransactionByHash(c.Request.Context(), txHash)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, transaction)
}

// GetTransactionsByAddress 获取地址的交易列表
func (h *TransactionHandler) GetTransactionsByAddress(c *gin.Context) {
    address := c.Param("address")
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    transactions, total, err := h.appService.GetTransactionsByAddress(c.Request.Context(), address, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "transactions": transactions,
        "total":        total,
        "page":         page,
        "page_size":    pageSize,
    })
}

// GetStatistics 获取统计数据
func (h *TransactionHandler) GetStatistics(c *gin.Context) {
    startTimeStr := c.Query("start_time")
    endTimeStr := c.Query("end_time")
    
    startTime, err := time.Parse(time.RFC3339, startTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid start_time format"})
        return
    }
    
    endTime, err := time.Parse(time.RFC3339, endTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid end_time format"})
        return
    }
    
    statistics, err := h.appService.GetStatistics(c.Request.Context(), startTime, endTime)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, statistics)
}

// GetDailyStatistics 获取每日统计数据
func (h *TransactionHandler) GetDailyStatistics(c *gin.Context) {
    dateStr := c.Query("date")
    
    date, err := time.Parse("2006-01-02", dateStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid date format, use YYYY-MM-DD"})
        return
    }
    
    statistics, err := h.appService.GetDailyStatistics(c.Request.Context(), date)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, statistics)
}

// GetStatisticsByTimeRange 获取时间范围内的统计数据
func (h *TransactionHandler) GetStatisticsByTimeRange(c *gin.Context) {
    startTimeStr := c.Query("start_time")
    endTimeStr := c.Query("end_time")
    
    startTime, err := time.Parse(time.RFC3339, startTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid start_time format"})
        return
    }
    
    endTime, err := time.Parse(time.RFC3339, endTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid end_time format"})
        return
    }
    
    statistics, err := h.appService.GetStatisticsByTimeRange(c.Request.Context(), startTime, endTime)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "statistics": statistics,
    })
}

// ListSwaps 获取交换列表
func (h *TransactionHandler) ListSwaps(c *gin.Context) {
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    swaps, total, err := h.appService.ListSwaps(c.Request.Context(), page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "swaps":     swaps,
        "total":     total,
        "page":      page,
        "page_size": pageSize,
    })
}

// GetSwap 获取交换详情
func (h *TransactionHandler) GetSwap(c *gin.Context) {
    id, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid swap id"})
        return
    }
    
    swap, err := h.appService.GetSwap(c.Request.Context(), id)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, swap)
}

// GetSwapByTxHash 根据交易哈希获取交换
func (h *TransactionHandler) GetSwapByTxHash(c *gin.Context) {
    txHash := c.Param("txHash")
    
    swap, err := h.appService.GetSwapByTxHash(c.Request.Context(), txHash)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, swap)
}

// GetSwapsByPool 获取流动性池的交换列表
func (h *TransactionHandler) GetSwapsByPool(c *gin.Context) {
    poolID, err := strconv.ParseUint(c.Param("poolId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid pool id"})
        return
    }
    
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    swaps, total, err := h.appService.GetSwapsByPool(c.Request.Context(), poolID, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "swaps":     swaps,
        "total":     total,
        "page":      page,
        "page_size": pageSize,
    })
}

// GetSwapsByAddress 获取地址的交换列表
func (h *TransactionHandler) GetSwapsByAddress(c *gin.Context) {
    address := c.Param("address")
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    swaps, total, err := h.appService.GetSwapsByAddress(c.Request.Context(), address, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "swaps":     swaps,
        "total":     total,
        "page":      page,
        "page_size": pageSize,
    })
}

// GetTopSwaps 获取热门交换
func (h *TransactionHandler) GetTopSwaps(c *gin.Context) {
    limit, _ := strconv.Atoi(c.DefaultQuery("limit", "10"))
    
    swaps, err := h.appService.GetTopSwaps(c.Request.Context(), limit)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "swaps": swaps,
    })
}

// GetSwapsByTimeRange 获取时间范围内的交换列表
func (h *TransactionHandler) GetSwapsByTimeRange(c *gin.Context) {
    startTimeStr := c.Query("start_time")
    endTimeStr := c.Query("end_time")
    
    startTime, err := time.Parse(time.RFC3339, startTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid start_time format"})
        return
    }
    
    endTime, err := time.Parse(time.RFC3339, endTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid end_time format"})
        return
    }
    
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    swaps, total, err := h.appService.GetSwapsByTimeRange(c.Request.Context(), startTime, endTime, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "swaps":     swaps,
        "total":     total,
        "page":      page,
        "page_size": pageSize,
    })
}

// ListOrders 获取订单列表
func (h *TransactionHandler) ListOrders(c *gin.Context) {
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    orders, total, err := h.appService.ListOrders(c.Request.Context(), page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "orders":    orders,
        "total":     total,
        "page":      page,
        "page_size": pageSize,
    })
}

// GetOrder 获取订单详情
func (h *TransactionHandler) GetOrder(c *gin.Context) {
    id, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid order id"})
        return
    }
    
    order, err := h.appService.GetOrder(c.Request.Context(), id)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, order)
}

// GetOrderByID 根据订单ID获取订单
func (h *TransactionHandler) GetOrderByID(c *gin.Context) {
    orderID := c.Param("orderId")
    
    order, err := h.appService.GetOrderByID(c.Request.Context(), orderID)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, order)
}

// GetOrdersByUser 获取用户的订单列表
func (h *TransactionHandler) GetOrdersByUser(c *gin.Context) {
    userID, err := strconv.ParseUint(c.Param("userId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid user id"})
        return
    }
    
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    orders, total, err := h.appService.GetOrdersByUser(c.Request.Context(), userID, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "orders":    orders,
        "total":     total,
        "page":      page,
        "page_size": pageSize,
    })
}

// GetOrdersByAddress 获取地址的订单列表
func (h *TransactionHandler) GetOrdersByAddress(c *gin.Context) {
    address := c.Param("address")
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    orders, total, err := h.appService.GetOrdersByAddress(c.Request.Context(), address, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "orders":    orders,
        "total":     total,
        "page":      page,
        "page_size": pageSize,
    })
}

// GetOpenOrders 获取开放订单列表
func (h *TransactionHandler) GetOpenOrders(c *gin.Context) {
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    orders, total, err := h.appService.GetOpenOrders(c.Request.Context(), page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "orders":    orders,
        "total":     total,
        "page":      page,
        "page_size": pageSize,
    })
}

// CreateOrder 创建订单
func (h *TransactionHandler) CreateOrder(c *gin.Context) {
    var req application.CreateOrderRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    order, err := h.appService.CreateOrder(c.Request.Context(), &req)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusCreated, order)
}

// CancelOrder 取消订单
func (h *TransactionHandler) CancelOrder(c *gin.Context) {
    orderID := c.Param("orderId")
    
    if err := h.appService.CancelOrder(c.Request.Context(), orderID); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "order cancelled successfully"})
}

// FillOrder 填充订单
func (h *TransactionHandler) FillOrder(c *gin.Context) {
    orderID := c.Param("orderId")
    
    var req struct {
        FilledAmount string `json:"filled_amount"`
    }
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    if err := h.appService.FillOrder(c.Request.Context(), orderID, req.FilledAmount); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "order filled successfully"})
}
```

---

## 6. Blockchain Service 详细设计

### 6.1 领域层设计

#### 6.1.1 实体设计

```go
package entity

import (
    "time"
)

// Block 区块实体
type Block struct {
    Number           uint64
    Hash             string
    ParentHash       string
    Timestamp        time.Time
    Transactions     uint64
    GasUsed          uint64
    GasLimit         uint64
    BaseFeePerGas    string
    Miner            string
    Size             uint64
    CreatedAt        time.Time
}

// TransactionReceipt 交易收据实体
type TransactionReceipt struct {
    TxHash          string
    BlockNumber     uint64
    BlockHash       string
    TransactionIndex uint32
    FromAddress     string
    ToAddress       string
    ContractAddress string
    GasUsed         uint64
    CumulativeGasUsed uint64
    Status          bool
    Logs            []*TransactionLog
    CreatedAt       time.Time
}

// TransactionLog 交易日志实体
type TransactionLog struct {
    TxHash          string
    BlockNumber     uint64
    BlockHash       string
    TransactionIndex uint32
    LogIndex        uint32
    Address         string
    Topics          []string
    Data            string
    CreatedAt       time.Time
}

// ContractEvent 合约事件实体
type ContractEvent struct {
    ID              uint64
    EventName       string
    ContractAddress string
    TxHash          string
    BlockNumber     uint64
    LogIndex        uint32
    Topics          []string
    Data            string
    ParsedData      string
    CreatedAt       time.Time
}

// SyncStatus 同步状态实体
type SyncStatus struct {
    ID              uint64
    ChainID         uint64
    CurrentBlock    uint64
    LatestBlock     uint64
    Synced          bool
    LastSyncTime    time.Time
    SyncSpeed       string
    CreatedAt       time.Time
    UpdatedAt       time.Time
}

// Contract 合约实体
type Contract struct {
    ID              uint64
    Address         string
    Name            string
    Symbol          string
    Type            ContractType
    ChainID         uint64
    BlockNumber     uint64
    TxHash          string
    ABI             string
    CreatedAt       time.Time
    UpdatedAt       time.Time
}

// ContractType 合约类型
type ContractType int

const (
    ContractTypeERC20      ContractType = 0
    ContractTypeERC721     ContractType = 1
    ContractTypeERC1155    ContractType = 2
    ContractTypePair       ContractType = 3
    ContractTypeFactory    ContractType = 4
    ContractTypeRouter     ContractType = 5
    ContractTypeOther      ContractType = 99
)

// ChainConfig 链配置实体
type ChainConfig struct {
    ID              uint64
    ChainID         uint64
    Name            string
    Symbol          string
    RPCURL          string
    WSSURL          string
    ExplorerURL     string
    NativeCurrency  string
    BlockTime       uint64
    StartBlock      uint64
    Enabled         bool
    CreatedAt       time.Time
    UpdatedAt       time.Time
}
```

#### 6.1.2 仓储接口设计

```go
package repository

import (
    "context"
    "defipro-backend/internal/blockchain-service/domain/entity"
    "time"
)

// BlockRepository 区块仓储接口
type BlockRepository interface {
    Create(ctx context.Context, block *entity.Block) error
    FindByNumber(ctx context.Context, number uint64) (*entity.Block, error)
    FindByHash(ctx context.Context, hash string) (*entity.Block, error)
    FindLatest(ctx context.Context) (*entity.Block, error)
    FindByTimeRange(ctx context.Context, startTime, endTime time.Time) ([]*entity.Block, error)
    Delete(ctx context.Context, number uint64) error
    GetBlockCount(ctx context.Context) (int64, error)
}

// TransactionReceiptRepository 交易收据仓储接口
type TransactionReceiptRepository interface {
    Create(ctx context.Context, receipt *entity.TransactionReceipt) error
    FindByTxHash(ctx context.Context, txHash string) (*entity.TransactionReceipt, error)
    FindByBlockNumber(ctx context.Context, blockNumber uint64) ([]*entity.TransactionReceipt, error)
    Delete(ctx context.Context, txHash string) error
}

// ContractEventRepository 合约事件仓储接口
type ContractEventRepository interface {
    Create(ctx context.Context, event *entity.ContractEvent) error
    FindByID(ctx context.Context, id uint64) (*entity.ContractEvent, error)
    FindByTxHash(ctx context.Context, txHash string) ([]*entity.ContractEvent, error)
    FindByContract(ctx context.Context, contractAddress string, page, pageSize int) ([]*entity.ContractEvent, int64, error)
    FindByEventName(ctx context.Context, eventName string, page, pageSize int) ([]*entity.ContractEvent, int64, error)
    FindByTimeRange(ctx context.Context, startTime, endTime time.Time, page, pageSize int) ([]*entity.ContractEvent, int64, error)
    Delete(ctx context.Context, id uint64) error
    List(ctx context.Context, page, pageSize int) ([]*entity.ContractEvent, int64, error)
}

// SyncStatusRepository 同步状态仓储接口
type SyncStatusRepository interface {
    Create(ctx context.Context, status *entity.SyncStatus) error
    FindByChainID(ctx context.Context, chainID uint64) (*entity.SyncStatus, error)
    FindLatest(ctx context.Context) (*entity.SyncStatus, error)
    Update(ctx context.Context, status *entity.SyncStatus) error
    UpdateBlockNumber(ctx context.Context, chainID, currentBlock, latestBlock uint64) error
    UpdateSyncStatus(ctx context.Context, chainID uint64, synced bool) error
    Delete(ctx context.Context, chainID uint64) error
    List(ctx context.Context) ([]*entity.SyncStatus, error)
}

// ContractRepository 合约仓储接口
type ContractRepository interface {
    Create(ctx context.Context, contract *entity.Contract) error
    FindByID(ctx context.Context, id uint64) (*entity.Contract, error)
    FindByAddress(ctx context.Context, address string) (*entity.Contract, error)
    FindByType(ctx context.Context, contractType entity.ContractType, page, pageSize int) ([]*entity.Contract, int64, error)
    FindByChainID(ctx context.Context, chainID uint64, page, pageSize int) ([]*entity.Contract, int64, error)
    Update(ctx context.Context, contract *entity.Contract) error
    Delete(ctx context.Context, id uint64) error
    List(ctx context.Context, page, pageSize int) ([]*entity.Contract, int64, error)
}

// ChainConfigRepository 链配置仓储接口
type ChainConfigRepository interface {
    Create(ctx context.Context, config *entity.ChainConfig) error
    FindByID(ctx context.Context, id uint64) (*entity.ChainConfig, error)
    FindByChainID(ctx context.Context, chainID uint64) (*entity.ChainConfig, error)
    FindEnabled(ctx context.Context) ([]*entity.ChainConfig, error)
    Update(ctx context.Context, config *entity.ChainConfig) error
    Delete(ctx context.Context, id uint64) error
    List(ctx context.Context) ([]*entity.ChainConfig, error)
    EnableChain(ctx context.Context, chainID uint64) error
    DisableChain(ctx context.Context, chainID uint64) error
}
```

#### 6.1.3 领域服务设计

```go
package service

import (
    "context"
    "defipro-backend/internal/blockchain-service/domain/entity"
    "defipro-backend/internal/blockchain-service/domain/repository"
    "errors"
    "math/big"
)

var (
    ErrBlockNotFound       = errors.New("block not found")
    ErrReceiptNotFound     = errors.New("receipt not found")
    ErrEventNotFound       = errors.New("event not found")
    ErrContractNotFound    = errors.New("contract not found")
    ErrChainNotFound       = errors.New("chain not found")
    ErrInvalidBlockNumber  = errors.New("invalid block number")
    ErrSyncInProgress      = errors.New("sync in progress")
)

// BlockDomainService 区块领域服务
type BlockDomainService struct {
    blockRepo repository.BlockRepository
}

// NewBlockDomainService 创建区块领域服务
func NewBlockDomainService(blockRepo repository.BlockRepository) *BlockDomainService {
    return &BlockDomainService{blockRepo: blockRepo}
}

// CreateBlock 创建区块
func (s *BlockDomainService) CreateBlock(ctx context.Context, block *entity.Block) error {
    return s.blockRepo.Create(ctx, block)
}

// GetBlock 获取区块
func (s *BlockDomainService) GetBlock(ctx context.Context, number uint64) (*entity.Block, error) {
    return s.blockRepo.FindByNumber(ctx, number)
}

// GetLatestBlock 获取最新区块
func (s *BlockDomainService) GetLatestBlock(ctx context.Context) (*entity.Block, error) {
    return s.blockRepo.FindLatest(ctx)
}

// GetBlockByHash 根据哈希获取区块
func (s *BlockDomainService) GetBlockByHash(ctx context.Context, hash string) (*entity.Block, error) {
    return s.blockRepo.FindByHash(ctx, hash)
}

// GetBlocksByTimeRange 获取时间范围内的区块
func (s *BlockDomainService) GetBlocksByTimeRange(ctx context.Context, startTime, endTime time.Time) ([]*entity.Block, error) {
    return s.blockRepo.FindByTimeRange(ctx, startTime, endTime)
}

// ContractEventDomainService 合约事件领域服务
type ContractEventDomainService struct {
    eventRepo repository.ContractEventRepository
}

// NewContractEventDomainService 创建合约事件领域服务
func NewContractEventDomainService(eventRepo repository.ContractEventRepository) *ContractEventDomainService {
    return &ContractEventDomainService{eventRepo: eventRepo}
}

// CreateEvent 创建事件
func (s *ContractEventDomainService) CreateEvent(ctx context.Context, event *entity.ContractEvent) error {
    return s.eventRepo.Create(ctx, event)
}

// GetEvent 获取事件
func (s *ContractEventDomainService) GetEvent(ctx context.Context, id uint64) (*entity.ContractEvent, error) {
    return s.eventRepo.FindByID(ctx, id)
}

// GetEventsByTxHash 获取交易的事件列表
func (s *ContractEventDomainService) GetEventsByTxHash(ctx context.Context, txHash string) ([]*entity.ContractEvent, error) {
    return s.eventRepo.FindByTxHash(ctx, txHash)
}

// GetEventsByContract 获取合约的事件列表
func (s *ContractEventDomainService) GetEventsByContract(ctx context.Context, contractAddress string, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    return s.eventRepo.FindByContract(ctx, contractAddress, page, pageSize)
}

// GetEventsByName 获取特定名称的事件列表
func (s *ContractEventDomainService) GetEventsByName(ctx context.Context, eventName string, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    return s.eventRepo.FindByEventName(ctx, eventName, page, pageSize)
}

// GetEventsByTimeRange 获取时间范围内的事件列表
func (s *ContractEventDomainService) GetEventsByTimeRange(ctx context.Context, startTime, endTime time.Time, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    return s.eventRepo.FindByTimeRange(ctx, startTime, endTime, page, pageSize)
}

// SyncDomainService 同步领域服务
type SyncDomainService struct {
    syncStatusRepo repository.SyncStatusRepository
    blockRepo      repository.BlockRepository
}

// NewSyncDomainService 创建同步领域服务
func NewSyncDomainService(
    syncStatusRepo repository.SyncStatusRepository,
    blockRepo repository.BlockRepository,
) *SyncDomainService {
    return &SyncDomainService{
        syncStatusRepo: syncStatusRepo,
        blockRepo:      blockRepo,
    }
}

// GetSyncStatus 获取同步状态
func (s *SyncDomainService) GetSyncStatus(ctx context.Context, chainID uint64) (*entity.SyncStatus, error) {
    return s.syncStatusRepo.FindByChainID(ctx, chainID)
}

// UpdateSyncProgress 更新同步进度
func (s *SyncDomainService) UpdateSyncProgress(ctx context.Context, chainID, currentBlock, latestBlock uint64) error {
    return s.syncStatusRepo.UpdateBlockNumber(ctx, chainID, currentBlock, latestBlock)
}

// MarkSynced 标记已同步
func (s *SyncDomainService) MarkSynced(ctx context.Context, chainID uint64) error {
    return s.syncStatusRepo.UpdateSyncStatus(ctx, chainID, true)
}

// CalculateSyncSpeed 计算同步速度
func (s *SyncDomainService) CalculateSyncSpeed(ctx context.Context, chainID uint64) (string, error) {
    syncStatus, err := s.syncStatusRepo.FindByChainID(ctx, chainID)
    if err != nil {
        return "", err
    }
    
    if syncStatus.LastSyncTime.IsZero() {
        return "0 blocks/s", nil
    }
    
    elapsed := time.Since(syncStatus.LastSyncTime).Seconds()
    if elapsed == 0 {
        return "0 blocks/s", nil
    }
    
    blocksPerSecond := float64(syncStatus.CurrentBlock) / elapsed
    return fmt.Sprintf("%.2f blocks/s", blocksPerSecond), nil
}

// ContractDomainService 合约领域服务
type ContractDomainService struct {
    contractRepo repository.ContractRepository
}

// NewContractDomainService 创建合约领域服务
func NewContractDomainService(contractRepo repository.ContractRepository) *ContractDomainService {
    return &ContractDomainService{contractRepo: contractRepo}
}

// CreateContract 创建合约
func (s *ContractDomainService) CreateContract(ctx context.Context, contract *entity.Contract) error {
    return s.contractRepo.Create(ctx, contract)
}

// GetContract 获取合约
func (s *ContractDomainService) GetContract(ctx context.Context, id uint64) (*entity.Contract, error) {
    return s.contractRepo.FindByID(ctx, id)
}

// GetContractByAddress 根据地址获取合约
func (s *ContractDomainService) GetContractByAddress(ctx context.Context, address string) (*entity.Contract, error) {
    return s.contractRepo.FindByAddress(ctx, address)
}

// GetContractsByType 根据类型获取合约列表
func (s *ContractDomainService) GetContractsByType(ctx context.Context, contractType entity.ContractType, page, pageSize int) ([]*entity.Contract, int64, error) {
    return s.contractRepo.FindByType(ctx, contractType, page, pageSize)
}

// GetContractsByChainID 根据链ID获取合约列表
func (s *ContractDomainService) GetContractsByChainID(ctx context.Context, chainID uint64, page, pageSize int) ([]*entity.Contract, int64, error) {
    return s.contractRepo.FindByChainID(ctx, chainID, page, pageSize)
}

// UpdateContract 更新合约
func (s *ContractDomainService) UpdateContract(ctx context.Context, contract *entity.Contract) error {
    return s.contractRepo.Update(ctx, contract)
}

// ChainConfigDomainService 链配置领域服务
type ChainConfigDomainService struct {
    chainConfigRepo repository.ChainConfigRepository
}

// NewChainConfigDomainService 创建链配置领域服务
func NewChainConfigDomainService(chainConfigRepo repository.ChainConfigRepository) *ChainConfigDomainService {
    return &ChainConfigDomainService{chainConfigRepo: chainConfigRepo}
}

// CreateChainConfig 创建链配置
func (s *ChainConfigDomainService) CreateChainConfig(ctx context.Context, config *entity.ChainConfig) error {
    return s.chainConfigRepo.Create(ctx, config)
}

// GetChainConfig 获取链配置
func (s *ChainConfigDomainService) GetChainConfig(ctx context.Context, id uint64) (*entity.ChainConfig, error) {
    return s.chainConfigRepo.FindByID(ctx, id)
}

// GetChainConfigByChainID 根据链ID获取配置
func (s *ChainConfigDomainService) GetChainConfigByChainID(ctx context.Context, chainID uint64) (*entity.ChainConfig, error) {
    return s.chainConfigRepo.FindByChainID(ctx, chainID)
}

// GetEnabledChains 获取启用的链列表
func (s *ChainConfigDomainService) GetEnabledChains(ctx context.Context) ([]*entity.ChainConfig, error) {
    return s.chainConfigRepo.FindEnabled(ctx)
}

// UpdateChainConfig 更新链配置
func (s *ChainConfigDomainService) UpdateChainConfig(ctx context.Context, config *entity.ChainConfig) error {
    return s.chainConfigRepo.Update(ctx, config)
}

// EnableChain 启用链
func (s *ChainConfigDomainService) EnableChain(ctx context.Context, chainID uint64) error {
    return s.chainConfigRepo.EnableChain(ctx, chainID)
}

// DisableChain 禁用链
func (s *ChainConfigDomainService) DisableChain(ctx context.Context, chainID uint64) error {
    return s.chainConfigRepo.DisableChain(ctx, chainID)
}
```

### 6.2 应用层设计

#### 6.2.1 应用服务设计

```go
package application

import (
    "context"
    "defipro-backend/internal/blockchain-service/domain/entity"
    "defipro-backend/internal/blockchain-service/domain/repository"
    "defipro-backend/internal/blockchain-service/domain/service"
    "time"
)

// BlockchainApplicationService 区块链应用服务
type BlockchainApplicationService struct {
    blockRepo          repository.BlockRepository
    receiptRepo        repository.TransactionReceiptRepository
    eventRepo          repository.ContractEventRepository
    syncStatusRepo     repository.SyncStatusRepository
    contractRepo       repository.ContractRepository
    chainConfigRepo    repository.ChainConfigRepository
    blockDomainSvc     *service.BlockDomainService
    eventDomainSvc     *service.ContractEventDomainService
    syncDomainSvc      *service.SyncDomainService
    contractDomainSvc  *service.ContractDomainService
    chainConfigDomainSvc *service.ChainConfigDomainService
}

// NewBlockchainApplicationService 创建区块链应用服务
func NewBlockchainApplicationService(
    blockRepo repository.BlockRepository,
    receiptRepo repository.TransactionReceiptRepository,
    eventRepo repository.ContractEventRepository,
    syncStatusRepo repository.SyncStatusRepository,
    contractRepo repository.ContractRepository,
    chainConfigRepo repository.ChainConfigRepository,
) *BlockchainApplicationService {
    return &BlockchainApplicationService{
        blockRepo:          blockRepo,
        receiptRepo:        receiptRepo,
        eventRepo:          eventRepo,
        syncStatusRepo:     syncStatusRepo,
        contractRepo:       contractRepo,
        chainConfigRepo:    chainConfigRepo,
        blockDomainSvc:     service.NewBlockDomainService(blockRepo),
        eventDomainSvc:     service.NewContractEventDomainService(eventRepo),
        syncDomainSvc:      service.NewSyncDomainService(syncStatusRepo, blockRepo),
        contractDomainSvc:  service.NewContractDomainService(contractRepo),
        chainConfigDomainSvc: service.NewChainConfigDomainService(chainConfigRepo),
    }
}

// CreateBlock 创建区块
func (s *BlockchainApplicationService) CreateBlock(ctx context.Context, block *entity.Block) error {
    return s.blockDomainSvc.CreateBlock(ctx, block)
}

// GetBlock 获取区块
func (s *BlockchainApplicationService) GetBlock(ctx context.Context, number uint64) (*entity.Block, error) {
    return s.blockDomainSvc.GetBlock(ctx, number)
}

// GetBlockByHash 根据哈希获取区块
func (s *BlockchainApplicationService) GetBlockByHash(ctx context.Context, hash string) (*entity.Block, error) {
    return s.blockDomainSvc.GetBlockByHash(ctx, hash)
}

// GetLatestBlock 获取最新区块
func (s *BlockchainApplicationService) GetLatestBlock(ctx context.Context) (*entity.Block, error) {
    return s.blockDomainSvc.GetLatestBlock(ctx)
}

// GetBlocksByTimeRange 获取时间范围内的区块
func (s *BlockchainApplicationService) GetBlocksByTimeRange(ctx context.Context, startTime, endTime time.Time) ([]*entity.Block, error) {
    return s.blockDomainSvc.GetBlocksByTimeRange(ctx, startTime, endTime)
}

// CreateReceipt 创建交易收据
func (s *BlockchainApplicationService) CreateReceipt(ctx context.Context, receipt *entity.TransactionReceipt) error {
    return s.receiptRepo.Create(ctx, receipt)
}

// GetReceipt 获取交易收据
func (s *BlockchainApplicationService) GetReceipt(ctx context.Context, txHash string) (*entity.TransactionReceipt, error) {
    return s.receiptRepo.FindByTxHash(ctx, txHash)
}

// CreateEvent 创建事件
func (s *BlockchainApplicationService) CreateEvent(ctx context.Context, event *entity.ContractEvent) error {
    return s.eventDomainSvc.CreateEvent(ctx, event)
}

// GetEvent 获取事件
func (s *BlockchainApplicationService) GetEvent(ctx context.Context, id uint64) (*entity.ContractEvent, error) {
    return s.eventDomainSvc.GetEvent(ctx, id)
}

// GetEventsByTxHash 获取交易的事件列表
func (s *BlockchainApplicationService) GetEventsByTxHash(ctx context.Context, txHash string) ([]*entity.ContractEvent, error) {
    return s.eventDomainSvc.GetEventsByTxHash(ctx, txHash)
}

// GetEventsByContract 获取合约的事件列表
func (s *BlockchainApplicationService) GetEventsByContract(ctx context.Context, contractAddress string, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    return s.eventDomainSvc.GetEventsByContract(ctx, contractAddress, page, pageSize)
}

// GetEventsByName 获取特定名称的事件列表
func (s *BlockchainApplicationService) GetEventsByName(ctx context.Context, eventName string, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    return s.eventDomainSvc.GetEventsByName(ctx, eventName, page, pageSize)
}

// GetEventsByTimeRange 获取时间范围内的事件列表
func (s *BlockchainApplicationService) GetEventsByTimeRange(ctx context.Context, startTime, endTime time.Time, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    return s.eventDomainSvc.GetEventsByTimeRange(ctx, startTime, endTime, page, pageSize)
}

// GetSyncStatus 获取同步状态
func (s *BlockchainApplicationService) GetSyncStatus(ctx context.Context, chainID uint64) (*entity.SyncStatus, error) {
    return s.syncDomainSvc.GetSyncStatus(ctx, chainID)
}

// GetAllSyncStatus 获取所有同步状态
func (s *BlockchainApplicationService) GetAllSyncStatus(ctx context.Context) ([]*entity.SyncStatus, error) {
    return s.syncStatusRepo.List(ctx)
}

// UpdateSyncProgress 更新同步进度
func (s *BlockchainApplicationService) UpdateSyncProgress(ctx context.Context, chainID, currentBlock, latestBlock uint64) error {
    return s.syncDomainSvc.UpdateSyncProgress(ctx, chainID, currentBlock, latestBlock)
}

// MarkSynced 标记已同步
func (s *BlockchainApplicationService) MarkSynced(ctx context.Context, chainID uint64) error {
    return s.syncDomainSvc.MarkSynced(ctx, chainID)
}

// CalculateSyncSpeed 计算同步速度
func (s *BlockchainApplicationService) CalculateSyncSpeed(ctx context.Context, chainID uint64) (string, error) {
    return s.syncDomainSvc.CalculateSyncSpeed(ctx, chainID)
}

// CreateContract 创建合约
func (s *BlockchainApplicationService) CreateContract(ctx context.Context, contract *entity.Contract) error {
    return s.contractDomainSvc.CreateContract(ctx, contract)
}

// GetContract 获取合约
func (s *BlockchainApplicationService) GetContract(ctx context.Context, id uint64) (*entity.Contract, error) {
    return s.contractDomainSvc.GetContract(ctx, id)
}

// GetContractByAddress 根据地址获取合约
func (s *BlockchainApplicationService) GetContractByAddress(ctx context.Context, address string) (*entity.Contract, error) {
    return s.contractDomainSvc.GetContractByAddress(ctx, address)
}

// GetContractsByType 根据类型获取合约列表
func (s *BlockchainApplicationService) GetContractsByType(ctx context.Context, contractType entity.ContractType, page, pageSize int) ([]*entity.Contract, int64, error) {
    return s.contractDomainSvc.GetContractsByType(ctx, contractType, page, pageSize)
}

// GetContractsByChainID 根据链ID获取合约列表
func (s *BlockchainApplicationService) GetContractsByChainID(ctx context.Context, chainID uint64, page, pageSize int) ([]*entity.Contract, int64, error) {
    return s.contractDomainSvc.GetContractsByChainID(ctx, chainID, page, pageSize)
}

// UpdateContract 更新合约
func (s *BlockchainApplicationService) UpdateContract(ctx context.Context, contract *entity.Contract) error {
    return s.contractDomainSvc.UpdateContract(ctx, contract)
}

// CreateChainConfig 创建链配置
func (s *BlockchainApplicationService) CreateChainConfig(ctx context.Context, config *entity.ChainConfig) error {
    return s.chainConfigDomainSvc.CreateChainConfig(ctx, config)
}

// GetChainConfig 获取链配置
func (s *BlockchainApplicationService) GetChainConfig(ctx context.Context, id uint64) (*entity.ChainConfig, error) {
    return s.chainConfigDomainSvc.GetChainConfig(ctx, id)
}

// GetChainConfigByChainID 根据链ID获取配置
func (s *BlockchainApplicationService) GetChainConfigByChainID(ctx context.Context, chainID uint64) (*entity.ChainConfig, error) {
    return s.chainConfigDomainSvc.GetChainConfigByChainID(ctx, chainID)
}

// GetAllChainConfigs 获取所有链配置
func (s *BlockchainApplicationService) GetAllChainConfigs(ctx context.Context) ([]*entity.ChainConfig, error) {
    return s.chainConfigRepo.List(ctx)
}

// GetEnabledChains 获取启用的链列表
func (s *BlockchainApplicationService) GetEnabledChains(ctx context.Context) ([]*entity.ChainConfig, error) {
    return s.chainConfigDomainSvc.GetEnabledChains(ctx)
}

// UpdateChainConfig 更新链配置
func (s *BlockchainApplicationService) UpdateChainConfig(ctx context.Context, config *entity.ChainConfig) error {
    return s.chainConfigDomainSvc.UpdateChainConfig(ctx, config)
}

// EnableChain 启用链
func (s *BlockchainApplicationService) EnableChain(ctx context.Context, chainID uint64) error {
    return s.chainConfigDomainSvc.EnableChain(ctx, chainID)
}

// DisableChain 禁用链
func (s *BlockchainApplicationService) DisableChain(ctx context.Context, chainID uint64) error {
    return s.chainConfigDomainSvc.DisableChain(ctx, chainID)
}
```

#### 6.2.2 请求/响应模型设计

```go
package application

import (
    "defipro-backend/internal/blockchain-service/domain/entity"
    "time"
)

// CreateBlockRequest 创建区块请求
type CreateBlockRequest struct {
    Number        uint64
    Hash          string
    ParentHash    string
    Timestamp     time.Time
    Transactions  uint64
    GasUsed       uint64
    GasLimit      uint64
    BaseFeePerGas string
    Miner        string
    Size         uint64
}

// CreateContractRequest 创建合约请求
type CreateContractRequest struct {
    Address     string
    Name        string
    Symbol      string
    Type        entity.ContractType
    ChainID     uint64
    BlockNumber uint64
    TxHash      string
    ABI         string
}

// CreateChainConfigRequest 创建链配置请求
type CreateChainConfigRequest struct {
    ChainID        uint64
    Name           string
    Symbol         string
    RPCURL         string
    WSSURL         string
    ExplorerURL    string
    NativeCurrency string
    BlockTime      uint64
    StartBlock     uint64
}

// BlockResponse 区块响应
type BlockResponse struct {
    Number        uint64
    Hash          string
    ParentHash    string
    Timestamp     time.Time
    Transactions  uint64
    GasUsed       uint64
    GasLimit      uint64
    BaseFeePerGas string
    Miner        string
    Size         uint64
}

// ContractResponse 合约响应
type ContractResponse struct {
    ID           uint64
    Address      string
    Name         string
    Symbol       string
    Type         entity.ContractType
    ChainID      uint64
    BlockNumber  uint64
    TxHash       string
    CreatedAt    time.Time
}

// ChainConfigResponse 链配置响应
type ChainConfigResponse struct {
    ID            uint64
    ChainID       uint64
    Name          string
    Symbol        string
    RPCURL        string
    WSSURL        string
    ExplorerURL   string
    NativeCurrency string
    BlockTime     uint64
    StartBlock    uint64
    Enabled       bool
}

// SyncStatusResponse 同步状态响应
type SyncStatusResponse struct {
    ChainID       uint64
    CurrentBlock  uint64
    LatestBlock   uint64
    Synced        bool
    LastSyncTime  time.Time
    SyncSpeed     string
}
```

### 6.3 基础设施层设计

#### 6.3.1 数据库实现

```go
package persistence

import (
    "context"
    "defipro-backend/internal/blockchain-service/domain/entity"
    "defipro-backend/internal/blockchain-service/domain/repository"
    "gorm.io/gorm"
    "time"
)

// BlockRepositoryImpl 区块仓储实现
type BlockRepositoryImpl struct {
    db *gorm.DB
}

// NewBlockRepository 创建区块仓储
func NewBlockRepository(db *gorm.DB) repository.BlockRepository {
    return &BlockRepositoryImpl{db: db}
}

// Create 创建区块
func (r *BlockRepositoryImpl) Create(ctx context.Context, block *entity.Block) error {
    return r.db.WithContext(ctx).Create(block).Error
}

// FindByNumber 根据区块号查找区块
func (r *BlockRepositoryImpl) FindByNumber(ctx context.Context, number uint64) (*entity.Block, error) {
    var block entity.Block
    err := r.db.WithContext(ctx).Where("number = ?", number).First(&block).Error
    if err != nil {
        return nil, err
    }
    return &block, nil
}

// FindByHash 根据哈希查找区块
func (r *BlockRepositoryImpl) FindByHash(ctx context.Context, hash string) (*entity.Block, error) {
    var block entity.Block
    err := r.db.WithContext(ctx).Where("hash = ?", hash).First(&block).Error
    if err != nil {
        return nil, err
    }
    return &block, nil
}

// FindLatest 查找最新区块
func (r *BlockRepositoryImpl) FindLatest(ctx context.Context) (*entity.Block, error) {
    var block entity.Block
    err := r.db.WithContext(ctx).Order("number DESC").First(&block).Error
    if err != nil {
        return nil, err
    }
    return &block, nil
}

// FindByTimeRange 根据时间范围查找区块
func (r *BlockRepositoryImpl) FindByTimeRange(ctx context.Context, startTime, endTime time.Time) ([]*entity.Block, error) {
    var blocks []*entity.Block
    err := r.db.WithContext(ctx).
        Where("timestamp >= ? AND timestamp <= ?", startTime, endTime).
        Order("number ASC").
        Find(&blocks).Error
    return blocks, err
}

// Delete 删除区块
func (r *BlockRepositoryImpl) Delete(ctx context.Context, number uint64) error {
    return r.db.WithContext(ctx).Where("number = ?", number).Delete(&entity.Block{}).Error
}

// GetBlockCount 获取区块数量
func (r *BlockRepositoryImpl) GetBlockCount(ctx context.Context) (int64, error) {
    var count int64
    err := r.db.WithContext(ctx).Model(&entity.Block{}).Count(&count).Error
    return count, err
}

// ContractEventRepositoryImpl 合约事件仓储实现
type ContractEventRepositoryImpl struct {
    db *gorm.DB
}

// NewContractEventRepository 创建合约事件仓储
func NewContractEventRepository(db *gorm.DB) repository.ContractEventRepository {
    return &ContractEventRepositoryImpl{db: db}
}

// Create 创建事件
func (r *ContractEventRepositoryImpl) Create(ctx context.Context, event *entity.ContractEvent) error {
    return r.db.WithContext(ctx).Create(event).Error
}

// FindByID 根据ID查找事件
func (r *ContractEventRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.ContractEvent, error) {
    var event entity.ContractEvent
    err := r.db.WithContext(ctx).First(&event, id).Error
    if err != nil {
        return nil, err
    }
    return &event, nil
}

// FindByTxHash 根据交易哈希查找事件
func (r *ContractEventRepositoryImpl) FindByTxHash(ctx context.Context, txHash string) ([]*entity.ContractEvent, error) {
    var events []*entity.ContractEvent
    err := r.db.WithContext(ctx).Where("tx_hash = ?", txHash).Order("log_index ASC").Find(&events).Error
    return events, err
}

// FindByContract 根据合约地址查找事件
func (r *ContractEventRepositoryImpl) FindByContract(ctx context.Context, contractAddress string, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    var events []*entity.ContractEvent
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.ContractEvent{}).Where("contract_address = ?", contractAddress)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("block_number DESC, log_index DESC").Find(&events).Error
    
    return events, total, err
}

// FindByEventName 根据事件名称查找事件
func (r *ContractEventRepositoryImpl) FindByEventName(ctx context.Context, eventName string, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    var events []*entity.ContractEvent
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.ContractEvent{}).Where("event_name = ?", eventName)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("block_number DESC, log_index DESC").Find(&events).Error
    
    return events, total, err
}

// FindByTimeRange 根据时间范围查找事件
func (r *ContractEventRepositoryImpl) FindByTimeRange(ctx context.Context, startTime, endTime time.Time, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    var events []*entity.ContractEvent
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.ContractEvent{}).
        Where("created_at >= ? AND created_at <= ?", startTime, endTime)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("block_number DESC, log_index DESC").Find(&events).Error
    
    return events, total, err
}

// Delete 删除事件
func (r *ContractEventRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.ContractEvent{}, id).Error
}

// List 获取事件列表
func (r *ContractEventRepositoryImpl) List(ctx context.Context, page, pageSize int) ([]*entity.ContractEvent, int64, error) {
    var events []*entity.ContractEvent
    var total int64
    
    offset := (page - 1) * pageSize
    
    r.db.WithContext(ctx).Model(&entity.ContractEvent{}).Count(&total)
    err := r.db.WithContext(ctx).Offset(offset).Limit(pageSize).Order("block_number DESC, log_index DESC").Find(&events).Error
    
    return events, total, err
}

// SyncStatusRepositoryImpl 同步状态仓储实现
type SyncStatusRepositoryImpl struct {
    db *gorm.DB
}

// NewSyncStatusRepository 创建同步状态仓储
func NewSyncStatusRepository(db *gorm.DB) repository.SyncStatusRepository {
    return &SyncStatusRepositoryImpl{db: db}
}

// Create 创建同步状态
func (r *SyncStatusRepositoryImpl) Create(ctx context.Context, status *entity.SyncStatus) error {
    return r.db.WithContext(ctx).Create(status).Error
}

// FindByChainID 根据链ID查找同步状态
func (r *SyncStatusRepositoryImpl) FindByChainID(ctx context.Context, chainID uint64) (*entity.SyncStatus, error) {
    var status entity.SyncStatus
    err := r.db.WithContext(ctx).Where("chain_id = ?", chainID).First(&status).Error
    if err != nil {
        return nil, err
    }
    return &status, nil
}

// FindLatest 查找最新同步状态
func (r *SyncStatusRepositoryImpl) FindLatest(ctx context.Context) (*entity.SyncStatus, error) {
    var status entity.SyncStatus
    err := r.db.WithContext(ctx).Order("updated_at DESC").First(&status).Error
    if err != nil {
        return nil, err
    }
    return &status, nil
}

// Update 更新同步状态
func (r *SyncStatusRepositoryImpl) Update(ctx context.Context, status *entity.SyncStatus) error {
    return r.db.WithContext(ctx).Save(status).Error
}

// UpdateBlockNumber 更新区块号
func (r *SyncStatusRepositoryImpl) UpdateBlockNumber(ctx context.Context, chainID, currentBlock, latestBlock uint64) error {
    now := time.Now()
    return r.db.WithContext(ctx).Model(&entity.SyncStatus{}).Where("chain_id = ?", chainID).Updates(map[string]interface{}{
        "current_block":  currentBlock,
        "latest_block":   latestBlock,
        "synced":         currentBlock >= latestBlock,
        "last_sync_time": now,
    }).Error
}

// UpdateSyncStatus 更新同步状态
func (r *SyncStatusRepositoryImpl) UpdateSyncStatus(ctx context.Context, chainID uint64, synced bool) error {
    return r.db.WithContext(ctx).Model(&entity.SyncStatus{}).Where("chain_id = ?", chainID).Update("synced", synced).Error
}

// Delete 删除同步状态
func (r *SyncStatusRepositoryImpl) Delete(ctx context.Context, chainID uint64) error {
    return r.db.WithContext(ctx).Where("chain_id = ?", chainID).Delete(&entity.SyncStatus{}).Error
}

// List 获取同步状态列表
func (r *SyncStatusRepositoryImpl) List(ctx context.Context) ([]*entity.SyncStatus, error) {
    var statuses []*entity.SyncStatus
    err := r.db.WithContext(ctx).Find(&statuses).Error
    return statuses, err
}

// ContractRepositoryImpl 合约仓储实现
type ContractRepositoryImpl struct {
    db *gorm.DB
}

// NewContractRepository 创建合约仓储
func NewContractRepository(db *gorm.DB) repository.ContractRepository {
    return &ContractRepositoryImpl{db: db}
}

// Create 创建合约
func (r *ContractRepositoryImpl) Create(ctx context.Context, contract *entity.Contract) error {
    return r.db.WithContext(ctx).Create(contract).Error
}

// FindByID 根据ID查找合约
func (r *ContractRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.Contract, error) {
    var contract entity.Contract
    err := r.db.WithContext(ctx).First(&contract, id).Error
    if err != nil {
        return nil, err
    }
    return &contract, nil
}

// FindByAddress 根据地址查找合约
func (r *ContractRepositoryImpl) FindByAddress(ctx context.Context, address string) (*entity.Contract, error) {
    var contract entity.Contract
    err := r.db.WithContext(ctx).Where("address = ?", address).First(&contract).Error
    if err != nil {
        return nil, err
    }
    return &contract, nil
}

// FindByType 根据类型查找合约
func (r *ContractRepositoryImpl) FindByType(ctx context.Context, contractType entity.ContractType, page, pageSize int) ([]*entity.Contract, int64, error) {
    var contracts []*entity.Contract
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Contract{}).Where("type = ?", contractType)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&contracts).Error
    
    return contracts, total, err
}

// FindByChainID 根据链ID查找合约
func (r *ContractRepositoryImpl) FindByChainID(ctx context.Context, chainID uint64, page, pageSize int) ([]*entity.Contract, int64, error) {
    var contracts []*entity.Contract
    var total int64
    
    offset := (page - 1) * pageSize
    
    query := r.db.WithContext(ctx).Model(&entity.Contract{}).Where("chain_id = ?", chainID)
    query.Count(&total)
    err := query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&contracts).Error
    
    return contracts, total, err
}

// Update 更新合约
func (r *ContractRepositoryImpl) Update(ctx context.Context, contract *entity.Contract) error {
    return r.db.WithContext(ctx).Save(contract).Error
}

// Delete 删除合约
func (r *ContractRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.Contract{}, id).Error
}

// List 获取合约列表
func (r *ContractRepositoryImpl) List(ctx context.Context, page, pageSize int) ([]*entity.Contract, int64, error) {
    var contracts []*entity.Contract
    var total int64
    
    offset := (page - 1) * pageSize
    
    r.db.WithContext(ctx).Model(&entity.Contract{}).Count(&total)
    err := r.db.WithContext(ctx).Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&contracts).Error
    
    return contracts, total, err
}

// ChainConfigRepositoryImpl 链配置仓储实现
type ChainConfigRepositoryImpl struct {
    db *gorm.DB
}

// NewChainConfigRepository 创建链配置仓储
func NewChainConfigRepository(db *gorm.DB) repository.ChainConfigRepository {
    return &ChainConfigRepositoryImpl{db: db}
}

// Create 创建链配置
func (r *ChainConfigRepositoryImpl) Create(ctx context.Context, config *entity.ChainConfig) error {
    return r.db.WithContext(ctx).Create(config).Error
}

// FindByID 根据ID查找链配置
func (r *ChainConfigRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.ChainConfig, error) {
    var config entity.ChainConfig
    err := r.db.WithContext(ctx).First(&config, id).Error
    if err != nil {
        return nil, err
    }
    return &config, nil
}

// FindByChainID 根据链ID查找配置
func (r *ChainConfigRepositoryImpl) FindByChainID(ctx context.Context, chainID uint64) (*entity.ChainConfig, error) {
    var config entity.ChainConfig
    err := r.db.WithContext(ctx).Where("chain_id = ?", chainID).First(&config).Error
    if err != nil {
        return nil, err
    }
    return &config, nil
}

// FindEnabled 查找启用的链配置
func (r *ChainConfigRepositoryImpl) FindEnabled(ctx context.Context) ([]*entity.ChainConfig, error) {
    var configs []*entity.ChainConfig
    err := r.db.WithContext(ctx).Where("enabled = ?", true).Find(&configs).Error
    return configs, err
}

// Update 更新链配置
func (r *ChainConfigRepositoryImpl) Update(ctx context.Context, config *entity.ChainConfig) error {
    return r.db.WithContext(ctx).Save(config).Error
}

// Delete 删除链配置
func (r *ChainConfigRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.ChainConfig{}, id).Error
}

// List 获取链配置列表
func (r *ChainConfigRepositoryImpl) List(ctx context.Context) ([]*entity.ChainConfig, error) {
    var configs []*entity.ChainConfig
    err := r.db.WithContext(ctx).Find(&configs).Error
    return configs, err
}

// EnableChain 启用链
func (r *ChainConfigRepositoryImpl) EnableChain(ctx context.Context, chainID uint64) error {
    return r.db.WithContext(ctx).Model(&entity.ChainConfig{}).Where("chain_id = ?", chainID).Update("enabled", true).Error
}

// DisableChain 禁用链
func (r *ChainConfigRepositoryImpl) DisableChain(ctx context.Context, chainID uint64) error {
    return r.db.WithContext(ctx).Model(&entity.ChainConfig{}).Where("chain_id = ?", chainID).Update("enabled", false).Error
}
```

### 6.4 API层设计

#### 6.4.1 HTTP处理器

```go
package api

import (
    "defipro-backend/internal/blockchain-service/application"
    "github.com/gin-gonic/gin"
    "net/http"
    "strconv"
    "time"
)

// BlockchainHandler 区块链处理器
type BlockchainHandler struct {
    appService *application.BlockchainApplicationService
}

// NewBlockchainHandler 创建区块链处理器
func NewBlockchainHandler(appService *application.BlockchainApplicationService) *BlockchainHandler {
    return &BlockchainHandler{appService: appService}
}

// RegisterRoutes 注册路由
func (h *BlockchainHandler) RegisterRoutes(router *gin.Engine) {
    api := router.Group("/api/v1/blockchain")
    {
        // 区块相关
        api.GET("/blocks", h.ListBlocks)
        api.GET("/blocks/:number", h.GetBlock)
        api.GET("/blocks/hash/:hash", h.GetBlockByHash)
        api.GET("/blocks/latest", h.GetLatestBlock)
        api.GET("/blocks/range", h.GetBlocksByTimeRange)
        
        // 交易收据相关
        api.GET("/receipts/:txHash", h.GetReceipt)
        
        // 事件相关
        api.GET("/events", h.ListEvents)
        api.GET("/events/:id", h.GetEvent)
        api.GET("/events/tx/:txHash", h.GetEventsByTxHash)
        api.GET("/events/contract/:address", h.GetEventsByContract)
        api.GET("/events/name/:eventName", h.GetEventsByName)
        api.GET("/events/range", h.GetEventsByTimeRange)
        
        // 同步状态相关
        api.GET("/sync/status", h.GetAllSyncStatus)
        api.GET("/sync/status/:chainId", h.GetSyncStatus)
        api.POST("/sync/progress", h.UpdateSyncProgress)
        api.POST("/sync/mark/:chainId", h.MarkSynced)
        
        // 合约相关
        api.GET("/contracts", h.ListContracts)
        api.GET("/contracts/:id", h.GetContract)
        api.GET("/contracts/address/:address", h.GetContractByAddress)
        api.GET("/contracts/type/:type", h.GetContractsByType)
        api.GET("/contracts/chain/:chainId", h.GetContractsByChainID)
        api.POST("/contracts", h.CreateContract)
        api.PUT("/contracts/:id", h.UpdateContract)
        
        // 链配置相关
        api.GET("/chains", h.GetAllChainConfigs)
        api.GET("/chains/:id", h.GetChainConfig)
        api.GET("/chains/chain/:chainId", h.GetChainConfigByChainID)
        api.GET("/chains/enabled", h.GetEnabledChains)
        api.POST("/chains", h.CreateChainConfig)
        api.PUT("/chains/:id", h.UpdateChainConfig)
        api.POST("/chains/:chainId/enable", h.EnableChain)
        api.POST("/chains/:chainId/disable", h.DisableChain)
    }
}

// GetBlock 获取区块
func (h *BlockchainHandler) GetBlock(c *gin.Context) {
    number, err := strconv.ParseUint(c.Param("number"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid block number"})
        return
    }
    
    block, err := h.appService.GetBlock(c.Request.Context(), number)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, block)
}

// GetBlockByHash 根据哈希获取区块
func (h *BlockchainHandler) GetBlockByHash(c *gin.Context) {
    hash := c.Param("hash")
    
    block, err := h.appService.GetBlockByHash(c.Request.Context(), hash)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, block)
}

// GetLatestBlock 获取最新区块
func (h *BlockchainHandler) GetLatestBlock(c *gin.Context) {
    block, err := h.appService.GetLatestBlock(c.Request.Context())
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, block)
}

// GetBlocksByTimeRange 获取时间范围内的区块
func (h *BlockchainHandler) GetBlocksByTimeRange(c *gin.Context) {
    startTimeStr := c.Query("start_time")
    endTimeStr := c.Query("end_time")
    
    startTime, err := time.Parse(time.RFC3339, startTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid start_time format"})
        return
    }
    
    endTime, err := time.Parse(time.RFC3339, endTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid end_time format"})
        return
    }
    
    blocks, err := h.appService.GetBlocksByTimeRange(c.Request.Context(), startTime, endTime)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "blocks": blocks,
    })
}

// GetReceipt 获取交易收据
func (h *BlockchainHandler) GetReceipt(c *gin.Context) {
    txHash := c.Param("txHash")
    
    receipt, err := h.appService.GetReceipt(c.Request.Context(), txHash)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, receipt)
}

// ListEvents 获取事件列表
func (h *BlockchainHandler) ListEvents(c *gin.Context) {
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    events, total, err := h.appService.ListEvents(c.Request.Context(), page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "events":     events,
        "total":      total,
        "page":       page,
        "page_size":  pageSize,
    })
}

// GetEvent 获取事件
func (h *BlockchainHandler) GetEvent(c *gin.Context) {
    id, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid event id"})
        return
    }
    
    event, err := h.appService.GetEvent(c.Request.Context(), id)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, event)
}

// GetEventsByTxHash 获取交易的事件列表
func (h *BlockchainHandler) GetEventsByTxHash(c *gin.Context) {
    txHash := c.Param("txHash")
    
    events, err := h.appService.GetEventsByTxHash(c.Request.Context(), txHash)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "events": events,
    })
}

// GetEventsByContract 获取合约的事件列表
func (h *BlockchainHandler) GetEventsByContract(c *gin.Context) {
    address := c.Param("address")
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    events, total, err := h.appService.GetEventsByContract(c.Request.Context(), address, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "events":     events,
        "total":      total,
        "page":       page,
        "page_size":  pageSize,
    })
}

// GetEventsByName 获取特定名称的事件列表
func (h *BlockchainHandler) GetEventsByName(c *gin.Context) {
    eventName := c.Param("eventName")
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    events, total, err := h.appService.GetEventsByName(c.Request.Context(), eventName, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "events":     events,
        "total":      total,
        "page":       page,
        "page_size":  pageSize,
    })
}

// GetEventsByTimeRange 获取时间范围内的事件列表
func (h *BlockchainHandler) GetEventsByTimeRange(c *gin.Context) {
    startTimeStr := c.Query("start_time")
    endTimeStr := c.Query("end_time")
    
    startTime, err := time.Parse(time.RFC3339, startTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid start_time format"})
        return
    }
    
    endTime, err := time.Parse(time.RFC3339, endTimeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid end_time format"})
        return
    }
    
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    events, total, err := h.appService.GetEventsByTimeRange(c.Request.Context(), startTime, endTime, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "events":     events,
        "total":      total,
        "page":       page,
        "page_size":  pageSize,
    })
}

// GetAllSyncStatus 获取所有同步状态
func (h *BlockchainHandler) GetAllSyncStatus(c *gin.Context) {
    statuses, err := h.appService.GetAllSyncStatus(c.Request.Context())
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "sync_statuses": statuses,
    })
}

// GetSyncStatus 获取同步状态
func (h *BlockchainHandler) GetSyncStatus(c *gin.Context) {
    chainID, err := strconv.ParseUint(c.Param("chainId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid chain id"})
        return
    }
    
    status, err := h.appService.GetSyncStatus(c.Request.Context(), chainID)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, status)
}

// UpdateSyncProgress 更新同步进度
func (h *BlockchainHandler) UpdateSyncProgress(c *gin.Context) {
    var req struct {
        ChainID      uint64 `json:"chain_id" binding:"required"`
        CurrentBlock uint64 `json:"current_block" binding:"required"`
        LatestBlock  uint64 `json:"latest_block" binding:"required"`
    }
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    if err := h.appService.UpdateSyncProgress(c.Request.Context(), req.ChainID, req.CurrentBlock, req.LatestBlock); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "sync progress updated successfully"})
}

// MarkSynced 标记已同步
func (h *BlockchainHandler) MarkSynced(c *gin.Context) {
    chainID, err := strconv.ParseUint(c.Param("chainId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid chain id"})
        return
    }
    
    if err := h.appService.MarkSynced(c.Request.Context(), chainID); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "chain marked as synced"})
}

// ListContracts 获取合约列表
func (h *BlockchainHandler) ListContracts(c *gin.Context) {
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    contracts, total, err := h.appService.ListContracts(c.Request.Context(), page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "contracts":  contracts,
        "total":      total,
        "page":       page,
        "page_size":  pageSize,
    })
}

// GetContract 获取合约
func (h *BlockchainHandler) GetContract(c *gin.Context) {
    id, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid contract id"})
        return
    }
    
    contract, err := h.appService.GetContract(c.Request.Context(), id)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, contract)
}

// GetContractByAddress 根据地址获取合约
func (h *BlockchainHandler) GetContractByAddress(c *gin.Context) {
    address := c.Param("address")
    
    contract, err := h.appService.GetContractByAddress(c.Request.Context(), address)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, contract)
}

// GetContractsByType 根据类型获取合约列表
func (h *BlockchainHandler) GetContractsByType(c *gin.Context) {
    typeStr := c.Param("type")
    contractType, err := strconv.Atoi(typeStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid contract type"})
        return
    }
    
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    contracts, total, err := h.appService.GetContractsByType(c.Request.Context(), entity.ContractType(contractType), page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "contracts":  contracts,
        "total":      total,
        "page":       page,
        "page_size":  pageSize,
    })
}

// GetContractsByChainID 根据链ID获取合约列表
func (h *BlockchainHandler) GetContractsByChainID(c *gin.Context) {
    chainID, err := strconv.ParseUint(c.Param("chainId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid chain id"})
        return
    }
    
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    contracts, total, err := h.appService.GetContractsByChainID(c.Request.Context(), chainID, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "contracts":  contracts,
        "total":      total,
        "page":       page,
        "page_size":  pageSize,
    })
}

// CreateContract 创建合约
func (h *BlockchainHandler) CreateContract(c *gin.Context) {
    var req application.CreateContractRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    contract := &entity.Contract{
        Address:     req.Address,
        Name:        req.Name,
        Symbol:      req.Symbol,
        Type:        req.Type,
        ChainID:     req.ChainID,
        BlockNumber: req.BlockNumber,
        TxHash:      req.TxHash,
        ABI:         req.ABI,
    }
    
    if err := h.appService.CreateContract(c.Request.Context(), contract); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusCreated, contract)
}

// UpdateContract 更新合约
func (h *BlockchainHandler) UpdateContract(c *gin.Context) {
    id, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid contract id"})
        return
    }
    
    var contract entity.Contract
    if err := c.ShouldBindJSON(&contract); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    contract.ID = id
    
    if err := h.appService.UpdateContract(c.Request.Context(), &contract); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "contract updated successfully"})
}

// GetAllChainConfigs 获取所有链配置
func (h *BlockchainHandler) GetAllChainConfigs(c *gin.Context) {
    configs, err := h.appService.GetAllChainConfigs(c.Request.Context())
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "chains": configs,
    })
}

// GetChainConfig 获取链配置
func (h *BlockchainHandler) GetChainConfig(c *gin.Context) {
    id, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid chain config id"})
        return
    }
    
    config, err := h.appService.GetChainConfig(c.Request.Context(), id)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, config)
}

// GetChainConfigByChainID 根据链ID获取配置
func (h *BlockchainHandler) GetChainConfigByChainID(c *gin.Context) {
    chainID, err := strconv.ParseUint(c.Param("chainId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid chain id"})
        return
    }
    
    config, err := h.appService.GetChainConfigByChainID(c.Request.Context(), chainID)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, config)
}

// GetEnabledChains 获取启用的链列表
func (h *BlockchainHandler) GetEnabledChains(c *gin.Context) {
    configs, err := h.appService.GetEnabledChains(c.Request.Context())
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "chains": configs,
    })
}

// CreateChainConfig 创建链配置
func (h *BlockchainHandler) CreateChainConfig(c *gin.Context) {
    var req application.CreateChainConfigRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    config := &entity.ChainConfig{
        ChainID:        req.ChainID,
        Name:           req.Name,
        Symbol:         req.Symbol,
        RPCURL:         req.RPCURL,
        WSSURL:         req.WSSURL,
        ExplorerURL:    req.ExplorerURL,
        NativeCurrency: req.NativeCurrency,
        BlockTime:      req.BlockTime,
        StartBlock:     req.StartBlock,
        Enabled:        true,
    }
    
    if err := h.appService.CreateChainConfig(c.Request.Context(), config); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusCreated, config)
}

// UpdateChainConfig 更新链配置
func (h *BlockchainHandler) UpdateChainConfig(c *gin.Context) {
    id, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid chain config id"})
        return
    }
    
    var config entity.ChainConfig
    if err := c.ShouldBindJSON(&config); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    config.ID = id
    
    if err := h.appService.UpdateChainConfig(c.Request.Context(), &config); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "chain config updated successfully"})
}

// EnableChain 启用链
func (h *BlockchainHandler) EnableChain(c *gin.Context) {
    chainID, err := strconv.ParseUint(c.Param("chainId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid chain id"})
        return
    }
    
    if err := h.appService.EnableChain(c.Request.Context(), chainID); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "chain enabled successfully"})
}

// DisableChain 禁用链
func (h *BlockchainHandler) DisableChain(c *gin.Context) {
    chainID, err := strconv.ParseUint(c.Param("chainId"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid chain id"})
        return
    }
    
    if err := h.appService.DisableChain(c.Request.Context(), chainID); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, gin.H{"message": "chain disabled successfully"})
}

// ListBlocks 获取区块列表
func (h *BlockchainHandler) ListBlocks(c *gin.Context) {
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
    
    blocks, err := h.appService.GetBlocksByTimeRange(c.Request.Context(), time.Time{}, time.Now())
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    total := len(blocks)
    start := (page - 1) * pageSize
    end := start + pageSize
    
    if start >= total {
        c.JSON(http.StatusOK, gin.H{
            "blocks":     []*entity.Block{},
            "total":      int64(total),
            "page":       page,
            "page_size":  pageSize,
        })
        return
    }
    
    if end > total {
        end = total
    }
    
    c.JSON(http.StatusOK, gin.H{
        "blocks":     blocks[start:end],
        "total":      int64(total),
        "page":       page,
        "page_size":  pageSize,
    })
}
```

---

## 7. Notification Service 详细设计

### 7.1 服务概述

Notification Service 负责管理系统的通知功能，包括站内消息、实时推送、邮件通知等多种通知方式。该服务通过 Kafka 接收其他服务的事件，并通过 WebSocket 实时推送给在线用户。

### 7.2 领域模型

#### 7.2.1 通知实体

```go
package entity

import "time"

type NotificationType int

const (
    NotificationTypeSystem NotificationType = iota
    NotificationTypeTransaction
    NotificationTypeLiquidity
    NotificationTypePriceAlert
    NotificationTypeAccount
    NotificationTypeGovernance
    NotificationTypeSecurity
)

type Notification struct {
    ID               uint64
    UserID           uint64
    Type             NotificationType
    Title            string
    Content          string
    IsRead           bool
    RelatedEntityID  uint64
    RelatedEntityType string
    Priority         int
    ExpiresAt        *time.Time
    CreatedAt        time.Time
    UpdatedAt        time.Time
}

func (n *Notification) MarkAsRead() {
    n.IsRead = true
    n.UpdatedAt = time.Now()
}

func (n *Notification) IsExpired() bool {
    if n.ExpiresAt == nil {
        return false
    }
    return time.Now().After(*n.ExpiresAt)
}
```

#### 7.2.2 通知偏好实体

```go
type NotificationPreference struct {
    ID                      uint64
    UserID                  uint64
    EnableSystemNotify      bool
    EnableTransactionNotify bool
    EnableLiquidityNotify   bool
    EnablePriceAlertNotify  bool
    EnableEmailNotify       bool
    EnablePushNotify        bool
    EmailAddress            string
    PushToken               string
    MinPriceChangePercent   float64
    CreatedAt               time.Time
    UpdatedAt               time.Time
}

func (p *NotificationPreference) IsNotifyEnabled(notifyType NotificationType) bool {
    switch notifyType {
    case NotificationTypeSystem:
        return p.EnableSystemNotify
    case NotificationTypeTransaction:
        return p.EnableTransactionNotify
    case NotificationTypeLiquidity:
        return p.EnableLiquidityNotify
    case NotificationTypePriceAlert:
        return p.EnablePriceAlertNotify
    default:
        return true
    }
}
```

#### 7.2.3 通知模板实体

```go
type NotificationTemplate struct {
    ID          uint64
    Name        string
    Type        NotificationType
    Title       string
    Content     string
    Variables   string
    IsEnabled   bool
    CreatedAt   time.Time
    UpdatedAt   time.Time
}
```

### 7.3 仓储接口

```go
package repository

import (
    "context"
    "defipro-backend/internal/notification-service/domain/entity"
)

type NotificationRepository interface {
    Create(ctx context.Context, notification *entity.Notification) error
    FindByID(ctx context.Context, id uint64) (*entity.Notification, error)
    FindByUserID(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.Notification, int64, error)
    FindUnreadByUserID(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.Notification, int64, error)
    Update(ctx context.Context, notification *entity.Notification) error
    Delete(ctx context.Context, id uint64) error
    MarkAsRead(ctx context.Context, notificationID uint64, userID uint64) error
    MarkAllAsRead(ctx context.Context, userID uint64) error
    CountUnread(ctx context.Context, userID uint64) (int64, error)
    DeleteExpired(ctx context.Context) (int64, error)
}

type NotificationPreferenceRepository interface {
    Create(ctx context.Context, preference *entity.NotificationPreference) error
    FindByUserID(ctx context.Context, userID uint64) (*entity.NotificationPreference, error)
    Update(ctx context.Context, preference *entity.NotificationPreference) error
    Delete(ctx context.Context, userID uint64) error
}

type NotificationTemplateRepository interface {
    Create(ctx context.Context, template *entity.NotificationTemplate) error
    FindByID(ctx context.Context, id uint64) (*entity.NotificationTemplate, error)
    FindByType(ctx context.Context, notifyType entity.NotificationType) ([]*entity.NotificationTemplate, error)
    FindAll(ctx context.Context) ([]*entity.NotificationTemplate, error)
    Update(ctx context.Context, template *entity.NotificationTemplate) error
    Delete(ctx context.Context, id uint64) error
}
```

### 7.4 领域服务

```go
package domain

import (
    "context"
    "encoding/json"
    "fmt"
    "log"
    "time"
    "defipro-backend/internal/notification-service/domain/entity"
    "defipro-backend/internal/notification-service/domain/repository"
    "defipro-backend/pkg/kafka"
)

type NotificationDomainService struct {
    notificationRepo repository.NotificationRepository
    preferenceRepo   repository.NotificationPreferenceRepository
    templateRepo     repository.NotificationTemplateRepository
    producer         kafka.Producer
    emailSender      EmailSender
    config           *NotificationConfig
}

type NotificationConfig struct {
    KafkaTopic      string
    EmailEnabled    bool
    PushEnabled     bool
    DefaultExpireHours int
}

type EmailSender interface {
    SendEmail(ctx context.Context, to, subject, body string) error
}

func NewNotificationDomainService(
    notificationRepo repository.NotificationRepository,
    preferenceRepo repository.NotificationPreferenceRepository,
    templateRepo repository.NotificationTemplateRepository,
    producer kafka.Producer,
    emailSender EmailSender,
    config *NotificationConfig,
) *NotificationDomainService {
    return &NotificationDomainService{
        notificationRepo: notificationRepo,
        preferenceRepo:   preferenceRepo,
        templateRepo:     templateRepo,
        producer:         producer,
        emailSender:      emailSender,
        config:           config,
    }
}

func (s *NotificationDomainService) CreateNotification(ctx context.Context, userID uint64, notifyType entity.NotificationType, title, content string, relatedEntityID uint64, relatedEntityType string) error {
    preference, err := s.preferenceRepo.FindByUserID(ctx, userID)
    if err != nil {
        log.Printf("Failed to get user preference: %v", err)
        preference = &entity.NotificationPreference{
            UserID:                  userID,
            EnableSystemNotify:      true,
            EnableTransactionNotify: true,
            EnableLiquidityNotify:   true,
            EnablePriceAlertNotify:  true,
            EnableEmailNotify:       false,
            EnablePushNotify:        true,
        }
    }

    if !preference.IsNotifyEnabled(notifyType) {
        return nil
    }

    expiresAt := time.Now().Add(time.Duration(s.config.DefaultExpireHours) * time.Hour)
    notification := &entity.Notification{
        UserID:               userID,
        Type:                 notifyType,
        Title:                title,
        Content:              content,
        IsRead:               false,
        RelatedEntityID:      relatedEntityID,
        RelatedEntityType:    relatedEntityType,
        Priority:             s.getPriority(notifyType),
        ExpiresAt:            &expiresAt,
        CreatedAt:            time.Now(),
        UpdatedAt:            time.Now(),
    }

    if err := s.notificationRepo.Create(ctx, notification); err != nil {
        return fmt.Errorf("failed to create notification: %w", err)
    }

    if err := s.sendNotification(ctx, notification, preference); err != nil {
        log.Printf("Failed to send notification: %v", err)
    }

    return nil
}

func (s *NotificationDomainService) CreateSystemNotification(ctx context.Context, userID uint64, title, content string) error {
    return s.CreateNotification(ctx, userID, entity.NotificationTypeSystem, title, content, 0, "")
}

func (s *NotificationDomainService) CreateTransactionNotification(ctx context.Context, userID uint64, txHash string, txType string, amount string) error {
    title := fmt.Sprintf("交易%s成功", txType)
    content := fmt.Sprintf("您的%s交易已完成，交易哈希：%s，金额：%s", txType, txHash, amount)
    return s.CreateNotification(ctx, userID, entity.NotificationTypeTransaction, title, content, 0, "transaction")
}

func (s *NotificationDomainService) CreateLiquidityNotification(ctx context.Context, userID uint64, action string, pair string, amount string) error {
    title := fmt.Sprintf("流动性%s成功", action)
    content := fmt.Sprintf("您已成功%s %s 的流动性，金额：%s", action, pair, amount)
    return s.CreateNotification(ctx, userID, entity.NotificationTypeLiquidity, title, content, 0, "liquidity")
}

func (s *NotificationDomainService) CreatePriceAlertNotification(ctx context.Context, userID uint64, token string, currentPrice, targetPrice string) error {
    title := fmt.Sprintf("价格提醒：%s", token)
    content := fmt.Sprintf("%s 当前价格 %s 已达到目标价格 %s", token, currentPrice, targetPrice)
    return s.CreateNotification(ctx, userID, entity.NotificationTypePriceAlert, title, content, 0, "price_alert")
}

func (s *NotificationDomainService) CreateSecurityNotification(ctx context.Context, userID uint64, event string, details string) error {
    title := "安全提醒"
    content := fmt.Sprintf("检测到%s：%s", event, details)
    notification := &entity.Notification{
        UserID:               userID,
        Type:                 entity.NotificationTypeSecurity,
        Title:                title,
        Content:              content,
        IsRead:               false,
        RelatedEntityID:      0,
        RelatedEntityType:    "security",
        Priority:             10,
        ExpiresAt:            nil,
        CreatedAt:            time.Now(),
        UpdatedAt:            time.Now(),
    }

    if err := s.notificationRepo.Create(ctx, notification); err != nil {
        return fmt.Errorf("failed to create security notification: %w", err)
    }

    preference, _ := s.preferenceRepo.FindByUserID(ctx, userID)
    if err := s.sendNotification(ctx, notification, preference); err != nil {
        log.Printf("Failed to send security notification: %v", err)
    }

    return nil
}

func (s *NotificationDomainService) MarkAsRead(ctx context.Context, notificationID uint64, userID uint64) error {
    notification, err := s.notificationRepo.FindByID(ctx, notificationID)
    if err != nil {
        return err
    }

    if notification.UserID != userID {
        return fmt.Errorf("unauthorized access to notification")
    }

    return s.notificationRepo.MarkAsRead(ctx, notificationID, userID)
}

func (s *NotificationDomainService) MarkAllAsRead(ctx context.Context, userID uint64) error {
    return s.notificationRepo.MarkAllAsRead(ctx, userID)
}

func (s *NotificationDomainService) GetUnreadCount(ctx context.Context, userID uint64) (int64, error) {
    return s.notificationRepo.CountUnread(ctx, userID)
}

func (s *NotificationDomainService) sendNotification(ctx context.Context, notification *entity.Notification, preference *entity.NotificationPreference) error {
    msg := map[string]interface{}{
        "user_id":    notification.UserID,
        "notify_id":  notification.ID,
        "type":       notification.Type,
        "title":      notification.Title,
        "content":    notification.Content,
        "priority":   notification.Priority,
        "timestamp":  notification.CreatedAt.UnixMilli(),
    }

    data, err := json.Marshal(msg)
    if err != nil {
        return fmt.Errorf("failed to marshal notification message: %w", err)
    }

    if err := s.producer.SendMessage(ctx, s.config.KafkaTopic, string(data)); err != nil {
        return fmt.Errorf("failed to send kafka message: %w", err)
    }

    if preference.EnableEmailNotify && s.config.EmailEnabled && preference.EmailAddress != "" {
        if err := s.emailSender.SendEmail(ctx, preference.EmailAddress, notification.Title, notification.Content); err != nil {
            log.Printf("Failed to send email: %v", err)
        }
    }

    return nil
}

func (s *NotificationDomainService) getPriority(notifyType entity.NotificationType) int {
    switch notifyType {
    case entity.NotificationTypeSecurity:
        return 10
    case entity.NotificationTypeTransaction:
        return 5
    case entity.NotificationTypeLiquidity:
        return 5
    case entity.NotificationTypePriceAlert:
        return 7
    case entity.NotificationTypeGovernance:
        return 8
    default:
        return 3
    }
}

func (s *NotificationDomainService) CleanupExpiredNotifications(ctx context.Context) (int64, error) {
    return s.notificationRepo.DeleteExpired(ctx)
}
```

### 7.5 应用服务

```go
package application

import (
    "context"
    "defipro-backend/internal/notification-service/domain/entity"
    "defipro-backend/internal/notification-service/domain"
)

type NotificationApplicationService struct {
    domainService *domain.NotificationDomainService
}

func NewNotificationApplicationService(domainService *domain.NotificationDomainService) *NotificationApplicationService {
    return &NotificationApplicationService{
        domainService: domainService,
    }
}

type CreateNotificationRequest struct {
    UserID            uint64 `json:"user_id" binding:"required"`
    Type              int    `json:"type" binding:"required"`
    Title             string `json:"title" binding:"required"`
    Content           string `json:"content" binding:"required"`
    RelatedEntityID   uint64 `json:"related_entity_id"`
    RelatedEntityType string `json:"related_entity_type"`
}

type CreateNotificationResponse struct {
    NotificationID uint64 `json:"notification_id"`
}

func (s *NotificationApplicationService) CreateNotification(ctx context.Context, req *CreateNotificationRequest) (*CreateNotificationResponse, error) {
    notifyType := entity.NotificationType(req.Type)
    err := s.domainService.CreateNotification(
        ctx,
        req.UserID,
        notifyType,
        req.Title,
        req.Content,
        req.RelatedEntityID,
        req.RelatedEntityType,
    )
    if err != nil {
        return nil, err
    }

    return &CreateNotificationResponse{
        NotificationID: 0,
    }, nil
}

type GetNotificationsRequest struct {
    UserID   uint64 `json:"user_id" binding:"required"`
    Page     int    `json:"page" binding:"min=1"`
    PageSize int    `json:"page_size" binding:"min=1,max=100"`
}

type GetNotificationsResponse struct {
    Notifications []*entity.Notification `json:"notifications"`
    Total         int64                  `json:"total"`
    Page          int                    `json:"page"`
    PageSize      int                    `json:"page_size"`
}

func (s *NotificationApplicationService) GetNotifications(ctx context.Context, req *GetNotificationsRequest) (*GetNotificationsResponse, error) {
    notifications, total, err := s.domainService.GetNotificationsByUserID(ctx, req.UserID, req.Page, req.PageSize)
    if err != nil {
        return nil, err
    }

    return &GetNotificationsResponse{
        Notifications: notifications,
        Total:         total,
        Page:          req.Page,
        PageSize:      req.PageSize,
    }, nil
}

type MarkAsReadRequest struct {
    NotificationID uint64 `json:"notification_id" binding:"required"`
    UserID        uint64 `json:"user_id" binding:"required"`
}

func (s *NotificationApplicationService) MarkAsRead(ctx context.Context, req *MarkAsReadRequest) error {
    return s.domainService.MarkAsRead(ctx, req.NotificationID, req.UserID)
}

type MarkAllAsReadRequest struct {
    UserID uint64 `json:"user_id" binding:"required"`
}

func (s *NotificationApplicationService) MarkAllAsRead(ctx context.Context, req *MarkAllAsReadRequest) error {
    return s.domainService.MarkAllAsRead(ctx, req.UserID)
}

type GetUnreadCountRequest struct {
    UserID uint64 `json:"user_id" binding:"required"`
}

type GetUnreadCountResponse struct {
    Count int64 `json:"count"`
}

func (s *NotificationApplicationService) GetUnreadCount(ctx context.Context, req *GetUnreadCountRequest) (*GetUnreadCountResponse, error) {
    count, err := s.domainService.GetUnreadCount(ctx, req.UserID)
    if err != nil {
        return nil, err
    }

    return &GetUnreadCountResponse{
        Count: count,
    }, nil
}

type UpdatePreferenceRequest struct {
    UserID                  uint64  `json:"user_id" binding:"required"`
    EnableSystemNotify      *bool   `json:"enable_system_notify"`
    EnableTransactionNotify *bool   `json:"enable_transaction_notify"`
    EnableLiquidityNotify   *bool   `json:"enable_liquidity_notify"`
    EnablePriceAlertNotify  *bool   `json:"enable_price_alert_notify"`
    EnableEmailNotify       *bool   `json:"enable_email_notify"`
    EnablePushNotify        *bool   `json:"enable_push_notify"`
    EmailAddress            *string `json:"email_address"`
    PushToken               *string `json:"push_token"`
    MinPriceChangePercent   *float64 `json:"min_price_change_percent"`
}

func (s *NotificationApplicationService) UpdatePreference(ctx context.Context, req *UpdatePreferenceRequest) error {
    return s.domainService.UpdatePreference(ctx, req)
}
```

### 7.6 基础设施层

#### 7.6.1 MySQL 实现

```go
package mysql

import (
    "context"
    "database/sql"
    "time"
    "defipro-backend/internal/notification-service/domain/entity"
    "defipro-backend/internal/notification-service/domain/repository"
    "gorm.io/gorm"
)

type NotificationRepositoryImpl struct {
    db *gorm.DB
}

func NewNotificationRepository(db *gorm.DB) repository.NotificationRepository {
    return &NotificationRepositoryImpl{db: db}
}

func (r *NotificationRepositoryImpl) Create(ctx context.Context, notification *entity.Notification) error {
    return r.db.WithContext(ctx).Create(notification).Error
}

func (r *NotificationRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.Notification, error) {
    var notification entity.Notification
    err := r.db.WithContext(ctx).Where("id = ?", id).First(&notification).Error
    if err != nil {
        return nil, err
    }
    return &notification, nil
}

func (r *NotificationRepositoryImpl) FindByUserID(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.Notification, int64, error) {
    var notifications []*entity.Notification
    var total int64

    offset := (page - 1) * pageSize

    if err := r.db.WithContext(ctx).Model(&entity.Notification{}).Where("user_id = ?", userID).Count(&total).Error; err != nil {
        return nil, 0, err
    }

    err := r.db.WithContext(ctx).
        Where("user_id = ?", userID).
        Order("created_at DESC").
        Limit(pageSize).
        Offset(offset).
        Find(&notifications).Error

    return notifications, total, err
}

func (r *NotificationRepositoryImpl) FindUnreadByUserID(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.Notification, int64, error) {
    var notifications []*entity.Notification
    var total int64

    offset := (page - 1) * pageSize

    if err := r.db.WithContext(ctx).Model(&entity.Notification{}).Where("user_id = ? AND is_read = ?", userID, false).Count(&total).Error; err != nil {
        return nil, 0, err
    }

    err := r.db.WithContext(ctx).
        Where("user_id = ? AND is_read = ?", userID, false).
        Order("created_at DESC").
        Limit(pageSize).
        Offset(offset).
        Find(&notifications).Error

    return notifications, total, err
}

func (r *NotificationRepositoryImpl) Update(ctx context.Context, notification *entity.Notification) error {
    return r.db.WithContext(ctx).Save(notification).Error
}

func (r *NotificationRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.Notification{}, id).Error
}

func (r *NotificationRepositoryImpl) MarkAsRead(ctx context.Context, notificationID uint64, userID uint64) error {
    return r.db.WithContext(ctx).
        Model(&entity.Notification{}).
        Where("id = ? AND user_id = ?", notificationID, userID).
        Update("is_read", true).
        Update("updated_at", time.Now()).
        Error
}

func (r *NotificationRepositoryImpl) MarkAllAsRead(ctx context.Context, userID uint64) error {
    return r.db.WithContext(ctx).
        Model(&entity.Notification{}).
        Where("user_id = ? AND is_read = ?", userID, false).
        Update("is_read", true).
        Update("updated_at", time.Now()).
        Error
}

func (r *NotificationRepositoryImpl) CountUnread(ctx context.Context, userID uint64) (int64, error) {
    var count int64
    err := r.db.WithContext(ctx).
        Model(&entity.Notification{}).
        Where("user_id = ? AND is_read = ?", userID, false).
        Count(&count).
        Error
    return count, err
}

func (r *NotificationRepositoryImpl) DeleteExpired(ctx context.Context) (int64, error) {
    result := r.db.WithContext(ctx).
        Where("expires_at IS NOT NULL AND expires_at < ?", time.Now()).
        Delete(&entity.Notification{})
    return result.RowsAffected, result.Error
}

type NotificationPreferenceRepositoryImpl struct {
    db *gorm.DB
}

func NewNotificationPreferenceRepository(db *gorm.DB) repository.NotificationPreferenceRepository {
    return &NotificationPreferenceRepositoryImpl{db: db}
}

func (r *NotificationPreferenceRepositoryImpl) Create(ctx context.Context, preference *entity.NotificationPreference) error {
    return r.db.WithContext(ctx).Create(preference).Error
}

func (r *NotificationPreferenceRepositoryImpl) FindByUserID(ctx context.Context, userID uint64) (*entity.NotificationPreference, error) {
    var preference entity.NotificationPreference
    err := r.db.WithContext(ctx).Where("user_id = ?", userID).First(&preference).Error
    if err != nil {
        if err == gorm.ErrRecordNotFound {
            return nil, nil
        }
        return nil, err
    }
    return &preference, nil
}

func (r *NotificationPreferenceRepositoryImpl) Update(ctx context.Context, preference *entity.NotificationPreference) error {
    return r.db.WithContext(ctx).Save(preference).Error
}

func (r *NotificationPreferenceRepositoryImpl) Delete(ctx context.Context, userID uint64) error {
    return r.db.WithContext(ctx).Where("user_id = ?", userID).Delete(&entity.NotificationPreference{}).Error
}

type NotificationTemplateRepositoryImpl struct {
    db *gorm.DB
}

func NewNotificationTemplateRepository(db *gorm.DB) repository.NotificationTemplateRepository {
    return &NotificationTemplateRepositoryImpl{db: db}
}

func (r *NotificationTemplateRepositoryImpl) Create(ctx context.Context, template *entity.NotificationTemplate) error {
    return r.db.WithContext(ctx).Create(template).Error
}

func (r *NotificationTemplateRepositoryImpl) FindByID(ctx context.Context, id uint64) (*entity.NotificationTemplate, error) {
    var template entity.NotificationTemplate
    err := r.db.WithContext(ctx).Where("id = ?", id).First(&template).Error
    if err != nil {
        return nil, err
    }
    return &template, nil
}

func (r *NotificationTemplateRepositoryImpl) FindByType(ctx context.Context, notifyType entity.NotificationType) ([]*entity.NotificationTemplate, error) {
    var templates []*entity.NotificationTemplate
    err := r.db.WithContext(ctx).
        Where("type = ? AND is_enabled = ?", notifyType, true).
        Find(&templates).
        Error
    return templates, err
}

func (r *NotificationTemplateRepositoryImpl) FindAll(ctx context.Context) ([]*entity.NotificationTemplate, error) {
    var templates []*entity.NotificationTemplate
    err := r.db.WithContext(ctx).Find(&templates).Error
    return templates, err
}

func (r *NotificationTemplateRepositoryImpl) Update(ctx context.Context, template *entity.NotificationTemplate) error {
    return r.db.WithContext(ctx).Save(template).Error
}

func (r *NotificationTemplateRepositoryImpl) Delete(ctx context.Context, id uint64) error {
    return r.db.WithContext(ctx).Delete(&entity.NotificationTemplate{}, id).Error
}
```

#### 7.6.2 Kafka 消费者

```go
package kafka

import (
    "context"
    "encoding/json"
    "log"
    "sync"
    "time"
    "github.com/IBM/sarama"
)

type NotificationMessage struct {
    UserID    uint64 `json:"user_id"`
    NotifyID  uint64 `json:"notify_id"`
    Type      int    `json:"type"`
    Title     string `json:"title"`
    Content   string `json:"content"`
    Priority  int    `json:"priority"`
    Timestamp int64  `json:"timestamp"`
}

type NotificationConsumer struct {
    consumerGroup sarama.ConsumerGroup
    handler       NotificationHandler
    wg            sync.WaitGroup
}

type NotificationHandler interface {
    HandleNotification(ctx context.Context, msg *NotificationMessage) error
}

func NewNotificationConsumer(brokers []string, groupID string, handler NotificationHandler) (*NotificationConsumer, error) {
    config := sarama.NewConfig()
    config.Version = sarama.V2_8_0_0
    config.Consumer.Group.Rebalance.Strategy = sarama.BalanceStrategyRoundRobin
    config.Consumer.Offsets.Initial = sarama.OffsetNewest

    consumerGroup, err := sarama.NewConsumerGroup(brokers, groupID, config)
    if err != nil {
        return nil, err
    }

    return &NotificationConsumer{
        consumerGroup: consumerGroup,
        handler:       handler,
    }, nil
}

func (c *NotificationConsumer) Consume(ctx context.Context, topics []string) error {
    c.wg.Add(1)
    defer c.wg.Done()

    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
            if err := c.consumerGroup.Consume(ctx, topics, c); err != nil {
                log.Printf("Error from consumer: %v", err)
                time.Sleep(5 * time.Second)
            }
        }
    }
}

func (c *NotificationConsumer) Setup(sarama.ConsumerGroupSession) error {
    return nil
}

func (c *NotificationConsumer) Cleanup(sarama.ConsumerGroupSession) error {
    return nil
}

func (c *NotificationConsumer) ConsumeClaim(session sarama.ConsumerGroupSession, claim sarama.ConsumerGroupClaim) error {
    for message := range claim.Messages() {
        var msg NotificationMessage
        if err := json.Unmarshal(message.Value, &msg); err != nil {
            log.Printf("Failed to unmarshal message: %v", err)
            continue
        }

        if err := c.handler.HandleNotification(context.Background(), &msg); err != nil {
            log.Printf("Failed to handle notification: %v", err)
        }

        session.MarkMessage(message, "")
    }
    return nil
}

func (c *NotificationConsumer) Close() error {
    c.wg.Wait()
    return c.consumerGroup.Close()
}
```

#### 7.6.3 WebSocket 连接管理器

```go
package websocket

import (
    "encoding/json"
    "log"
    "sync"
    "time"
    "github.com/gorilla/websocket"
)

type Connection struct {
    ID        string
    UserID    uint64
    Conn      *websocket.Conn
    Send      chan []byte
    CreatedAt time.Time
}

type ConnectionManager struct {
    connections map[uint64]map[string]*Connection
    mu          sync.RWMutex
    register    chan *Connection
    unregister  chan *Connection
    broadcast   chan []byte
}

func NewConnectionManager() *ConnectionManager {
    return &ConnectionManager{
        connections: make(map[uint64]map[string]*Connection),
        register:    make(chan *Connection),
        unregister:  make(chan *Connection),
        broadcast:   make(chan []byte, 256),
    }
}

func (m *ConnectionManager) Run() {
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()

    for {
        select {
        case conn := <-m.register:
            m.addConnection(conn)
            log.Printf("Connection registered: user_id=%d, conn_id=%s", conn.UserID, conn.ID)

        case conn := <-m.unregister:
            m.removeConnection(conn)
            log.Printf("Connection unregistered: user_id=%d, conn_id=%s", conn.UserID, conn.ID)

        case message := <-m.broadcast:
            m.broadcastMessage(message)

        case <-ticker.C:
            m.cleanupStaleConnections()
        }
    }
}

func (m *ConnectionManager) addConnection(conn *Connection) {
    m.mu.Lock()
    defer m.mu.Unlock()

    if _, exists := m.connections[conn.UserID]; !exists {
        m.connections[conn.UserID] = make(map[string]*Connection)
    }
    m.connections[conn.UserID][conn.ID] = conn

    go conn.writePump()
}

func (m *ConnectionManager) removeConnection(conn *Connection) {
    m.mu.Lock()
    defer m.mu.Unlock()

    if userConns, exists := m.connections[conn.UserID]; exists {
        delete(userConns, conn.ID)
        if len(userConns) == 0 {
            delete(m.connections, conn.UserID)
        }
    }
    close(conn.Send)
}

func (m *ConnectionManager) broadcastMessage(message []byte) {
    m.mu.RLock()
    defer m.mu.RUnlock()

    for _, userConns := range m.connections {
        for _, conn := range userConns {
            select {
            case conn.Send <- message:
            default:
                close(conn.Send)
                delete(userConns, conn.ID)
            }
        }
    }
}

func (m *ConnectionManager) SendToUser(userID uint64, message []byte) {
    m.mu.RLock()
    defer m.mu.RUnlock()

    if userConns, exists := m.connections[userID]; exists {
        for _, conn := range userConns {
            select {
            case conn.Send <- message:
            default:
                close(conn.Send)
                delete(userConns, conn.ID)
            }
        }
    }
}

func (m *ConnectionManager) cleanupStaleConnections() {
    m.mu.Lock()
    defer m.mu.Unlock()

    now := time.Now()
    for userID, userConns := range m.connections {
        for connID, conn := range userConns {
            if now.Sub(conn.CreatedAt) > 1*time.Hour {
                close(conn.Send)
                delete(userConns, connID)
            }
        }
        if len(userConns) == 0 {
            delete(m.connections, userID)
        }
    }
}

func (c *Connection) writePump() {
    defer c.Conn.Close()

    for {
        select {
        case message, ok := <-c.Send:
            if !ok {
                c.Conn.WriteMessage(websocket.CloseMessage, []byte{})
                return
            }

            if err := c.Conn.WriteMessage(websocket.TextMessage, message); err != nil {
                log.Printf("Error writing to websocket: %v", err)
                return
            }
        }
    }
}

func (c *Connection) readPump() {
    defer c.Conn.Close()

    c.Conn.SetReadDeadline(time.Now().Add(60 * time.Second))
    c.Conn.SetPongHandler(func(string) error {
        c.Conn.SetReadDeadline(time.Now().Add(60 * time.Second))
        return nil
    })

    for {
        _, _, err := c.Conn.ReadMessage()
        if err != nil {
            if websocket.IsUnexpectedCloseError(err, websocket.CloseGoingAway, websocket.CloseAbnormalClosure) {
                log.Printf("WebSocket error: %v", err)
            }
            break
        }
    }
}
```

### 7.7 API 层

```go
package api

import (
    "net/http"
    "strconv"
    "github.com/gin-gonic/gin"
    "github.com/gorilla/websocket"
    "defipro-backend/internal/notification-service/application"
)

var upgrader = websocket.Upgrader{
    ReadBufferSize:  1024,
    WriteBufferSize: 1024,
    CheckOrigin: func(r *http.Request) bool {
        return true
    },
}

type NotificationHandler struct {
    appService          *application.NotificationApplicationService
    connectionManager   *ConnectionManager
}

func NewNotificationHandler(
    appService *application.NotificationApplicationService,
    connectionManager *ConnectionManager,
) *NotificationHandler {
    return &NotificationHandler{
        appService:        appService,
        connectionManager: connectionManager,
    }
}

func (h *NotificationHandler) RegisterRoutes(router *gin.Engine) {
    api := router.Group("/api/v1/notifications")
    {
        api.GET("", h.GetNotifications)
        api.GET("/unread", h.GetUnreadNotifications)
        api.GET("/count/unread", h.GetUnreadCount)
        api.PUT("/:id/read", h.MarkAsRead)
        api.PUT("/read-all", h.MarkAllAsRead)
        api.DELETE("/:id", h.DeleteNotification)
        api.PUT("/preferences", h.UpdatePreferences)
        api.GET("/preferences", h.GetPreferences)
        api.GET("/ws", h.WebSocket)
    }
}

func (h *NotificationHandler) GetNotifications(c *gin.Context) {
    userID := c.GetUint64("user_id")
    if userID == 0 {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "未授权访问"})
        return
    }

    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))

    req := &application.GetNotificationsRequest{
        UserID:   userID,
        Page:     page,
        PageSize: pageSize,
    }

    resp, err := h.appService.GetNotifications(c.Request.Context(), req)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }

    c.JSON(http.StatusOK, resp)
}

func (h *NotificationHandler) GetUnreadNotifications(c *gin.Context) {
    userID := c.GetUint64("user_id")
    if userID == 0 {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "未授权访问"})
        return
    }

    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))

    notifications, total, err := h.appService.GetUnreadNotifications(c.Request.Context(), userID, page, pageSize)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }

    c.JSON(http.StatusOK, gin.H{
        "notifications": notifications,
        "total":         total,
        "page":          page,
        "page_size":     pageSize,
    })
}

func (h *NotificationHandler) GetUnreadCount(c *gin.Context) {
    userID := c.GetUint64("user_id")
    if userID == 0 {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "未授权访问"})
        return
    }

    req := &application.GetUnreadCountRequest{
        UserID: userID,
    }

    resp, err := h.appService.GetUnreadCount(c.Request.Context(), req)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }

    c.JSON(http.StatusOK, resp)
}

func (h *NotificationHandler) MarkAsRead(c *gin.Context) {
    userID := c.GetUint64("user_id")
    if userID == 0 {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "未授权访问"})
        return
    }

    notificationID, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "无效的通知ID"})
        return
    }

    req := &application.MarkAsReadRequest{
        NotificationID: notificationID,
        UserID:        userID,
    }

    if err := h.appService.MarkAsRead(c.Request.Context(), req); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }

    c.JSON(http.StatusOK, gin.H{"message": "标记成功"})
}

func (h *NotificationHandler) MarkAllAsRead(c *gin.Context) {
    userID := c.GetUint64("user_id")
    if userID == 0 {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "未授权访问"})
        return
    }

    req := &application.MarkAllAsReadRequest{
        UserID: userID,
    }

    if err := h.appService.MarkAllAsRead(c.Request.Context(), req); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }

    c.JSON(http.StatusOK, gin.H{"message": "全部标记成功"})
}

func (h *NotificationHandler) DeleteNotification(c *gin.Context) {
    userID := c.GetUint64("user_id")
    if userID == 0 {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "未授权访问"})
        return
    }

    notificationID, err := strconv.ParseUint(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "无效的通知ID"})
        return
    }

    if err := h.appService.DeleteNotification(c.Request.Context(), notificationID, userID); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }

    c.JSON(http.StatusOK, gin.H{"message": "删除成功"})
}

func (h *NotificationHandler) UpdatePreferences(c *gin.Context) {
    userID := c.GetUint64("user_id")
    if userID == 0 {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "未授权访问"})
        return
    }

    var req application.UpdatePreferenceRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }

    req.UserID = userID

    if err := h.appService.UpdatePreference(c.Request.Context(), &req); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }

    c.JSON(http.StatusOK, gin.H{"message": "偏好设置更新成功"})
}

func (h *NotificationHandler) GetPreferences(c *gin.Context) {
    userID := c.GetUint64("user_id")
    if userID == 0 {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "未授权访问"})
        return
    }

    preference, err := h.appService.GetPreference(c.Request.Context(), userID)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }

    c.JSON(http.StatusOK, preference)
}

func (h *NotificationHandler) WebSocket(c *gin.Context) {
    userID := c.GetUint64("user_id")
    if userID == 0 {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "未授权访问"})
        return
    }

    ws, err := upgrader.Upgrade(c.Writer, c.Request, nil)
    if err != nil {
        log.Printf("WebSocket升级失败: %v", err)
        c.JSON(http.StatusInternalServerError, gin.H{"error": "WebSocket连接建立失败"})
        return
    }

    conn := &Connection{
        ID:        generateConnectionID(),
        UserID:    userID,
        Conn:      ws,
        Send:      make(chan []byte, 256),
        CreatedAt: time.Now(),
    }

    h.connectionManager.Register <- conn

    go conn.readPump()
}
```

### 7.8 数据库表设计

```sql
CREATE TABLE `notifications` (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id` BIGINT UNSIGNED NOT NULL,
  `type` TINYINT NOT NULL COMMENT '通知类型: 0-系统, 1-交易, 2-流动性, 3-价格提醒, 4-账户, 5-治理, 6-安全',
  `title` VARCHAR(255) NOT NULL,
  `content` TEXT NOT NULL,
  `is_read` BOOLEAN NOT NULL DEFAULT FALSE,
  `related_entity_id` BIGINT UNSIGNED DEFAULT 0,
  `related_entity_type` VARCHAR(50) DEFAULT '',
  `priority` INT NOT NULL DEFAULT 3,
  `expires_at` TIMESTAMP NULL,
  `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_user_read` (`user_id`, `is_read`),
  KEY `idx_type` (`type`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `notification_preferences` (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id` BIGINT UNSIGNED NOT NULL,
  `enable_system_notify` BOOLEAN NOT NULL DEFAULT TRUE,
  `enable_transaction_notify` BOOLEAN NOT NULL DEFAULT TRUE,
  `enable_liquidity_notify` BOOLEAN NOT NULL DEFAULT TRUE,
  `enable_price_alert_notify` BOOLEAN NOT NULL DEFAULT TRUE,
  `enable_email_notify` BOOLEAN NOT NULL DEFAULT FALSE,
  `enable_push_notify` BOOLEAN NOT NULL DEFAULT TRUE,
  `email_address` VARCHAR(255) DEFAULT '',
  `push_token` VARCHAR(512) DEFAULT '',
  `min_price_change_percent` DECIMAL(10, 4) DEFAULT 5.0000,
  `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `notification_templates` (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(100) NOT NULL,
  `type` TINYINT NOT NULL,
  `title` VARCHAR(255) NOT NULL,
  `content` TEXT NOT NULL,
  `variables` TEXT DEFAULT '',
  `is_enabled` BOOLEAN NOT NULL DEFAULT TRUE,
  `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_type` (`type`),
  KEY `idx_enabled` (`is_enabled`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 7.9 配置管理

```go
package config

import "time"

type NotificationServiceConfig struct {
    Server   ServerConfig   `yaml:"server"`
    Database DatabaseConfig  `yaml:"database"`
    Redis    RedisConfig     `yaml:"redis"`
    Kafka    KafkaConfig     `yaml:"kafka"`
    Email    EmailConfig     `yaml:"email"`
    Notify   NotifyConfig    `yaml:"notify"`
}

type NotifyConfig struct {
    DefaultExpireHours int           `yaml:"default_expire_hours"`
    CleanupInterval    time.Duration `yaml:"cleanup_interval"`
    MaxConnections     int           `yaml:"max_connections"`
    WriteBufferSize    int           `yaml:"write_buffer_size"`
    ReadBufferSize     int           `yaml:"read_buffer_size"`
}

type EmailConfig struct {
    Enabled  bool   `yaml:"enabled"`
    SMTPHost string `yaml:"smtp_host"`
    SMTPPort int    `yaml:"smtp_port"`
    Username string `yaml:"username"`
    Password string `yaml:"password"`
    From     string `yaml:"from"`
}
```

### 7.10 主程序入口

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
    "github.com/gin-gonic/gin"
    "gorm.io/driver/mysql"
    "gorm.io/gorm"
    "defipro-backend/internal/notification-service/api"
    "defipro-backend/internal/notification-service/application"
    "defipro-backend/internal/notification-service/domain"
    "defipro-backend/internal/notification-service/infrastructure/kafka"
    "defipro-backend/internal/notification-service/infrastructure/mysql"
    "defipro-backend/internal/notification-service/infrastructure/websocket"
    "defipro-backend/pkg/config"
)

func main() {
    cfg, err := config.LoadConfig("config/config.yaml")
    if err != nil {
        log.Fatalf("Failed to load config: %v", err)
    }

    db, err := gorm.Open(mysql.Open(cfg.Database.DSN), &gorm.Config{})
    if err != nil {
        log.Fatalf("Failed to connect to database: %v", err)
    }

    notificationRepo := mysql.NewNotificationRepository(db)
    preferenceRepo := mysql.NewNotificationPreferenceRepository(db)
    templateRepo := mysql.NewNotificationTemplateRepository(db)

    producer, err := kafka.NewProducer(cfg.Kafka.Brokers)
    if err != nil {
        log.Fatalf("Failed to create Kafka producer: %v", err)
    }

    emailSender := NewEmailSender(cfg.Email)
    notifyConfig := &domain.NotificationConfig{
        KafkaTopic:        cfg.Kafka.Topics.Notification,
        EmailEnabled:      cfg.Email.Enabled,
        PushEnabled:       true,
        DefaultExpireHours: cfg.Notify.DefaultExpireHours,
    }

    notificationDomainService := domain.NewNotificationDomainService(
        notificationRepo,
        preferenceRepo,
        templateRepo,
        producer,
        emailSender,
        notifyConfig,
    )

    notificationAppService := application.NewNotificationApplicationService(notificationDomainService)

    connectionManager := websocket.NewConnectionManager()
    go connectionManager.Run()

    notificationHandler := api.NewNotificationHandler(notificationAppService, connectionManager)

    router := gin.Default()
    notificationHandler.RegisterRoutes(router)

    consumer, err := kafka.NewNotificationConsumer(
        cfg.Kafka.Brokers,
        "notification-service-group",
        &NotificationHandlerImpl{
            connectionManager: connectionManager,
        },
    )
    if err != nil {
        log.Fatalf("Failed to create Kafka consumer: %v", err)
    }

    ctx, cancel := context.WithCancel(context.Background())
    go consumer.Consume(ctx, []string{cfg.Kafka.Topics.Notification})

    go func() {
        ticker := time.NewTicker(cfg.Notify.CleanupInterval)
        defer ticker.Stop()

        for {
            select {
            case <-ticker.C:
                count, err := notificationDomainService.CleanupExpiredNotifications(ctx)
                if err != nil {
                    log.Printf("Failed to cleanup expired notifications: %v", err)
                } else {
                    log.Printf("Cleaned up %d expired notifications", count)
                }
            case <-ctx.Done():
                return
            }
        }
    }()

    srv := &http.Server{
        Addr:    cfg.Server.Address,
        Handler: router,
    }

    go func() {
        log.Printf("Starting notification service on %s", cfg.Server.Address)
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatalf("Failed to start server: %v", err)
        }
    }()

    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    log.Println("Shutting down notification service...")
    cancel()
    ctx, cancel = context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()

    if err := srv.Shutdown(ctx); err != nil {
        log.Fatalf("Server forced to shutdown: %v", err)
    }

    consumer.Close()
    producer.Close()
    log.Println("Notification service stopped")
}

type NotificationHandlerImpl struct {
    connectionManager *websocket.ConnectionManager
}

func (h *NotificationHandlerImpl) HandleNotification(ctx context.Context, msg *kafka.NotificationMessage) error {
    data, err := json.Marshal(msg)
    if err != nil {
        return err
    }
    h.connectionManager.SendToUser(msg.UserID, data)
    return nil
}

type EmailSenderImpl struct {
    config config.EmailConfig
}

func NewEmailSender(cfg config.EmailConfig) *EmailSenderImpl {
    return &EmailSenderImpl{config: cfg}
}

func (s *EmailSenderImpl) SendEmail(ctx context.Context, to, subject, body string) error {
    if !s.config.Enabled {
        return nil
    }
    return nil
}
```

---

## 8. API Gateway 详细设计

### 8.1 网关概述

API Gateway 作为系统的统一入口，负责请求路由、认证授权、限流熔断、负载均衡等功能。

### 8.2 核心功能

#### 8.2.1 路由配置

```go
package gateway

import (
    "github.com/gin-gonic/gin"
)

type RouteConfig struct {
    Path        string
    Method      string
    Service     string
    TargetPath  string
    AuthRequired bool
    RateLimit   int
}

var routes = []RouteConfig{
    {
        Path:        "/api/v1/users",
        Method:      "POST",
        Service:     "user-service",
        TargetPath:  "/users",
        AuthRequired: false,
        RateLimit:   100,
    },
    {
        Path:        "/api/v1/tokens",
        Method:      "GET",
        Service:     "token-service",
        TargetPath:  "/tokens",
        AuthRequired: false,
        RateLimit:   200,
    },
    {
        Path:        "/api/v1/transactions",
        Method:      "POST",
        Service:     "transaction-service",
        TargetPath:  "/transactions",
        AuthRequired: true,
        RateLimit:   50,
    },
}
```

#### 8.2.2 认证中间件

```go
package middleware

import (
    "net/http"
    "strings"
    "github.com/gin-gonic/gin"
    "github.com/golang-jwt/jwt/v5"
)

type AuthMiddleware struct {
    jwtSecret string
}

func NewAuthMiddleware(jwtSecret string) *AuthMiddleware {
    return &AuthMiddleware{jwtSecret: jwtSecret}
}

func (m *AuthMiddleware) AuthRequired() gin.HandlerFunc {
    return func(c *gin.Context) {
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "未提供认证令牌"})
            c.Abort()
            return
        }

        tokenString := strings.TrimPrefix(authHeader, "Bearer ")
        if tokenString == authHeader {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "无效的认证令牌格式"})
            c.Abort()
            return
        }

        token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
            if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                return nil, jwt.ErrSignatureInvalid
            }
            return []byte(m.jwtSecret), nil
        })

        if err != nil || !token.Valid {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "无效的认证令牌"})
            c.Abort()
            return
        }

        if claims, ok := token.Claims.(jwt.MapClaims); ok {
            c.Set("user_id", claims["user_id"])
            c.Set("username", claims["username"])
        }

        c.Next()
    }
}
```

#### 8.2.3 限流中间件

```go
package middleware

import (
    "net/http"
    "sync"
    "time"
    "github.com/gin-gonic/gin"
)

type RateLimiter struct {
    visitors map[string]*Visitor
    mu       sync.RWMutex
    rate     int
    window   time.Duration
}

type Visitor struct {
    tokens    int
    lastReset time.Time
}

func NewRateLimiter(rate int, window time.Duration) *RateLimiter {
    limiter := &RateLimiter{
        visitors: make(map[string]*Visitor),
        rate:     rate,
        window:   window,
    }
    go limiter.cleanup()
    return limiter
}

func (rl *RateLimiter) Limit() gin.HandlerFunc {
    return func(c *gin.Context) {
        key := c.ClientIP()
        
        rl.mu.RLock()
        visitor, exists := rl.visitors[key]
        rl.mu.RUnlock()

        now := time.Now()
        if !exists || now.Sub(visitor.lastReset) > rl.window {
            rl.mu.Lock()
            rl.visitors[key] = &Visitor{
                tokens:    rl.rate - 1,
                lastReset: now,
            }
            rl.mu.Unlock()
            c.Next()
            return
        }

        if visitor.tokens <= 0 {
            c.JSON(http.StatusTooManyRequests, gin.H{"error": "请求过于频繁，请稍后再试"})
            c.Abort()
            return
        }

        rl.mu.Lock()
        visitor.tokens--
        rl.mu.Unlock()

        c.Next()
    }
}

func (rl *RateLimiter) cleanup() {
    ticker := time.NewTicker(rl.window)
    defer ticker.Stop()

    for range ticker.C {
        rl.mu.Lock()
        now := time.Now()
        for key, visitor := range rl.visitors {
            if now.Sub(visitor.lastReset) > rl.window {
                delete(rl.visitors, key)
            }
        }
        rl.mu.Unlock()
    }
}
```

### 8.3 服务发现

```go
package discovery

import (
    "context"
    "sync"
    "time"
)

type ServiceInstance struct {
    ID       string
    Name     string
    Address  string
    Port     int
    Metadata map[string]string
}

type ServiceRegistry interface {
    Register(ctx context.Context, instance *ServiceInstance) error
    Deregister(ctx context.Context, instanceID string) error
    Discover(ctx context.Context, serviceName string) ([]*ServiceInstance, error)
    Watch(ctx context.Context, serviceName string) (<-chan []*ServiceInstance, error)
}

type InMemoryRegistry struct {
    services map[string][]*ServiceInstance
    mu       sync.RWMutex
}

func NewInMemoryRegistry() *InMemoryRegistry {
    return &InMemoryRegistry{
        services: make(map[string][]*ServiceInstance),
    }
}

func (r *InMemoryRegistry) Register(ctx context.Context, instance *ServiceInstance) error {
    r.mu.Lock()
    defer r.mu.Unlock()

    r.services[instance.Name] = append(r.services[instance.Name], instance)
    return nil
}

func (r *InMemoryRegistry) Deregister(ctx context.Context, instanceID string) error {
    r.mu.Lock()
    defer r.mu.Unlock()

    for name, instances := range r.services {
        for i, instance := range instances {
            if instance.ID == instanceID {
                r.services[name] = append(instances[:i], instances[i+1:]...)
                break
            }
        }
    }
    return nil
}

func (r *InMemoryRegistry) Discover(ctx context.Context, serviceName string) ([]*ServiceInstance, error) {
    r.mu.RLock()
    defer r.mu.RUnlock()

    instances, exists := r.services[serviceName]
    if !exists {
        return nil, nil
    }
    return instances, nil
}

func (r *InMemoryRegistry) Watch(ctx context.Context, serviceName string) (<-chan []*ServiceInstance, error) {
    ch := make(chan []*ServiceInstance, 10)
    go func() {
        ticker := time.NewTicker(5 * time.Second)
        defer ticker.Stop()
        defer close(ch)

        for {
            select {
            case <-ctx.Done():
                return
            case <-ticker.C:
                instances, _ := r.Discover(ctx, serviceName)
                ch <- instances
            }
        }
    }()
    return ch, nil
}
```

---

## 9. 部署与运维

### 9.1 Docker 部署

#### 9.1.1 Dockerfile 示例

```dockerfile
FROM golang:1.21-alpine AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o bin/notification-service cmd/notification-service/main.go

FROM alpine:latest

RUN apk --no-cache add ca-certificates tzdata

WORKDIR /root/

COPY --from=builder /app/bin/notification-service .
COPY --from=builder /app/config ./config

EXPOSE 8080

CMD ["./notification-service"]
```

#### 9.1.2 Docker Compose 配置

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: defipro-mysql
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: defipro
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - defipro-network

  redis:
    image: redis:7-alpine
    container_name: defipro-redis
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - defipro-network

  kafka:
    image: confluentinc/cp-kafka:latest
    container_name: defipro-kafka
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    networks:
      - defipro-network

  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    container_name: defipro-zookeeper
    ports:
      - "2181:2181"
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
    networks:
      - defipro-network

  user-service:
    build:
      context: .
      dockerfile: cmd/user-service/Dockerfile
    container_name: defipro-user-service
    depends_on:
      - mysql
      - redis
    ports:
      - "8001:8080"
    environment:
      - DB_HOST=mysql
      - REDIS_HOST=redis
    networks:
      - defipro-network

  notification-service:
    build:
      context: .
      dockerfile: cmd/notification-service/Dockerfile
    container_name: defipro-notification-service
    depends_on:
      - mysql
      - redis
      - kafka
    ports:
      - "8006:8080"
    environment:
      - DB_HOST=mysql
      - REDIS_HOST=redis
      - KAFKA_BROKERS=kafka:9092
    networks:
      - defipro-network

volumes:
  mysql-data:
  redis-data:

networks:
  defipro-network:
    driver: bridge
```

### 9.2 Kubernetes 部署

#### 9.2.1 Deployment 配置

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notification-service
  labels:
    app: notification-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: notification-service
  template:
    metadata:
      labels:
        app: notification-service
    spec:
      containers:
      - name: notification-service
        image: defipro/notification-service:latest
        ports:
        - containerPort: 8080
        env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: db.host
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
```

#### 9.2.2 Service 配置

```yaml
apiVersion: v1
kind: Service
metadata:
  name: notification-service
spec:
  selector:
    app: notification-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
  type: ClusterIP
```

### 9.3 监控与日志

#### 9.3.1 Prometheus 指标

```go
package metrics

import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

var (
    RequestDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request duration in seconds",
            Buckets: prometheus.DefBuckets,
        },
        []string{"method", "endpoint", "status"},
    )

    NotificationTotal = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "notifications_total",
            Help: "Total number of notifications sent",
        },
        []string{"type"},
    )

    ActiveConnections = promauto.NewGauge(
        prometheus.GaugeOpts{
            Name: "websocket_active_connections",
            Help: "Number of active WebSocket connections",
        },
    )
)
```

#### 9.3.2 日志配置

```go
package logger

import (
    "go.uber.org/zap"
    "go.uber.org/zap/zapcore"
)

func NewLogger(level string) (*zap.Logger, error) {
    var zapLevel zapcore.Level
    switch level {
    case "debug":
        zapLevel = zapcore.DebugLevel
    case "info":
        zapLevel = zapcore.InfoLevel
    case "warn":
        zapLevel = zapcore.WarnLevel
    case "error":
        zapLevel = zapcore.ErrorLevel
    default:
        zapLevel = zapcore.InfoLevel
    }

    config := zap.Config{
        Level:            zap.NewAtomicLevelAt(zapLevel),
        Development:      false,
        Encoding:         "json",
        EncoderConfig:    zap.NewProductionEncoderConfig(),
        OutputPaths:      []string{"stdout"},
        ErrorOutputPaths: []string{"stderr"},
    }

    return config.Build()
}
```

---

## 10. 安全与性能优化

### 10.1 安全措施

#### 10.1.1 SQL 注入防护

```go
func (r *NotificationRepositoryImpl) FindByUserID(ctx context.Context, userID uint64, page, pageSize int) ([]*entity.Notification, int64, error) {
    var notifications []*entity.Notification
    var total int64

    offset := (page - 1) * pageSize

    if err := r.db.WithContext(ctx).Model(&entity.Notification{}).Where("user_id = ?", userID).Count(&total).Error; err != nil {
        return nil, 0, err
    }

    err := r.db.WithContext(ctx).
        Where("user_id = ?", userID).
        Order("created_at DESC").
        Limit(pageSize).
        Offset(offset).
        Find(&notifications).Error

    return notifications, total, err
}
```

#### 10.1.2 XSS 防护

```go
func SanitizeInput(input string) string {
    var buf bytes.Buffer
    html.Escape(&buf, []byte(input))
    return buf.String()
}
```

### 10.2 性能优化

#### 10.2.1 数据库索引优化

```sql
CREATE INDEX idx_notifications_user_read ON notifications(user_id, is_read);
CREATE INDEX idx_notifications_type ON notifications(type);
CREATE INDEX idx_notifications_created ON notifications(created_at DESC);
```

#### 10.2.2 Redis 缓存

```go
package cache

import (
    "context"
    "encoding/json"
    "time"
    "github.com/redis/go-redis/v9"
)

type NotificationCache struct {
    client *redis.Client
}

func NewNotificationCache(client *redis.Client) *NotificationCache {
    return &NotificationCache{client: client}
}

func (c *NotificationCache) GetUnreadCount(ctx context.Context, userID uint64) (int64, error) {
    key := fmt.Sprintf("notification:unread:%d", userID)
    result, err := c.client.Get(ctx, key).Int64()
    if err == redis.Nil {
        return 0, nil
    }
    return result, err
}

func (c *NotificationCache) SetUnreadCount(ctx context.Context, userID uint64, count int64, ttl time.Duration) error {
    key := fmt.Sprintf("notification:unread:%d", userID)
    return c.client.Set(ctx, key, count, ttl).Err()
}
```

---

## 11. 测试

### 11.1 单元测试

```go
package domain_test

import (
    "context"
    "testing"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/mock"
    "defipro-backend/internal/notification-service/domain/entity"
)

type MockNotificationRepository struct {
    mock.Mock
}

func (m *MockNotificationRepository) Create(ctx context.Context, notification *entity.Notification) error {
    args := m.Called(ctx, notification)
    return args.Error(0)
}

func TestNotificationDomainService_CreateNotification(t *testing.T) {
    mockRepo := new(MockNotificationRepository)
    mockPreferenceRepo := new(MockNotificationPreferenceRepository)
    mockTemplateRepo := new(MockNotificationTemplateRepository)
    mockProducer := new(MockKafkaProducer)
    mockEmailSender := new(MockEmailSender)

    config := &domain.NotificationConfig{
        KafkaTopic:        "notifications",
        EmailEnabled:      false,
        PushEnabled:       true,
        DefaultExpireHours: 24,
    }

    service := domain.NewNotificationDomainService(
        mockRepo,
        mockPreferenceRepo,
        mockTemplateRepo,
        mockProducer,
        mockEmailSender,
        config,
    )

    mockPreferenceRepo.On("FindByUserID", mock.Anything, uint64(1)).Return(&entity.NotificationPreference{
        UserID:                  1,
        EnableSystemNotify:      true,
        EnableTransactionNotify: true,
        EnableLiquidityNotify:   true,
        EnablePriceAlertNotify:  true,
        EnableEmailNotify:       false,
        EnablePushNotify:        true,
    }, nil)

    mockRepo.On("Create", mock.Anything, mock.AnythingOfType("*entity.Notification")).Return(nil)
    mockProducer.On("SendMessage", mock.Anything, mock.Anything, mock.Anything).Return(nil)

    err := service.CreateSystemNotification(context.Background(), 1, "测试标题", "测试内容")
    assert.NoError(t, err)

    mockRepo.AssertExpectations(t)
    mockProducer.AssertExpectations(t)
}
```

### 11.2 集成测试

```go
package integration_test

import (
    "context"
    "testing"
    "github.com/stretchr/testify/assert"
    "gorm.io/driver/sqlite"
    "gorm.io/gorm"
    "defipro-backend/internal/notification-service/domain/entity"
    "defipro-backend/internal/notification-service/infrastructure/mysql"
)

func TestNotificationRepository(t *testing.T) {
    db, err := gorm.Open(sqlite.Open(":memory:"), &gorm.Config{})
    assert.NoError(t, err)

    db.AutoMigrate(&entity.Notification{})

    repo := mysql.NewNotificationRepository(db)

    notification := &entity.Notification{
        UserID:    1,
        Type:      entity.NotificationTypeSystem,
        Title:     "测试通知",
        Content:   "测试内容",
        IsRead:    false,
        CreatedAt: time.Now(),
        UpdatedAt: time.Now(),
    }

    err = repo.Create(context.Background(), notification)
    assert.NoError(t, err)
    assert.NotZero(t, notification.ID)

    found, err := repo.FindByID(context.Background(), notification.ID)
    assert.NoError(t, err)
    assert.Equal(t, notification.Title, found.Title)
}
```

---

**文档结束**

---

**最后更新**: 2026-01-04
**维护者**: DefiPro 开发团队
