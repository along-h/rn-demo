# Lerna 使用指南

本项目使用 Lerna + pnpm workspace 进行 monorepo 管理。

## 安装 Lerna

Lerna 已在根目录的 `devDependencies` 中配置，运行以下命令安装：

```bash
pnpm install
```

## Lerna 常用命令

### 1. 查看所有包

```bash
pnpm lerna:list
# 或
npx lerna list
```

查看详细信息：

```bash
npx lerna list --long
npx lerna list --json
```

### 2. 添加依赖

#### 给所有包添加依赖

```bash
npx lerna add <package>
```

#### 给特定包添加依赖

```bash
# 给 mobile 添加依赖
npx lerna add <package> --scope=mobile

# 给 backend 添加依赖
npx lerna add <package> --scope=backend
```

#### 添加开发依赖

```bash
npx lerna add <package> --dev --scope=mobile
```

#### 添加内部包依赖

```bash
# 将 backend 添加到 mobile 的依赖中
npx lerna add backend --scope=mobile
```

### 3. 删除依赖

Lerna 本身不直接支持删除依赖，需要手动编辑 `package.json` 后运行：

```bash
pnpm lerna:bootstrap
# 或
pnpm install
```

或者使用 pnpm：

```bash
pnpm --filter mobile remove <package>
pnpm --filter backend remove <package>
```

### 4. 清理所有 node_modules

```bash
pnpm lerna:clean
# 或
npx lerna clean
```

### 5. 重新安装依赖

```bash
pnpm lerna:bootstrap
# 或
npx lerna bootstrap
```

### 6. 在所有包中运行脚本

```bash
# 运行所有包的 test 脚本
pnpm lerna:run test
# 或
npx lerna run test

# 运行所有包的 build 脚本
npx lerna run build
```

#### 在特定包中运行脚本

```bash
npx lerna run test --scope=backend
npx lerna run build --scope=mobile
```

#### 并行运行

```bash
npx lerna run test --parallel
```

### 7. 在所有包中执行命令

```bash
# 在所有包中执行任意命令
pnpm lerna:exec -- <command>
# 或
npx lerna exec -- <command>

# 示例：在所有包中清除缓存
npx lerna exec -- rm -rf dist
```

#### 在特定包中执行命令

```bash
npx lerna exec --scope=mobile -- <command>
```

### 8. 检查包的变化

```bash
# 查看自上次发布以来发生变化的包
npx lerna changed

# 查看详细的 diff
npx lerna diff
```

## 实际使用示例

### 示例 1：给移动端添加 axios

```bash
npx lerna add axios --scope=mobile
```

### 示例 2：给后端添加开发依赖 @types/node

```bash
npx lerna add @types/node --scope=backend --dev
```

### 示例 3：给所有包添加 lodash

```bash
npx lerna add lodash
```

### 示例 4：运行所有包的测试

```bash
npx lerna run test
```

### 示例 5：只在 backend 运行 lint

```bash
npx lerna run lint --scope=backend
```

### 示例 6：并行运行所有包的 dev 脚本

```bash
npx lerna run dev --parallel
```

### 示例 7：查看所有包及版本

```bash
npx lerna list --long
```

## Lerna + pnpm 最佳实践

### 推荐的工作流程

1. **安装新依赖**

   ```bash
   # 使用 Lerna
   npx lerna add <package> --scope=<app-name>

   # 或使用 pnpm（更快）
   pnpm --filter <app-name> add <package>
   ```

2. **删除依赖**

   ```bash
   # 使用 pnpm
   pnpm --filter <app-name> remove <package>
   ```

3. **批量操作**

   ```bash
   # 使用 Lerna 批量运行脚本
   npx lerna run build
   npx lerna run test --parallel
   ```

4. **查看依赖关系**
   ```bash
   npx lerna list --graph
   npx lerna list --long
   ```

## 配置说明

### lerna.json

```json
{
  "version": "independent", // 独立版本模式
  "npmClient": "pnpm", // 使用 pnpm
  "useWorkspaces": true, // 使用 workspace
  "packages": ["apps/*"] // 包的位置
}
```

### package.json 中的 Lerna 脚本

```json
{
  "scripts": {
    "lerna:bootstrap": "lerna bootstrap",
    "lerna:clean": "lerna clean",
    "lerna:add": "lerna add",
    "lerna:list": "lerna list",
    "lerna:run": "lerna run",
    "lerna:exec": "lerna exec"
  }
}
```

## 常见问题

### Q: Lerna 和 pnpm workspace 有什么区别？

A:

- **pnpm workspace**: 主要负责依赖管理和包链接
- **Lerna**: 提供更高级的 monorepo 管理功能，如批量操作、版本管理、发布等

两者可以完美配合使用。

### Q: 应该用 Lerna 还是 pnpm 来安装依赖？

A:

- 日常开发推荐使用 **pnpm**，速度更快
- 批量操作和复杂场景使用 **Lerna**

### Q: 如何更新所有包的依赖？

A:

```bash
npx lerna exec -- pnpm update
```

### Q: 如何查看包之间的依赖关系？

A:

```bash
npx lerna list --graph
```

## 更多资源

- [Lerna 官方文档](https://lerna.js.org/)
- [pnpm Workspace 文档](https://pnpm.io/workspaces)
