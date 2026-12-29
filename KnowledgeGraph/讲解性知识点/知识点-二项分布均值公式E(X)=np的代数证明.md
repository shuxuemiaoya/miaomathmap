---
id: "Kdd9d3164a0c873"
kind: "knowledge"
title: "二项分布均值公式E(X)=np的代数证明"
knowledge_number: 1194
learning_objective: "能利用吸收恒等式 $kC_n^k = nC_{n-1}^{k-1}$ 与二项式定理严格证明 $E(X)=np$。"
先修知识: ["[[KnowledgeGraph/讲解性知识点/知识点-二项分布均值与方差公式（含n=1,2特例验证）.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-二项式定理的猜想与组合证明.md]]"]
被引用: ["[[KnowledgeGraph/知识串联/人教A-选择性必修第三册/第七章 随机变量及其分布/7.4 二项分布与超几何分布/二项分布.md]]", "[[KnowledgeGraph/概念或公式/重点/重点-二项分布均值公式E(X)=np的代数证明.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/miaomathmap.canvas]]", "[[KnowledgeGraph/canvas/三层/人教A-选择性必修第三册/canvas-二项分布与超几何分布.canvas]]", "[[KnowledgeGraph/canvas/四层/人教A-选择性必修第三册/canvas-二项分布.canvas]]"]
---

下面我们对均值进行证明.

令 $q = 1 - p$ ，由 $k\mathrm{C}_n^k = n\mathrm{C}_{n - 1}^{k - 1}$ ，可得

$$
E (X) = \sum_ {k = 0} ^ {n} k \mathrm{C} _ {n} ^ {k} p ^ {k} q ^ {n - k} = \sum_ {k = 1} ^ {n} n \mathrm{C} _ {n - 1} ^ {k - 1} p ^ {k} q ^ {n - k} = n p \sum_ {k = 1} ^ {n} \mathrm{C} _ {n - 1} ^ {k - 1} p ^ {k - 1} q ^ {n - 1 - (k - 1)}.
$$

令 $k - 1 = m$ ，则

$$
E (X) = n p \sum_ {m = 0} ^ {n - 1} \mathrm{C} _ {n - 1} ^ {m} p ^ {m} q ^ {n - 1 - m} = n p (p + q) ^ {n - 1} = n p.
$$
