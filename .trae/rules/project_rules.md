# NovaToken 项目规则

## 项目概述

NovaToken (NOVA) 是一个基于 ERC20 协议的多功能代币系统，采用 Rust 前端、Go 后端、Solidity 智能合约的多技术栈架构。

### 技术栈
- **前端**: React + TypeScript + Web3.js/Ethers.js + Vite
- **后端**: Go (Gin/Echo + GORM)
- **智能合约**: Solidity 0.8.x (Hardhat + Foundry)
- **数据库**: MySQL + Redis + MongoDB
- **区块链**: Ethereum (支持多链)

---

## 代码规范

### React 前端规范

#### 命名约定
- **组件**: `PascalCase` (如 `UserProfile`, `TokenBalance`)
- **函数/方法**: `camelCase` (如 `fetchBalance`, `submitTransaction`)
- **常量**: `SCREAMING_SNAKE_CASE` (如 `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT`)
- **接口/类型**: `PascalCase` (如 `UserData`, `TransactionProps`)
- **文件名**: `PascalCase.tsx` (组件), `camelCase.ts` (工具/服务)

#### 代码风格
- 使用 ESLint + Prettier 格式化代码
- 遵循 React 官方风格指南和 Airbnb 规范
- 优先使用函数式组件和 Hooks
- 使用 TypeScript 进行类型检查
- 错误处理使用 try-catch 和 Error Boundaries

#### 组件规范
- 单一职责原则，每个组件只做一件事
- Props 使用 TypeScript 接口定义
- 使用 React.memo 优化性能
- 自定义 Hooks 以 `use` 开头 (如 `useWallet`, `useTokenBalance`)
- 状态管理使用 Context API、Zustand 或 Redux Toolkit

#### 依赖管理
- 在 `package.json` 中明确指定版本
- 使用 npm workspaces 管理多包项目
- 定期更新依赖，关注安全公告
- 使用 `npm audit` 检查安全漏洞

#### Web3 集成
- 使用 Ethers.js v6 或 Web3.js 进行区块链交互
- 使用 Wagmi 或 RainbowKit 进行钱包连接
- 使用 TanStack Query (React Query) 管理异步状态
- 合约地址和 ABI 使用环境变量管理
- 实现交易状态追踪和错误处理

### Go 后端规范

#### 命名约定
- **包名**: `lowercase` (如 `user`, `token`, `blockchain`)
- **接口**: `PascalCase` + `er` 后缀 (如 `UserService`, `TokenManager`)
- **结构体**: `PascalCase` (如 `User`, `Transaction`, `Block`)
- **方法**: `PascalCase` 或 `camelCase` (如 `GetBalance`, `validateInput`)
- **常量**: `PascalCase` 或 `camelCase` (如 `MaxRetryCount`, `defaultTimeout`)
- **私有字段**: `camelCase` (如 `userId`, `txHash`)

#### 代码风格
- 使用 `gofmt` 格式化代码
- 使用 `golangci-lint` 进行代码检查
- 遵循 Effective Go 和 Go Code Review Comments
- 优先使用结构体而非 map
- 错误处理使用 `errors.Is`, `errors.As`

#### 项目结构
```
cmd/           # 主程序入口
internal/      # 私有应用代码
  - api/       # HTTP handlers
  - service/   # 业务逻辑
  - repository/# 数据访问层
  - model/     # 数据模型
pkg/           # 公共库
config/        # 配置文件
scripts/       # 构建和部署脚本
```

### Solidity 合约规范

#### 命名约定
- **合约**: `PascalCase` (如 `NovaToken`, `Governance`)
- **函数**: `camelCase` (如 `transfer`, `approve`, `stakeTokens`)
- **事件**: `PascalCase` (如 `Transfer`, `Approval`, `Staked`)
- **常量**: `UPPER_SNAKE_CASE` (如 `MAX_SUPPLY`, `DECIMALS`)
- **状态变量**: `camelCase` (如 `totalSupply`, `owner`)
- **参数**: `camelCase` (如 `recipient`, `amount`)

#### 代码风格
- 使用 4 空格缩进
- 每个合约不超过 500 行
- 函数不超过 50 行
- 使用 OpenZeppelin 合约库
- 遵循 Solidity Style Guide
- 使用 NatSpec 注释

