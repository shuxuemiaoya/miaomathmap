---
id: "Kaf5898aec9d772"
kind: "knowledge"
title: "数列的前 n 项和与通项的关系"
knowledge_number: 956
learning_objective: "解释前 n 项和，并由相邻部分和还原通项。"
被引用: ["[[KnowledgeGraph/概念或公式/重点/重点-数列的前 n 项和与通项的关系.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/三层/人教A-选择性必修第二册/canvas-数列的概念.canvas]]", "[[KnowledgeGraph/canvas/四层/人教A-选择性必修第二册/canvas-数列的前 n 项和与通项的关系.canvas]]"]
---

已知数列 $\{a_{n}\}$ 的前 $n$ 项和公式为 $S_{n} = n^{2} + n$ 

在对数列的研究中，求数列某些项的和是主要问题之一．我们把数列 $\{a_{n}\}$ 从第1项起到第 $n$ 项止的各项之和，称为数列 $\{a_{n}\}$ 的前 $n$ 项和，记作 $S_{n}$ ，即

$$
S _ {n} = a _ {1} + a _ {2} + \dots + a _ {n}.
$$

如果数列 $\{a_{n}\}$ 的前 $n$ 项和 $S_{n}$ 与它的序号 $n$ 之间的对应关系可以用一个式子来表示，那么这个式子叫做这个数列的前 $n$ 项和公式.

探索数列的求和公式，曾是古代算学家非常感兴趣的问题.

显然 $S_{1}=a_{1}$ ，而 $S_{n-1}=a_{1}+a_{2}+\cdots+a_{n-1}\quad(n\geqslant2)$ ，于是我们有

$$
a _ {n} = \left\{ \begin{array}{l l} S _ {1}, & n = 1, \\ S _ {n} - S _ {n - 1}, & n \geqslant 2. \end{array} \right.
$$

因为

$$
\begin{array}{r l} & a _ {1} = S _ {1} = 2, \\ & a _ {n} = S _ {n} - S _ {n - 1} \\ & \qquad = n ^ {2} + n - [ (n - 1) ^ {2} + (n - 1) ] \\ & \qquad = 2 n (n \geqslant 2), \end{array}
$$

并且当 n=1 时， $a_{1}=2\times1=2$ 依然成立.

所以 $\{a_{n}\}$ 的通项公式是 $a_{n}=2n$ .
