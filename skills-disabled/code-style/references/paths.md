# Rust 路径规范

## 规则

2. 宏写 `::` 没什么问题。
3. 可以通过 `use` 独立导入的目标项，导入后使用短名。包括**enum variant**。名称冲突通过 `as` 别名处理。
5. 导入 `Arc` 后使用 `Arc::clone`。
7. turbofish `::<T>`、`::<_>`、`::<T, U>` 尽量改成通过 `let` 类型标注提供推导上下文。

## 示例

| 表达 | 判定 | 原因或改法 |
| --- | --- | --- |
| `parse::<Device>()` | 改 | `let device: Device = text.parse()?;` |
| `State::Ready`（enum variant） | 改 | `use State::Ready;` 后使用 `Ready` |
| `serde_json::from_str(input)` | 不清楚？ | 因为去了模块名确实一下看不出来是 json |
| `std::sync::Arc::clone(&value)` | 改 | 导入 `Arc`，保留 `Arc::clone` |
| `tokio::main` 属性宏 | 好 | 宏路径 |
| `Device::try_from(value)` | 好 | trait 关联调用 |
| `JsValue::NULL`、`Duration::ZERO` | 好 | 关联常量 |
| `Self::Err`、`D::Error`、`S::Ok` | 好 | 关联类型 |
| `R::Refs<'a>` | 好 | 泛型关联类型 |
| `<T as Trait>::method(value)` | 没问题 | 无法独立导入的关联项 |