#### 安全规范
- 使用 `nonReentrant` 修饰符防止重入攻击
- 使用 `onlyOwner` 或基于角色的访问控制
- 零地址检查
- SafeMath 或 Solidity 0.8+ 内置溢出检查
- 使用 Checks-Effects-Interactions 模式

---

## 开发流程

### 分支策略
- `main`: 生产环境代码
- `develop`: 开发主分支
- `feature/*`: 功能开发分支
- `bugfix/*`: Bug 修复分支
- `hotfix/*`: 紧急修复分支

### 提交规范
使用 Conventional Commits:
- `feat`: 新功能
- `fix`: Bug 修复
- `docs`: 文档更新
- `style`: 代码格式调整
- `refactor`: 重构
- `test`: 测试相关
- `chore`: 构建/工具链更新

示例:
```
feat(frontend): add staking dashboard UI
fix(backend): resolve token balance sync issue
feat(contract): implement governance voting mechanism
```

### 代码审查
- 所有 PR 必须经过至少一人审查
- 自动化测试必须通过
- 代码覆盖率不低于 80%
- 安全扫描无高危漏洞

---

## 测试规范

### React 前端测试
```bash
# 单元测试
npm test

# 测试覆盖率
npm run test:coverage

# E2E 测试
npm run test:e2e

# 类型检查
npm run type-check
```

### Go 后端测试
```bash
# 单元测试
go test ./...

# 覆盖率
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out

# 集成测试
go test -tags=integration ./...
```

### Solidity 合约测试
```bash
# Hardhat 测试
npx hardhat test

# Foundry 测试
forge test

# Gas 报告
forge test --gas-report

# 覆盖率
forge coverage
```

### 测试要求
- 单元测试覆盖率 >= 80%
- 关键业务逻辑必须有集成测试
- 合约必须包含 fuzzing 测试
- 所有公开 API 必须有测试用例

---

## 安全规范

### 通用安全
- 永远不要提交敏感信息 (私钥、密码、API Key)
- 使用环境变量管理配置
- 定期更新依赖修复安全漏洞
- 使用 `.gitignore` 排除敏感文件

### React 安全
- 使用 `npm audit` 检查依赖漏洞
- 使用 `eslint-plugin-security` 进行安全扫描
- 输入验证和输出编码 (DOMPurify)
- 使用环境变量管理敏感信息
- 实施 CSP (Content Security Policy)
- 验证所有用户输入，防止 XSS 攻击

### Go 安全
- 使用 `go mod audit` 检查依赖
- 使用 `gosec` 进行安全扫描
- 避免使用 `exec.Command` 执行用户输入
- SQL 注入防护 (使用参数化查询)

### Solidity 安全
- 合约部署前必须经过审计
- 使用 OpenZeppelin 安全合约
- 实现紧急暂停机制
- 多签钱包管理升级权限
- 使用 Slither 进行静态分析

---

## 构建与部署

### React 前端构建
```bash
# 开发模式
npm run dev

# 生产构建
npm run build

# 预览生产构建
npm run preview

# 类型检查
npm run type-check

# Lint 检查
npm run lint

# 格式化代码
npm run format
```

### Go 后端构建
```bash
# 开发模式
go run cmd/server/main.go

# 生产构建
go build -o bin/server cmd/server/main.go

# 交叉编译
GOOS=linux GOARCH=amd64 go build -o bin/server-linux cmd/server/main.go
```

### Solidity 合约部署
```bash
# 编译
npx hardhat compile

# 部署到测试网
npx hardhat run scripts/deploy.js --network goerli

# 验证合约
npx hardhat verify --network goerli <CONTRACT_ADDRESS> <CONSTRUCTOR_ARGS>

# Foundry 部署
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

### CI/CD 流水线
- 自动化测试 (所有语言)
- 代码质量检查 (lint, format)
- 安全扫描 (SAST, dependency scan)
- 自动构建和部署到测试环境
- 手动审批后部署到生产环境

---

## 文档规范

### 代码文档
- Rust: 使用 `///` 和 `//!` 文档注释
- Go: 使用 `//` 和 godoc 格式
- Solidity: 使用 NatSpec `@notice`, `@param`, `@return`

### 项目文档
- README.md: 项目介绍和快速开始
- docs/architecture.md: 架构设计文档
- docs/api.md: API 接口文档
- docs/deployment.md: 部署指南
- docs/security.md: 安全最佳实践

### 合约文档
- 每个合约必须有用途说明
- 公开函数必须有 NatSpec 注释
- 事件必须有说明文档
- 升级说明和兼容性文档

