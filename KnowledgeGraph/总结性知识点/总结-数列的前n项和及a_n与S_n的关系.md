---
id: "S46ffb29cc6b093"
kind: "summary_knowledge"
title: "数列的前n项和及a_n与S_n的关系"
所属小节: "[[知识图谱/知识图谱-4.1 数列的概念知识图谱.md]]"
知识属性: "公式"
来源类型: "总结"
learning_objective: "理解数列前n项和的定义，掌握由前n项和S_n求通项a_n的分段公式。"
summarizes: ["[[KnowledgeGraph/讲解性知识点/知识点-数列的前 n 项和及其公式.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-由前 n 项和求通项公式.md]]"]
小提示: ["[[小提示/小提示-已知S_n求a_n的注意点.md]]", "[[小提示/小提示-常见的裂项技巧.md]]"]
使用方法: ["[[使用方法/使用方法-与数列有关的新定义问题的解题思路.md]]", "[[使用方法/使用方法-与数列有关的结构不良问题解题策略.md]]", "[[使用方法/使用方法-倒序相加法求数列前n项和.md]]", "[[使用方法/使用方法-公式法求数列前n项和.md]]", "[[使用方法/使用方法-分组求和法.md]]", "[[使用方法/使用方法-并项求和法.md]]", "[[使用方法/使用方法-数列与不等式交汇问题的解题方法.md]]", "[[使用方法/使用方法-数列中的奇偶项问题处理方法.md]]", "[[使用方法/使用方法-由S_n与a_n之间的关系求通项公式.md]]", "[[使用方法/使用方法-破解以时代热点为背景的数列应用问题的关键.md]]", "[[使用方法/使用方法-裂项相消法.md]]"]
来源: ["2026版《高中知识清单·数学》"]
重要程度: "3星"
knowledge_role: "summary"
被引用: ["[[KnowledgeGraph/组织层/2026版 高中知识清单 数学.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-数列的前 n 项和及其公式.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-由前 n 项和求通项公式.md]]", "[[KnowledgeGraph/使用方法/使用方法-与数列有关的新定义问题的解题思路.md]]", "[[KnowledgeGraph/使用方法/使用方法-与数列有关的结构不良问题解题策略.md]]", "[[KnowledgeGraph/使用方法/使用方法-倒序相加法求数列前n项和.md]]", "[[KnowledgeGraph/使用方法/使用方法-公式法求数列前n项和.md]]", "[[KnowledgeGraph/使用方法/使用方法-分组求和法.md]]", "[[KnowledgeGraph/使用方法/使用方法-并项求和法.md]]", "[[KnowledgeGraph/使用方法/使用方法-数列与不等式交汇问题的解题方法.md]]", "[[KnowledgeGraph/使用方法/使用方法-数列中的奇偶项问题处理方法.md]]", "[[KnowledgeGraph/使用方法/使用方法-由S_n与a_n之间的关系求通项公式.md]]", "[[KnowledgeGraph/使用方法/使用方法-破解以时代热点为背景的数列应用问题的关键.md]]", "[[KnowledgeGraph/使用方法/使用方法-裂项相消法.md]]", "[[KnowledgeGraph/小提示/小提示-已知S_n求a_n的注意点.md]]", "[[KnowledgeGraph/小提示/小提示-常见的裂项技巧.md]]", "[[KnowledgeGraph/知识图谱/知识图谱-4.1 数列的概念知识图谱.md]]", "[[KnowledgeGraph/知识图谱/知识图谱-第四章 数列全章知识图谱.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/BSBSRJA/三层/人教A-选择性必修第二册/canvas-数列的概念.canvas]]", "[[KnowledgeGraph/canvas/BSBSRJA/四层/人教A-选择性必修第二册/canvas-数列的前 n 项和与通项的关系.canvas]]"]
---

1. **相关概念**：数列 $\{a_n\}$ 从第 $1$ 项起到第 $n$ 项止的各项之和，称为数列 $\{a_n\}$ 的**前 $n$ 项和**，记作 $S_n$，即 $S_n=a_1+a_2+\cdots+a_n$。
   如果数列 $\{a_n\}$ 的前 $n$ 项和 $S_n$ 与它的序号 $n$ 之间的对应关系可以用一个式子表示，那么这个式子叫做这个数列的**前 $n$ 项和公式**。
2. **$a_n$ 与 $S_n$ 的关系**：

$$a_n=\begin{cases} S_1, & n=1, \\ S_n-S_{n-1}, & n \geqslant 2. \end{cases}$$
