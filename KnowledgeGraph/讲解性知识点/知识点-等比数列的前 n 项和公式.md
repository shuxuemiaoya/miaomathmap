---
id: "K69036f93a948bd"
kind: "knowledge"
title: "等比数列的前 n 项和公式"
knowledge_number: 972
learning_objective: "掌握用错位相减法推导等比数列前 n 项和公式，并严格区分 q=1 与 q≠1 两种情形。"
先修知识: ["[[KnowledgeGraph/讲解性知识点/知识点-等比数列的通项公式.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-数列的前 n 项和及其公式.md]]"]
来源总结: ["[[KnowledgeGraph/总结性知识点/总结-等比数列的前 n 项和公式（2026高中知识清单·数学）.md]]"]
来源总结（拓展）: ["[[KnowledgeGraph/总结性知识点/总结-等比数列前 n 项和公式与指数函数的关系（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/总结性知识点/总结-等比数列前 n 项和的常用性质（2026高中知识清单·数学）.md]]"]
被引用: ["[[KnowledgeGraph/讲解性知识点/知识点-中国古代数列求和与垛积方法.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-数列的函数观点、求和方法和推理结构.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-由部分和估算棋盘麦粒总量.md]]", "[[KnowledgeGraph/总结性知识点/总结-等比数列前 n 项和公式与指数函数的关系（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/总结性知识点/总结-等比数列前 n 项和的常用性质（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/总结性知识点/总结-等比数列的前 n 项和公式（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/概念或公式/重点/重点-等比数列的前 n 项和公式.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/miaomathmap.canvas]]", "[[KnowledgeGraph/canvas/三层/人教A-选择性必修第二册/canvas-等比数列.canvas]]", "[[KnowledgeGraph/canvas/四层/人教A-选择性必修第二册/canvas-等比数列的前 n 项和公式.canvas]]"]
---

设等比数列 $\{a_{n}\}$ 的首项为 $a_1$ ，公比为 $q$ ，则 $\{a_{n}\}$ 的前 $n$ 项和是

$$
S _ {n} = a _ {1} + a _ {2} + a _ {3} + \dots + a _ {n}.
$$

根据等比数列的通项公式，上式可写成

$$
S _ {n} = a _ {1} + a _ {1} q + a _ {1} q ^ {2} + \dots + a _ {1} q ^ {n - 1}.\tag{①}
$$

我们发现，如果用公比 $q$ 乘①的两边，可得

$$
q S _ {n} = a _ {1} q + a _ {1} q ^ {2} + \dots + a _ {1} q ^ {n - 1} + a _ {1} q ^ {n}.\tag{②}
$$

①②两式的右边有很多相同的项，用①的两边分别减去②的两边，就可以消去这些相同的项，可得 $S_{n}-qS_{n}=a_{1}-a_{1}q^{n}$ ，即

$$
(1 - q) S _ {n} = a _ {1} (1 - q ^ {n}).
$$

因此，当 $q \neq 1$ 时，我们就得到了等比数列的前 $n$ 项和公式

$$
S _ {n} = \frac {a _ {1} (1 - q ^ {n})}{1 - q} (q \neq 1).\tag{1}
$$

因为 $a_{n} = a_{1}q^{n - 1}$ ，所以公式（1）还可以写成

$$
S _ {n} = \frac {a _ {1} - a _ {n} q}{1 - q} (q \neq 1).\tag{2}
$$