---

## 性能优化

### React 前端
- 使用 React.memo 和 useMemo 优化渲染
- 使用 useCallback 缓存函数引用
- 实现虚拟滚动 (react-window, react-virtualized)
- 代码分割和懒加载 (React.lazy, Suspense)
- 使用 Web Workers 处理密集计算
- 优化图片加载 (Next.js Image, lazy loading)
- 使用 TanStack Query 缓存和去重请求
- 实现服务端渲染 (SSR) 或静态生成 (SSG)

### Go 后端
- 使用连接池 (数据库, Redis)
- 实现缓存策略
- 使用 pprof 进行性能分析
- 并发控制 (worker pool, rate limiting)

### Solidity 合约
- Gas 优化 (打包存储, 使用 calldata)
- 批量操作减少交易次数
- 使用 EIP-1167 最小代理合约
- 链下计算, 链上验证

---

## 监控与日志

### 日志规范
- React: 使用 `console.log`, `console.error`, 或专业日志库 (如 `loglevel`)
- Go: 使用 `zap` 或 `logrus`
- Solidity: 使用事件记录重要操作

### 日志级别
- ERROR: 错误需要立即处理
- WARN: 警告信息
- INFO: 关键业务操作
- DEBUG: 调试信息

### 监控指标
- API 响应时间
- 合约调用成功率
- Gas 消耗统计
- 用户活跃度
- 系统资源使用率

---

## 开发工具

### 必需工具
- React/Node.js: `node`, `npm`, `yarn` 或 `pnpm`
- Go: `go`, `gofmt`, `golangci-lint`
- Solidity: `node`, `npm`, `hardhat`, `forge`

### 推荐工具
- IDE: VSCode / WebStorm
- Git 客户端: GitKraken / SourceTree
- API 测试: Postman / Insomnia
- 区块链浏览器: Etherscan / Blockscout
- React 开发工具: React DevTools, Redux DevTools

---

## 版本管理

### 语义化版本
- MAJOR.MINOR.PATCH (如 1.2.3)
- MAJOR: 不兼容的 API 变更
- MINOR: 向后兼容的功能新增
- PATCH: 向后兼容的 Bug 修复

### 发布流程
1. 更新版本号
2. 更新 CHANGELOG.md
3. 创建 Git tag
4. 构建发布包
5. 部署到生产环境

---

## 团队协作

### 沟通工具
- 代码审查: GitHub PR
- 即时通讯: Discord / Slack
- 项目管理: Jira / Linear
- 文档协作: Notion / Confluence

### 会议规范
- 每日站会: 15 分钟, 同步进度
- 周会: 技术分享和规划
- 代码审查会: 定期进行
- 架构评审: 重要变更前

---

## 合规与法律

### 数据隐私
- 遵守 GDPR / CCPA
- 用户数据加密存储
- 隐私政策透明化

### 金融合规
- KYC/AML 流程
- 反洗钱监控
- 监管报告机制

### 知识产权
- 开源许可证 (MIT / Apache 2.0)
- 第三方库许可证合规
- 专利风险评估

---

## 附录

### 快速命令参考

#### React/Node.js
```bash
npm create vite@latest <project>  # 创建新项目
npm install                       # 安装依赖
npm run dev                       # 开发模式
npm run build                     # 生产构建
npm run test                      # 运行测试
npm run lint                      # Lint 检查
npm run format                    # 格式化代码
npm run type-check                # TypeScript 类型检查
```

#### Go
```bash
go mod init <module>         # 初始化模块
go build                     # 构建
go test ./...                # 测试
golangci-lint run            # Lint
gofmt -w .                   # 格式化
```

#### Solidity
```bash
npx hardhat init             # 初始化项目
npx hardhat compile          # 编译
npx hardhat test             # 测试
npx hardhat coverage         # 覆盖率
forge init                   # Foundry 初始化
forge test                   # 测试
forge build                  # 构建
```

### 常用资源
- Rust 官方文档: https://doc.rust-lang.org/
- Go 官方文档: https://go.dev/doc/
- Solidity 文档: https://docs.soliditylang.org/
- OpenZeppelin: https://docs.openzeppelin.com/
- Hardhat 文档: https://hardhat.org/docs
- Foundry 文档: https://book.getfoundry.sh/

---

**最后更新**: 2025-12-31
**维护者**: NovaToken 开发团队
