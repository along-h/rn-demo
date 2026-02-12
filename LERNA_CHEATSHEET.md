# 🚀 Lerna 快速参考

## 最常用命令

### 📦 添加依赖

```bash
# 给移动端添加依赖
npx lerna add axios --scope=mobile

# 给后端添加依赖
npx lerna add @nestjs/swagger --scope=backend

# 给所有包添加依赖
npx lerna add lodash

# 添加开发依赖
npx lerna add typescript --scope=backend --dev
```

### 🗑️ 删除依赖

```bash
# 使用 pnpm 删除（推荐）
pnpm --filter mobile remove axios
pnpm --filter backend remove @nestjs/swagger

# 或手动编辑 package.json 后运行
pnpm install
```

### 📋 查看包信息

```bash
# 列出所有包
npx lerna list

# 查看详细信息（包含版本和路径）
npx lerna list --long

# JSON 格式输出
npx lerna list --json

# 查看包的依赖图
npx lerna list --graph
```

### 🏃 运行脚本

```bash
# 在所有包中运行 test
npx lerna run test

# 在所有包中并行运行 test
npx lerna run test --parallel

# 只在 backend 运行 lint
npx lerna run lint --scope=backend

# 只在 mobile 运行 build
npx lerna run build --scope=mobile
```

### 💻 执行命令

```bash
# 在所有包中执行命令
npx lerna exec -- pwd

# 在所有包中清除 dist 目录
npx lerna exec -- rm -rf dist

# 只在 mobile 执行命令
npx lerna exec --scope=mobile -- ls -la
```

### 🧹 清理和重装

```bash
# 清理所有 node_modules
npx lerna clean

# 重新安装所有依赖
npx lerna bootstrap

# 或使用 pnpm
pnpm install
```

### 🔍 查看变化

```bash
# 查看哪些包有变化
npx lerna changed

# 查看详细的代码差异
npx lerna diff
```

## 实用示例

### 场景 1: 新建一个功能，需要添加依赖

```bash
# 步骤 1: 给移动端添加 react-navigation
npx lerna add @react-navigation/native --scope=mobile

# 步骤 2: 给后端添加数据库驱动
npx lerna add @nestjs/typeorm --scope=backend
npx lerna add mysql2 --scope=backend
```

### 场景 2: 运行所有测试

```bash
# 串行运行（按顺序）
npx lerna run test

# 并行运行（更快）
npx lerna run test --parallel
```

### 场景 3: 构建所有项目

```bash
npx lerna run build
```

### 场景 4: 只测试后端

```bash
npx lerna run test --scope=backend
```

### 场景 5: 清理重装

```bash
# 删除所有 node_modules
npx lerna clean -y

# 重新安装
pnpm install
```

## 📌 快捷别名（已配置）

在 package.json 中已配置以下快捷命令：

```bash
pnpm lerna:bootstrap  # = npx lerna bootstrap
pnpm lerna:clean      # = npx lerna clean
pnpm lerna:add        # = npx lerna add
pnpm lerna:list       # = npx lerna list
pnpm lerna:run        # = npx lerna run
pnpm lerna:exec       # = npx lerna exec
```

## 💡 提示

1. **pnpm vs Lerna**: 日常依赖管理用 pnpm 更快，批量操作用 Lerna 更方便
2. **并行运行**: 使用 `--parallel` 可以大幅提升速度
3. **范围限制**: 使用 `--scope=<package-name>` 限制操作范围
4. **查看帮助**: 任何命令后加 `--help` 查看详细用法

## 📖 完整文档

查看 [LERNA_GUIDE.md](LERNA_GUIDE.md) 获取完整的使用指南和更多示例。
