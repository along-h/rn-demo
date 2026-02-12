# Daka Monorepo

使用 pnpm 管理的 Monorepo 项目，包含 React Native 移动端和 NestJS 后端。

## 项目结构

```
daka-monorepo/
├── apps/
│   ├── mobile/          # React Native 移动端应用
│   └── backend/         # NestJS 后端服务
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.json
├── .eslintrc.js
└── .prettierrc
```

## 技术栈

- **包管理**: pnpm workspace + Lerna
- **前端**: React Native + TypeScript
- **后端**: NestJS + TypeScript
- **代码规范**: ESLint + Prettier
- **类型检查**: TypeScript

## 快速开始

### 安装依赖

```bash
pnpm install
```

### 运行移动端

```bash
# iOS
pnpm mobile ios

# Android
pnpm mobile android
```

### 运行后端

```bash
# 开发模式
pnpm backend dev

# 生产模式
pnpm backend build
pnpm backend start
```

## 开发命令

### 代码检查与格式化

```bash
# ESLint 检查
pnpm lint

# ESLint 修复
pnpm lint:fix

# Prettier 格式化
pnpm format

# Prettier 检查
pnpm format:check

# TypeScript 类型检查
pnpm type-check
```

### 工作区命令

```bash
# 在移动端工作区执行命令
pnpm mobile <command>

# 在后端工作区执行命令
pnpm backend <command>
```

### Lerna 命令

```bash
# 查看所有包
pnpm lerna:list

# 给特定包添加依赖
npx lerna add <package> --scope=mobile
npx lerna add <package> --scope=backend

# 在所有包中运行脚本
npx lerna run test
npx lerna run build

# 清理所有 node_modules
pnpm lerna:clean
```

更多 Lerna 用法请查看 [Lerna 使用指南](LERNA_GUIDE.md)

## 项目规范

- 所有代码使用 TypeScript
- 遵循统一的 ESLint 规则
- 使用 Prettier 进行代码格式化
- 提交前确保通过 lint 和 type-check
