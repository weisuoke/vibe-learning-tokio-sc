# Tokio 源码学习路线图

## 1. 前置知识清单（地基检查）

### 层级 1：Rust 语言基础
- [ ] 所有权、借用、生命周期
- [ ] 泛型与 Trait
- [ ] 智能指针（Box, Rc, Arc, RefCell）
- [ ] 闭包与迭代器
- [ ] 错误处理（Result, Option）
- [ ] unsafe Rust 基础

### 层级 2：Rust 高级特性
- [ ] Pin 与 Unpin
- [ ] PhantomData 与型变
- [ ] 过程宏（proc-macro）
- [ ] 内部可变性模式
- [ ] 内存模型与原子操作

### 层级 3：异步编程核心
- [ ] Future trait 原理
- [ ] async/await 语法糖展开
- [ ] Waker 与 Context
- [ ] 异步运行时概念

### 层级 4：系统编程知识
- [ ] 操作系统 I/O 模型（阻塞/非阻塞/多路复用）
- [ ] epoll/kqueue/IOCP 机制
- [ ] 线程与并发原语
- [ ] 内存布局与缓存

---

## 2. 学习路径依赖图

```mermaid
flowchart TB
    subgraph L1["🧱 层级1: Rust基础"]
        A1[所有权与借用] --> A2[生命周期]
        A2 --> A3[泛型与Trait]
        A3 --> A4[智能指针]
        A4 --> A5[闭包]
    end

    subgraph L2["⚙️ 层级2: Rust高级"]
        B1[unsafe Rust] --> B2[原子操作与内存序]
        B2 --> B3[Pin/Unpin]
        A3 --> B4[PhantomData]
        B3 --> B5[内部可变性]
    end

    subgraph L3["🔄 层级3: 异步核心"]
        C1[Future Trait] --> C2[Poll与状态机]
        C2 --> C3[Waker机制]
        C3 --> C4[async/await展开]
        C4 --> C5[手写Future]
    end

    subgraph L4["💻 层级4: 系统知识"]
        D1[IO模型对比] --> D2[epoll原理]
        D2 --> D3[非阻塞Socket]
        D3 --> D4[线程池模型]
    end

    subgraph L5["🎯 层级5: Tokio源码"]
        E1[mio源码] --> E2[tokio-runtime]
        E2 --> E3[调度器scheduler]
        E3 --> E4[task系统]
        E4 --> E5[IO driver]
        E5 --> E6[timer实现]
        E6 --> E7[sync原语]
    end

    A5 --> B1
    A4 --> B5
    B3 --> C1
    B2 --> D2
    B5 --> C3
    C5 --> E1
    D4 --> E2
```

---

## 3. 核心 20% 知识（产生 80% 效果）

### 📦 3.1 Rust 高级特性（20%核心）

| 核心知识 | 为何重要 |
|---------|---------|
| **Pin<T>** | Tokio 所有 Future 核心 |
| **原子操作 Ordering** | 无锁数据结构基础 |
| **unsafe 与裸指针** | 源码中大量使用 |
| **trait object vs 泛型** | 理解动态分发 |

#### 原子化问题：

**Pin<T>:**
1. 为什么自引用结构体需要 Pin？请画出一个会被 move 破坏的例子
2. `Pin<&mut T>` 和 `&mut T` 的区别是什么？
3. Unpin trait 的作用是什么？哪些类型默认实现了 Unpin？
4. 如何安全地从 `Pin<Box<T>>` 获取 `&mut T`？
5. `pin_project` 宏解决了什么问题？

**原子操作:**
1. Ordering::Relaxed 和 Ordering::SeqCst 的区别？
2. 什么场景用 Acquire-Release？画出内存屏障
3. `AtomicUsize::compare_exchange` 的两个 Ordering 参数分别作用？
4. 为什么 Tokio 很多地方用 `Relaxed` 而不是更强的序？

**unsafe:**
1. `unsafe impl Send/Sync` 的语义是什么？
2. Tokio 中 `UnsafeCell` 的典型使用模式？
3. 裸指针 `*const T` 与引用 `&T` 在异步上下文的区别？

---

### 🔄 3.2 异步核心（20%核心）

| 核心知识 | 为何重要 |
|---------|---------|
| **Future::poll 状态机** | 一切异步的基础 |
| **Waker 创建与唤醒** | 理解调度器本质 |
| **async 展开后的结构** | 理解生成的代码 |

#### 原子化问题：

