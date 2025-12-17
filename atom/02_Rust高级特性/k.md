# 02_Rust高级特性 知识点列表

根据 Tokio 源码学习路线，本大类包含以下知识点：

1. **Pin与Unpin** - Tokio所有Future的核心，理解自引用结构体和内存固定
2. **原子操作与内存序** - 无锁数据结构基础，理解Ordering和内存屏障
3. **unsafe_Rust** - 源码中大量使用，理解unsafe语义和裸指针
4. **PhantomData与型变** - 类型系统高级特性，理解生命周期约束
5. **内部可变性模式** - UnsafeCell和RefCell，理解异步上下文中的共享可变性

---

## 学习顺序建议

建议按以下顺序学习：

```
unsafe Rust (基础)
    ↓
原子操作与内存序
    ↓
Pin与Unpin ← 【当前】
    ↓
PhantomData与型变
    ↓
内部可变性模式
```

**前置知识：**
- Rust 基础特性（所有权、借用、生命周期）
- 智能指针（Box, Rc, Arc, RefCell）
- 泛型与 Trait

**后续学习：**
- 异步编程核心（Future trait、Waker、async/await）
- Tokio 源码核心模块

---

## 核心20%知识速查

| 知识点 | 为何重要 | 在Tokio中的应用 |
|--------|---------|----------------|
| **Pin<T>** | Tokio所有Future核心 | Future::poll 的 self 参数 |
| **原子操作** | 无锁数据结构基础 | 调度器、任务队列 |
| **unsafe** | 源码中大量使用 | Task结构、裸指针操作 |
| **trait object vs 泛型** | 理解动态分发 | dyn Future、waker vtable |
| **PhantomData** | 型变和生命周期约束 | 标记类型参数 |
| **UnsafeCell** | 内部可变性 | 共享状态、Mutex实现 |

---

**开始学习：** 请按照编号顺序阅读每个知识点的详细文档。
