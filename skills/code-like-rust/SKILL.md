---
name: code-like-rust
description: Rust-like engineering discipline across programming languages. Apply when designing, implementing, refactoring, or reviewing code.
---

根据目标语言的特性灵活应用以下原则。

## 安全与模块化

- 在边界解析输入，用类型消除非法状态。
- 围绕不变量划分模块，最小化可见性、可变性和推理所需的上下文。
- 将 unsafe 及其安全前提封装在可独立审计的范围内，明确记录安全依据。

## 类型定义与内存布局

- 用精确的领域类型表达语义、值域、所有权和生命周期。
- 根据访问模式和数据规模设计紧凑的内存布局，关注缓存局部性、填充和间接寻址。
- 避免冗余存储和不必要的共享所有权，保证合理的时间与空间复杂度。

## 分配

- 默认追求稳态零堆分配，尤其是高频调用和循环路径。
- 在 API 设计阶段考虑存储的归属、预分配和跨调用复用，避免隐式分配与不必要的复制。
- 对无法消除的稳态分配，明确其必要性。