**Future Trait:**
```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

1. 为什么 poll 的 self 是 `Pin<&mut Self>` 而不是 `&mut self`？
2. `Poll::Pending` 返回后，谁负责再次调用 poll？如何通知？
3. 手写一个延迟 N 次 poll 后返回值的 Future
4. 为什么 Future 需要是 `Send` 才能 `tokio::spawn`？

**Waker:**
1. `Waker::wake()` 内部做了什么？（vtable 调用）
2. 一个 Waker 可以被 clone 和多次 wake 吗？
3. 如何自己构造一个 Waker？（RawWaker + vtable）
4. `cx.waker().clone()` 为什么是必要的操作？

**async 展开:**
```rust
async fn example() {
    let a = foo().await;
    let b = bar().await;
    a + b
}
```
1. 上面代码展开后的状态机有几个状态？
2. 展开后的匿名结构体为什么可能是 `!Unpin`？
3. 跨 await 持有的变量存储在哪里？

---

### 💻 3.3 系统编程（20%核心）

| 核心知识 | 为何重要 |
|---------|---------|
| **epoll 三件套** | Linux 事件驱动核心 |
| **非阻塞 I/O** | 理解为何需要 poll |
| **work-stealing** | Tokio 调度器核心 |

#### 原子化问题：

**epoll:**
1. `epoll_create`, `epoll_ctl`, `epoll_wait` 分别做什么？
2. 水平触发 (LT) 和边缘触发 (ET) 的区别？Tokio 用哪个？
3. 一个 fd 就绪后，如果不处理会怎样？(LT vs ET)
4. `epoll_wait` 的 timeout 参数如何影响 CPU 使用率？

**非阻塞 IO:**
1. `read()` 返回 `EWOULDBLOCK` 意味着什么？
2. 非阻塞 socket 的 `connect()` 如何判断连接成功？
3. 为什么非阻塞 I/O 必须配合事件通知？

**调度:**
1. work-stealing 相比全局队列的优势？
2. 本地队列满了怎么办？
3. 什么情况会触发 steal？

---

### 🎯 3.4 Tokio 源码模块（20%核心）

| 核心模块 | 文件位置 | 核心概念 |
|---------|---------|---------|
| **Task 结构** | `runtime/task/` | Header + Harness + Future |
| **调度器** | `runtime/scheduler/` | multi_thread vs current_thread |
| **IO Driver** | `io/driver/` | mio 封装 + Registration |
| **核心同步** | `sync/` | Semaphore (万物基础) |

#### 原子化问题：

**Task 系统 (`runtime/task/`):**
```rust
// 简化结构
struct Task {
    header: Header,      // 状态 + waker vtable
    scheduler: S,        // 调度器引用
    future: F,           // 用户 Future
}
```

1. `JoinHandle<T>` 和 `Task` 的关系是什么？
2. Task 的生命周期由谁管理？引用计数在哪里？
3. `task::waker` 如何与 `Header` 关联？
4. 为什么 Task 使用 `#[repr(C)]` 布局？

**调度器 (`runtime/scheduler/multi_thread/`):**
1. `worker::Context` 包含哪些关键字段？
2. `park` 和 `unpark` 对应什么操作？
3. LIFO slot 是什么？为何能提升性能？
4. `global_queue` vs `local_queue` 的访问策略？

**IO Driver (`io/driver/`):**
1. `Registration` 如何将 mio 事件转为 waker？
2. `ScheduledIo` 的 waiters 列表如何组织？
3. `readiness` 状态机的转换规则？
4. `poll_read_ready` 的实现流程？

---

## 3.5 可跳过的 80% 枝节

### ❌ 第一阶段可跳过

| 模块 | 原因 |
|------|------|
| `tokio::fs` | 线程池封装，非核心异步 |
| `tokio::process` | 平台特定实现 |
| `tokio::signal` | 次要功能 |
| Windows IOCP 细节 | 除非目标平台 |
| `tracing` 集成 | 可观测性，非核心 |
| `tokio-util` codecs | 应用层协议 |

### ❌ 第二阶段可跳过

| 模块 | 原因 |
|------|------|
| `Loom` 测试框架 | 除非贡献代码 |
| `bytes` crate 细节 | 理解接口即可 |
| feature flags 条件编译 | 复杂但非核心逻辑 |
| 各种 `cfg` 平台适配 | 按需查看 |

---

## 4. 推荐学习顺序与资源

```mermaid
gantt
    title Tokio源码学习计划
    dateFormat X
    axisFormat %s
  
    section 第一周：Future基础
    手写简单Future    :a1, 0, 2
    理解Waker         :a2, 2, 4
    async展开分析     :a3, 4, 7
  
    section 第二周：运行时雏形
    mini-runtime实现  :b1, 7, 10
    mio源码阅读       :b2, 10, 14
  
    section 第三周：Tokio核心
    Task结构分析      :c1, 14, 17
    调度器源码        :c2, 17, 21
  
    section 第四周：IO与同步
    IO Driver         :d1, 21, 24
    sync原语          :d2, 24, 28
```

### 🔗 关键源码文件阅读顺序

```
1. tokio/src/runtime/task/core.rs      # Task核心结构
2. tokio/src/runtime/task/harness.rs   # Task执行
3. tokio/src/runtime/scheduler/multi_thread/worker.rs  # 工作线程
4. tokio/src/runtime/scheduler/multi_thread/queue.rs   # 任务队列
5. tokio/src/io/driver/mod.rs          # IO驱动入口
6. tokio/src/io/driver/scheduled_io.rs # IO就绪状态
7. tokio/src/sync/batch_semaphore.rs   # 信号量（sync基础）
```

---

## 5. 实践检验清单

完成以下任务说明理解到位：

- [ ] 不用 tokio，只用 `std::future` 手写能运行的单线程 executor
- [ ] 解释为什么 `Rc<RefCell<T>>` 不能跨 await
- [ ] 画出 `tokio::spawn(async { ... })` 的完整调用链
- [ ] 解释 `TcpStream::poll_read` 返回 `Pending` 后发生了什么
- [ ] 描述 work-stealing 调度器如何平衡负载