---
id: "K09fad8d6d19776"
kind: "knowledge"
title: "由前 n 项和求通项公式"
knowledge_number: 1188
learning_objective: "掌握 a_1=S_1 与 a_n=S_n-S_{n-1}（n≥2）的关系，并能检验 n=1 是否可并入统一通项。"
先修知识: ["[[KnowledgeGraph/讲解性知识点/知识点-数列的前 n 项和及其公式.md]]"]
来源总结: ["[[KnowledgeGraph/总结性知识点/总结-数列的前n项和及a_n与S_n的关系（2026高中知识清单·数学）.md]]"]
被引用: ["[[KnowledgeGraph/知识串联/人教A-选择性必修第二册/第四章 数列/4.1 数列的概念/讲解片段/讲解-由 n²+n 求原数列的通项-02.md]]", "[[KnowledgeGraph/总结性知识点/总结-数列的前n项和及a_n与S_n的关系（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/概念或公式/重点/重点-由前 n 项和求通项公式.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/miaomathmap.canvas]]", "[[KnowledgeGraph/canvas/三层/人教A-选择性必修第二册/canvas-数列的概念.canvas]]", "[[KnowledgeGraph/canvas/四层/人教A-选择性必修第二册/canvas-数列的前 n 项和与通项的关系.canvas]]"]
---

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
