---
id: "T61dedda2dbd304"
kind: "tip"
title: "含 e^x 或 ln x 不等式的同构变形方法"
类别: "操作技巧"
tags: ["同构", "指对互化", "不等式变形"]
来源: ["2026版《高中知识清单·数学》"]
来源知识点: ["[[总结性知识点/总结-函数的单调性和导数的关系.md]]"]
原栏目: "解题技法"
关联卡片: ["[[习题/Q070000004628.md]]", "[[总结性知识点/总结-函数的单调性和导数的关系.md]]"]
被引用: ["[[KnowledgeGraph/组织层/2026版 高中知识清单 数学.md]]", "[[KnowledgeGraph/总结性知识点/总结-函数的单调性和导数的关系.md]]"]
---

含有 $e^x$ 或 $\ln x$ 的不等式，通常通过变形，使不等号左右两侧的结构统一，从而更容易地观察出可构造的函数，常见的变形方法有如下几种：
1. $x e^x = e^{\ln x} \cdot e^x = e^{x + \ln x}$，$x + \ln x = \ln e^x + \ln x = \ln(x e^x)$；
2. $\frac{e^x}{x} = \frac{e^x}{e^{\ln x}} = e^{x - \ln x}$，$x - \ln x = \ln e^x - \ln x = \ln\frac{e^x}{x}$；
3. $\frac{x}{e^x} = \frac{e^{\ln x}}{e^x} = e^{\ln x - x}$，$\ln x - x = \ln x - \ln e^x = \ln\frac{x}{e^x}$。
