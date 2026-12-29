---
id: "Db0de3fd31769b7"
kind: "deep_understanding"
title: "等比数列前 n 项和公式的推导"
原栏目: "知识拓展"
类别: "二次理解"
来源: ["2026版《高中知识清单·数学》"]
来源知识点: ["[[总结性知识点/总结-等比数列的前 n 项和公式（2026高中知识清单·数学）.md]]"]
理解角度: "等价表述"
被引用: ["[[KnowledgeGraph/组织层/2026版 高中知识清单 数学.md]]", "[[KnowledgeGraph/总结性知识点/总结-等比数列的前 n 项和公式（2026高中知识清单·数学）.md]]"]
---

**方法一（错位相减法）：**$S_n = a_1 + a_1 q + a_1 q^2 + \cdots + a_1 q^{n-1}$ ①。

在 ① 式两边同乘 $q$，得 $q S_n = a_1 q + a_1 q^2 + \cdots + a_1 q^{n-1} + a_1 q^n$ ②。

由 ①$-$②，得 $(1 - q) S_n = a_1 - a_1 q^n$，所以当 $q \neq 1$ 时，$S_n = \frac{a_1(1 - q^n)}{1 - q}$。

又 $a_n = a_1 q^{n-1}$，所以 $S_n = \frac{a_1 - a_n q}{1 - q}$（$q \neq 1$）。显然，当 $q = 1$ 时，$S_n = n a_1$。

**方法二（定义法）：**由等比数列的定义，得当 $n \ge 2$ 时，$\frac{a_2}{a_1} = \frac{a_3}{a_2} = \cdots = \frac{a_n}{a_{n-1}} = q$。根据等比性质，得 $\frac{a_2 + a_3 + \cdots + a_n}{a_1 + a_2 + \cdots + a_{n-1}} = \frac{S_n - a_1}{S_n - a_n} = q$（$n \ge 2$），故 $(1 - q) S_n = a_1 - a_n q$（$n \ge 2$）。又当 $n = 1$ 时，等式也成立，故当 $q \neq 1$ 时，有 $S_n = \frac{a_1 - a_n q}{1 - q}$（$q \neq 1, n \in \mathbf{N}^*$），又 $a_n = a_1 q^{n-1}$，所以 $S_n = \frac{a_1(1 - q^n)}{1 - q}$（$q \neq 1, n \in \mathbf{N}^*$）。

**方法三（方程法）：**当 $n \ge 2$ 时，由 $S_n = a_1 + a_2 + a_3 + \cdots + a_n = a_1 + q(a_1 + a_2 + a_3 + \cdots + a_{n-1}) = a_1 + q S_{n-1} = a_1 + q(S_n - a_n)$，得 $(1 - q) S_n = a_1 - a_n q$。又当 $n = 1$ 时，等式也成立，故当 $q \neq 1$ 时，有 $S_n = \frac{a_1 - a_n q}{1 - q}$（$n \in \mathbf{N}^*$），以下步骤同方法二。

**方法四（累加法）：**当 $n \ge 2$ 时，$a_n = a_1 + (a_2 - a_1) + (a_3 - a_2) + \cdots + (a_n - a_{n-1}) = a_1 + a_1(q - 1) + a_2(q - 1) + \cdots + a_{n-1}(q - 1) = a_1 + (a_1 + a_2 + \cdots + a_{n-1})(q - 1) = a_1 + (S_n - a_n)(q - 1)$，整理，得 $(1 - q) S_n = a_1 - a_n q$。又当 $n = 1$ 时，等式也成立，故当 $q \neq 1$ 时，有 $S_n = \frac{a_1 - a_n q}{1 - q}$（$n \in \mathbf{N}^*$），以下步骤同方法二。
