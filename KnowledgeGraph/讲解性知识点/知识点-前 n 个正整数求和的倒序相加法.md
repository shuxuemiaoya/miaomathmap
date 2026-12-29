---
id: "K747998f63ad8c0"
kind: "knowledge"
title: "前 n 个正整数求和的倒序相加法"
knowledge_number: 964
learning_objective: "把同一个和式正写和倒写，通过对应项相加得出前 n 个正整数的和。"
被引用: ["[[KnowledgeGraph/知识串联/人教A-选择性必修第二册/第四章 数列/4.2 等差数列/等差数列的前 n 项和公式.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-等差数列的前 n 项和公式.md]]", "[[KnowledgeGraph/概念或公式/重点/重点-前 n 个正整数求和的倒序相加法.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/miaomathmap.canvas]]", "[[KnowledgeGraph/canvas/三层/人教A-选择性必修第二册/canvas-等差数列.canvas]]", "[[KnowledgeGraph/canvas/四层/人教A-选择性必修第二册/canvas-等差数列的前 n 项和公式.canvas]]"]
先修知识: ["[[KnowledgeGraph/讲解性知识点/知识点-前 n 个正整数的和与奇偶分类.md]]"]
---

如果对公式 $S_{n}=1+2+3+\cdots+n=\frac{n(n+1)}{2}$ 作变形，可得

$$
2 S _ {n} = 2 (1 + 2 + 3 + \dots + n) = n (n + 1),
$$

它相当于两个 $S_{n}$ 相加，而结果变成 n 个 $(n+1)$ 相加.

受此启发，我们得到下面的方法：

$$
S _ {n} = 1 + \quad 2 \quad + \quad 3 \quad + \dots + n,
$$

$$
S _ {n} = n + (n - 1) + (n - 2) + \dots + 1,
$$

将上述两式相加，可得

$$
\begin{array}{r l} 2 S _ {n} & = (n + 1) + [ (n - 1) + 2 ] + [ (n - 2) + 3 ] + \dots + (1 + n) \\ & = \underbrace {(1 + n) + (1 + n) + \cdots + (1 + n)} _ {n \text {个}} \\ & = n (n + 1), \end{array}
$$

所以

$$
S _ {n} = 1 + 2 + 3 + \dots + n = \frac {n (n + 1)}{2}.
$$
