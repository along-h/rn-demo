# 快速开始指南

## 1. 安装 pnpm

如果还未安装 pnpm，请先安装：

```bash
npm install -g pnpm
```

## 2. 安装所有依赖

在项目根目录运行：

```bash
pnpm install
```

这将安装根目录和所有子项目的依赖。

## 3. 运行后端

```bash
# 开发模式
pnpm backend dev

# 或者直接进入 backend 目录
cd apps/backend
pnpm dev
```

后端将在 http://localhost:3000 启动

API 端点：

- http://localhost:3000/api
- http://localhost:3000/api/health

## 4. 运行移动端

### 准备工作

React Native 需要一些额外的环境配置：

#### iOS (仅 macOS)

1. 安装 Xcode
2. 安装 CocoaPods：`sudo gem install cocoapods`
3. 安装 iOS 依赖：

```bash
cd apps/mobile/ios
pod install
cd ..
```

#### Android

1. 安装 Android Studio
2. 配置 Android SDK 和环境变量
3. 启动 Android 模拟器或连接真机

### 运行应用

```bash
# iOS (仅 macOS)
pnpm mobile ios

# Android
pnpm mobile android

# 或者先启动 Metro
pnpm mobile start
```

## 5. 代码规范检查

```bash
# 检查所有代码
pnpm lint

# 自动修复
pnpm lint:fix

# 格式化代码
pnpm format

# 检查格式
pnpm format:check

# 类型检查
pnpm type-check
```

## 6. 开发建议

### VS Code 配置

1. 打开工作区文件：`daka.code-workspace`
2. 安装推荐的扩展（VS Code 会自动提示）

### 推荐扩展

- ESLint
- Prettier
- Jest
- Jest Runner

## 7. 项目结构

```
daka-monorepo/
├── apps/
│   ├── mobile/              # React Native 前端
│   │   ├── src/
│   │   │   └── App.tsx
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── .eslintrc.js
│   └── backend/             # NestJS 后端
│       ├── src/
│       │   ├── main.ts
│       │   ├── app.module.ts
│       │   ├── app.controller.ts
│       │   └── app.service.ts
│       ├── package.json
│       ├── tsconfig.json
│       └── .eslintrc.js
├── package.json             # 根配置
├── pnpm-workspace.yaml      # pnpm 工作区配置
├── lerna.json               # Lerna 配置
├── tsconfig.json            # TypeScript 基础配置
├── .eslintrc.js             # ESLint 统一配置
├── .prettierrc              # Prettier 统一配置
└── .gitignore
```

## 8. 常用命令

### 工作区级别

```bash
# 在所有项目中运行命令
pnpm -r <command>

# 在特定项目中运行命令
pnpm --filter mobile <command>
pnpm --filter backend <command>

# 添加依赖
pnpm --filter mobile add <package>
pnpm --filter backend add <package>

# 添加开发依赖
pnpm --filter mobile add -D <package>
pnpm --filter backend add -D <package>
```

### Lerna 命令

```bash
# 查看所有包
npx lerna list
npx lerna list --long  # 查看详细信息

# 给特定包添加依赖
npx lerna add <package> --scope=mobile
npx lerna add <package> --scope=backend
npx lerna add <package> --scope=mobile --dev  # 添加开发依赖

# 在所有包中运行脚本
npx lerna run test
npx lerna run build
npx lerna run test --parallel  # 并行运行

# 在特定包中运行脚本
npx lerna run test --scope=backend

# 在所有包中执行命令
npx lerna exec -- <command>
npx lerna exec --scope=mobile -- <command>

# 清理所有 node_modules
npx lerna clean

# 重新安装依赖
npx lerna bootstrap
```

**📖 详细 Lerna 使用指南**: 查看 [LERNA_GUIDE.md](LERNA_GUIDE.md)

### 快捷命令

```bash
# 后端
pnpm backend dev        # 开发模式
pnpm backend build      # 构建
pnpm backend start      # 生产模式
pnpm backend test       # 测试

# 移动端
pnpm mobile ios         # 运行 iOS
pnpm mobile android     # 运行 Android
pnpm mobile start       # 启动 Metro
pnpm mobile test        # 测试
```

## 9. 下一步

- [ ] 配置数据库（如需要）
- [ ] 添加 API 路由和服务
- [ ] 开发移动端页面和组件
- [ ] 配置 CI/CD 流程
- [ ] 添加单元测试和 E2E 测试

## 10. 常见问题

### Metro bundler 错误

```bash
cd apps/mobile
pnpm start -- --reset-cache
```

### iOS pod 安装问题

```bash
cd apps/mobile/ios
pod deintegrate
pod install
```

### pnpm 安装失败

```bash
pnpm store prune
rm -rf node_modules
pnpm install
```

## 需要帮助？

查看各子项目的 README 文件获取更多详细信息：

- [移动端 README](apps/mobile/README.md)
- [后端 README](apps/backend/README.md)
- [Lerna 使用指南](LERNA_GUIDE.md)
