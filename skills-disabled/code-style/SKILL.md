---
name: code-style
description: Restatement of code-like-rust and naming. shouldn't exsit. but it works.
disable-model-invocation: true
---

# 控制流与副作用

- **控制流集中，具体操作拆小。** 一个业务动作的分支、顺序和状态转换应能在同一处顺着读完。
- 不要为了缩短函数，把判断、重试、错误分支逐层藏进 helper。抽出的函数负责具体操作，例如读文件、编码请求、写入状态，而不是接管半段业务流程。
- 长函数先减少重复工作、重复状态和无意义分支，再决定操作边界。不能靠机械拆函数达成行数要求。
- 优先用 `match` 表达互斥状态和完整分支。不要堆叠 `matches!`、否定条件和 early return，把一次转换写成一串门禁。
- 减少嵌套。遇到多层缩进，先重建状态模型、合并互斥分支、去掉重复判断；不能将七层嵌套原样搬到多个 helper。
- 副作用留在明确的操作边界，业务编排保留在中心流程。

# 类型：Parse, don't validate

- 外部字节、字符串、JSON 在边界解析成有语义的类型。内部函数接收已经解析的信息，不重新校验。
- 完成一次检查后，返回类型必须体现取得的事实。不要写 `Response -> Result<Response>` 这样的“检查成功再返回原对象”接口。
- 用 sum type 表达互斥状态。**自有函数参数不传布尔值**；检查布尔是否与另一个参数共同组成一个枚举，例如 `Option<T> + bool` 应改成带 payload 的枚举。
- 不用多个 `Option` 和布尔拼出非法状态组合。只有值确实可以缺失时才使用 `Option`。
- 外部协议要求的布尔值在序列化/解析边界转换；不要因此把同一布尔表示一路传进内部状态。第三方 trait 固定的签名在实现边界接入内部模型。
- 动作负责完成状态转换。例如 enroll 按请求建立或替换身份，不因为旧状态属于另一个 origin 就额外拒绝转换。
- 库和业务逻辑不靠 `unwrap`、`expect` 或任意 `unsafe` 驱动正常流程。测试与调用入口可以使用 `unwrap`、`expect`；不要将入口和库混为一谈。
- 必要的 unsafe 限定在维护不变量的实现边界，说明具体安全前提。不要配置整个 workspace 的 `unsafe_code = "forbid"`。

# 内存、表示与访问方式

- 减少 pointer indirection。避免逐元素 `Box`、树状堆对象和只为包装而存在的指针层。能内联的字段内联；变长数据用集中存储与偏移引用。
- 尽量不分配，不只优化热路径。循环复用缓冲区；不要为遍历临时 collect，不要为了调用 helper 克隆记录，不要对同一输入反复 parse/serialize。
- clippy的 large enum variant 不能 Box enum variant 修复。忽略，如有集合需求，写成 SoA。

# 命名与字面量

- 即使只有两个词，也要检查是否重复。例如只有一种事物时，不再加没有区分作用的前缀。
- **路径规则按稳定版 Rust 能否通过 `use` 独立导入目标项划分。** 模块中的自由函数、类型、模块级常量和 enum variant 先导入，再使用短名；有冲突时用明确的导入别名，不保留冗长限定路径。
- 不能通过 `use` 独立导入的关联项允许 `::`：inherent / trait 关联函数、方法、关联常量、关联类型，包括 `Self::Err`、`D::Error`、`R::Refs<'a>`。自有 API 与第三方 API 使用同一规则，不再要求改成接收者调用。
- 不为消除这些允许的路径增添泛型参数、具体类型展开、转换、包装函数、marker receiver 或改写 GAT。此前仅为消除路径所做的替代应恢复直接表达。
- `use` 声明和宏路径允许 `::`。规则的语义边界、正反例和未来 lint 判定顺序见 [路径规范](references/paths.md)。
- 不使用 turbofish：`::<T>`、`::<T, U>`、`::<_>` 等全部删除，推导不足时在 `let` 绑定上标注类型，将链式表达式拆成有类型的中间结果

```rust
let value: Settings = from_str(input)?;
let address: IpAddr = host.parse()?;
```

- 字符串字面量不要散落在控制流中。协议值用枚举/类型；SQL、模板和较长文本放到有语义的独立操作或资源中；共享的文本集中定义。

# 模块与视觉布局

- `lib.rs` 只负责连接私有模块与 re-export，不放函数、类型或实现。不用 `pub mod` 把内部目录结构直接当作公共 API；通过 `pub use` 暴露所需项。
- 有子模块的目录使用 `mod.rs` 作为入口。目录入口也保持薄，不把业务实现搬进 `mod.rs`。
- 不在函数词法域中声明 `struct`、`enum`、`impl` 或具名函数。放到模块顶层；正常的闭包不等于具名嵌套函数。

# 宏

主动、大量使用宏。

- 语法糖目的：承载重复结构等。
- DSL目的：
- 同一种结构反复出现时，先找已有宏；扩展已有宏优先于复制实现。
- 宏体现共同规则，调用点保留差异。不要用宏隐藏业务分支、状态转换和副作用顺序。
- 宏展开的项目类型、字段和方法同样需要文档与合适的可见性。

# 文档、lint 与日志

- 公共项和 private item 都写 Rustdoc，解释语义、边界和不变量，不只把名字翻译成一句话。
- 压缩表示需要注明其语义上的朴素 ADT，以及字段/位/列怎样对应它。
- 两个 lint 都在 workspace 集中启用，由 crate 继承：

```toml
[workspace.lints.rust]
missing_docs = "warn"

[workspace.lints.clippy]
missing_docs_in_private_items = "warn"
```

各 crate 的 `Cargo.toml` 使用已有的继承配置；缺少时添加：

```toml
[lints]
workspace = true
```

- 程序运行日志使用 `tracing`，不使用 `print!` / `println!` / `eprintln!` 输出运行状态。机器协议输出使用对应 serializer/writer。