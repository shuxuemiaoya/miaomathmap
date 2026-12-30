---
id: "S5ba10789fa4579"
kind: "summary_knowledge"
title: "等差数列的前 n 项和公式"
知识属性: "公式"
来源类型: "总结"
learning_objective: "掌握等差数列前 n 项和的两个基本公式及其倒序相加推导法。"
summarizes: ["[[KnowledgeGraph/讲解性知识点/知识点-等差数列的前 n 项和公式.md]]"]
小提示: ["[[小提示/小提示-错位相减法求等差与等比乘积数列前 n 项和的解题模板.md]]"]
二次理解: ["[[二次理解/二次理解-对等差数列前 n 项和公式的解读.md]]"]
使用方法: ["[[使用方法/使用方法-求数列{ a_n }的前 n 项和的方法.md]]", "[[使用方法/使用方法-等差数列前 n 项和公式及其应用（方程思想）.md]]", "[[使用方法/使用方法-错位相减法求差比数列前n项和.md]]"]
来源: ["2026版《高中知识清单·数学》"]
重要程度: "★★★"
knowledge_role: "summary"
被引用: ["[[KnowledgeGraph/组织层/2026版 高中知识清单 数学.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-等差数列的前 n 项和公式.md]]", "[[KnowledgeGraph/二次理解/二次理解-对等差数列前 n 项和公式的解读.md]]", "[[KnowledgeGraph/使用方法/使用方法-求数列{ a_n }的前 n 项和的方法.md]]", "[[KnowledgeGraph/使用方法/使用方法-等差数列前 n 项和公式及其应用（方程思想）.md]]", "[[KnowledgeGraph/使用方法/使用方法-错位相减法求差比数列前n项和.md]]", "[[KnowledgeGraph/小提示/小提示-小题速解-利用 Sn n 成等差数列的性质.md]]", "[[KnowledgeGraph/小提示/小提示-错位相减法求等差与等比乘积数列前 n 项和的解题模板.md]]", "[[KnowledgeGraph/知识图谱/知识图谱-4.2 等差数列知识图谱.md]]", "[[KnowledgeGraph/知识图谱/知识图谱-第四章 数列全章知识图谱.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/BSBSRJA/三层/人教A-选择性必修第二册/canvas-等差数列.canvas]]", "[[KnowledgeGraph/canvas/BSBSRJA/四层/人教A-选择性必修第二册/canvas-等差数列的前 n 项和公式.canvas]]"]
---

设等差数列 $\{a_n\}$ 的公差为 $d$，前 $n$ 项和为 $S_n$，则

公式一：$S_n = \frac{n(a_1 + a_n)}{2}$，公式二：$S_n = na_1 + \frac{n(n-1)}{2}d$。

**知识拓展：等差数列的前 $n$ 项和公式的推导（倒序相加法）**

$S_n = a_1 + a_2 + \cdots + a_{n-1} + a_n$，倒序得 $S_n = a_n + a_{n-1} + \cdots + a_2 + a_1$，

两式相加得 $2S_n = (a_1 + a_n) + (a_2 + a_{n-1}) + \cdots + (a_n + a_1)$。

由等差数列的性质得 $a_1 + a_n = a_2 + a_{n-1} = \cdots = a_n + a_1$，

所以有 $S_n = \frac{n(a_1 + a_n)}{2}$（公式一）。

将 $a_n = a_1 + (n-1)d$ 代入公式一，得 $S_n = na_1 + \frac{n(n-1)}{2}d$（公式二）。
