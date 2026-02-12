# Vite ENV 切换

[English](./README.md) | 简体中文

## 为什么使用这个插件？

在 Vite 项目中，环境变量通常通过启动时的 env 文件加载和注入，且无法切换。该插件允许开发者在开发环境中切换不同的环境变量，以便在开发过程中针对不同的后端环境（开发、预发、生产环境等）进行调试。

你需要注意的是：这个插件可以阅读`.env.production`生产环境的配置，但不建议您这么做！ 如果您在开发环境下切换到生产 API 带来的问题开发者无法承担

## 如何使用

### 安装

你可以使用 `npm`, `yarn` and `pnpm`(推荐) 来安装这个插件

```bash
npm install vite-apiswitcher --save-dev
# 或 
pnpm add vite-apiswitcher -D
```

这个插件仅对 **vite** 项目有效。如果你的项目使用 webpack、rebuild 或其他构建工具，请不要安装此插件。

## 项目结构

该项目采用 monorepo 结构，包含两个包和一个文档文件夹：
- `plugin`: 核心 vite 插件代码。
- `playground`: 用于测试插件
- `docs`: 文档

## 参与贡献

本项目开放并欢迎提交 issues 和 PR。