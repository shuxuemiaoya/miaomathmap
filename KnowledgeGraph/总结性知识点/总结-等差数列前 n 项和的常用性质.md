---
id: "S1884ad06286a41"
kind: "summary_knowledge"
title: "等差数列前 n 项和的常用性质"
知识属性: "性质"
来源类型: "总结"
learning_objective: "掌握等差数列前 n 项和的片段和性质、奇偶项和性质及 Sn/n 的性质。"
小提示: ["[[小提示/小提示-等差数列前 n 项和均值点的共线性质.md]]"]
使用方法: ["[[使用方法/使用方法-根据等差数列前 n 项和公式的性质构造等差数列.md]]", "[[使用方法/使用方法-等差数列项数的“等和性质”.md]]"]
来源: ["2026版《高中知识清单·数学》"]
link_status: "pending"
重要程度: "★★★"
knowledge_role: "summary"
被引用: ["[[KnowledgeGraph/组织层/2026版 高中知识清单 数学.md]]", "[[KnowledgeGraph/使用方法/使用方法-根据等差数列前 n 项和公式的性质构造等差数列.md]]", "[[KnowledgeGraph/使用方法/使用方法-等差数列项数的“等和性质”.md]]", "[[KnowledgeGraph/小提示/小提示-等差数列前 n 项和均值点的共线性质.md]]", "[[KnowledgeGraph/知识图谱/知识图谱-4.2 等差数列知识图谱.md]]", "[[KnowledgeGraph/知识图谱/知识图谱-第四章 数列全章知识图谱.md]]"]
---

已知等差数列 $\{a_n\}$ 的公差为 $d$，前 $n$ 项和为 $S_n$，则有如下性质：

1) $S_n = \frac{n(a_1 + a_n)}{2} = \frac{n(a_m + a_{n-m+1})}{2}$（$n, m \in \mathbf{N}^*$，且 $n \ge m$）。

2) $S_k, S_{2k} - S_k, S_{3k} - S_{2k}, \cdots$ 组成公差为 $k^2 d$ 的等差数列（$k \in \mathbf{N}^*$）。

3) ① 若 $\{a_n\}$ 的项数为 $2n$（$n \in \mathbf{N}^*$），则 $S_{2n} = n(a_n + a_{n+1})$，$S_{\text{偶}} - S_{\text{奇}} =$

$nd$，$\frac{S_{\text{偶}}}{S_{\text{奇}}} = \frac{a_{n+1}}{a_n}$（$S_{\text{奇}} \neq 0, a_n \neq 0$）；② 若 $\{a_n\}$ 的项数为 $2n-1$（$n \in \mathbf{N}^*$），则 $S_{2n-1} = (2n-1)a_n$，$S_{\text{奇}} - S_{\text{偶}} = a_n$，$\frac{S_{\text{偶}}}{S_{\text{奇}}} = \frac{n-1}{n}$（$S_{\text{奇}} \neq 0$）。

4) $\left\{\frac{S_n}{n}\right\}$ 是公差为 $\frac{d}{2}$ 的等差数列。

5) 若 $\{b_n\}$ 为等差数列，$T_n$ 为其前 $n$ 项和，则 $\frac{a_m}{b_m} = \frac{S_{2m-1}}{T_{2m-1}}$（$m \in \mathbf{N}^*$，且 $b_m \neq 0, T_{2m-1} \neq 0$）。
