# Verso → Shiroa 书籍转换清单

命名规范：`books/<full-book-name-lowercase-hyphenated>/`（使用书的全名、小写、`-` 断词）。

## 已确认使用 Verso 编写的仓库

| 书名 | `books/` 输出目录 | 上游 Verso 仓库 | 入口目录 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| Functional Programming in Lean | `books/functional-programming-in-lean/` | `https://github.com/leanprover/fp-lean` | `upstream/fp-lean/book` | 已完成 |
| Theorem Proving in Lean 4 | `books/theorem-proving-in-lean4/` | `https://github.com/leanprover/theorem_proving_in_lean4` | `upstream/theorem_proving_in_lean4/book` | 已完成 |
| The Lean Language Reference | `books/the-lean-language-reference/` | `https://github.com/leanprover/reference-manual` | `upstream/reference-manual` | 待转换 |
| Functional Programming in Lean（中文版） | `books/functional-programming-in-lean-zh/` | `https://github.com/Lean-zh/fp-lean-zh` | `upstream/fp-lean-zh/book` | 待转换 |
| Theorem Proving in Lean 4（中文版） | `books/theorem-proving-in-lean-4-zh/` | `https://github.com/Lean-zh/tp-lean-zh` | `upstream/tp-lean-zh/book` | 待转换 |

## 非 Verso 仓库（暂不纳入 `verso2shiroa`）

- `leanprover-community/mathematics_in_lean`：不使用 Verso（使用 Sphinx/HTML 方案）。
