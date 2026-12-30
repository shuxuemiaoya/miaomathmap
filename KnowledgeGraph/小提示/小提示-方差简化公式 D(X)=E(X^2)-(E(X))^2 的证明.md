---
id: "T3bf9a260ceb311"
kind: "tip"
title: "方差简化公式 D(X)=E(X^2)-(E(X))^2 的证明"
类别: "快速辨析"
来源: ["2026版《高中知识清单·数学》"]
来源知识点: ["[[总结性知识点/总结-方差的有关性质.md]]"]
所属小节: "[[知识图谱/知识图谱-7.3 离散型随机变量的数字特征知识图谱.md]]"
原栏目: "知识拓展"
被引用: ["[[KnowledgeGraph/组织层/2026版 高中知识清单 数学.md]]", "[[KnowledgeGraph/总结性知识点/总结-方差的有关性质.md]]"]
---

$D(X)=\sum_{i=1}^n (x_i-E(X))^2 p_i$

$=\sum_{i=1}^n [x_i^2-2x_i E(X)+(E(X))^2] p_i$

$=x_1^2 p_1+x_2^2 p_2+\cdots+x_n^2 p_n-2E(X)\cdot(x_1 p_1+x_2 p_2+\cdots+x_n p_n)+(E(X))^2\cdot(p_1+p_2+\cdots+p_n)$

$=\sum_{i=1}^n x_i^2 p_i - 2E(X)\cdot E(X) + (E(X))^2$

$=E(X^2)-(E(X))^2$。
