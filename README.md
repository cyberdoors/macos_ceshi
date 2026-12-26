# 验证 Rumark 的 Markdown 测试文档

本文件用于验证 Rumark macOS 版对 Markdown 语法的渲染与编辑表现，CI 启动应用时直接打开本文件。

## 标题与文本

普通段落，包含 **加粗**、*斜体*、***加粗斜体***、~~删除线~~、`行内代码` 与 [链接](https://github.com/launcher-rs/rumark)。

> 引用块：支持多行引用与嵌套引用。
>
> > 二级引用。

## 列表

- 无序列表项一
- 无序列表项二
  - 嵌套子项
- 无序列表项三

1. 有序列表项一
2. 有序列表项二
3. 有序列表项三

- [x] 已完成任务
- [ ] 未完成任务

## 代码块

```rust
fn main() {
    println!("Hello, Rumark on macOS!");
}
```

## 表格

| 平台 | 架构 | 状态 |
| :--- | :---: | ---: |
| Windows | x86_64 | 已验证 |
| macOS | aarch64 | 待验证 |
| Linux | x86_64 | 已验证 |

## 分隔线与图片

---

![示例图片](https://www.rust-lang.org/static/images/rust-logo-blk.svg)

## 数学公式

行内公式 $E = mc^2$，块级公式：

$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$

## Mermaid

```mermaid
flowchart LR
    A[下载] --> B[启动] --> C[截图]
```
