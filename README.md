# Frontend Coding Agent

> 一个面向前端项目的 AI Coding Agent。

🚧 **项目仍在开发中（Work in Progress）**

---

## 项目简介

Frontend Coding Agent 是一个独立设计并实现的 AI Coding Agent 项目。

它的目标不是替代 IDE，也不是追求全自动编程，而是帮助开发者更安全、更透明地理解和修改前端项目。

第一阶段聚焦于 Vue 2 项目，后续逐步扩展到 React、TypeScript 等技术栈。

---

## 第一阶段目标（MVP）

实现一个能够在公开 Vue 2 示例项目中完成简单 Bug 修复的 AI Agent。

主要能力包括：

- 理解项目结构
- 搜索和阅读相关代码
- 分析调用关系
- 生成修改方案
- 修改前请求用户确认
- 展示修改 Diff
- 运行 lint / test / build 验证修改结果
- 总结本次任务执行过程

---

## 设计原则

### Human in the Loop

涉及写文件、执行命令、Git 操作等高风险行为时，必须经过用户确认。

### 可验证

Agent 的结论需要通过真实运行结果验证，而不是仅依赖模型推理。

### 小步迭代

优先完成一个可工作的 MVP，再逐步扩展能力。

---

## 当前状态

目前正在学习 AI Agent 工程实践，并设计第一版产品架构。

当前学习重点：

- AI Agent
- Tools
- Context
- Memory
- Permission
- MCP

---

## 技术方向（暂定）

- TypeScript
- Node.js
- AI Agent
- Vue 2
- React（规划中）

---

## License

MIT