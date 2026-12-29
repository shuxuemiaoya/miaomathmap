---
id: "Kb0ca5822d42fec"
kind: "knowledge"
title: "函数y=Asin(ωx+φ)及y=Acos(ωx+φ)的周期公式"
knowledge_number: 128
learning_objective: "掌握利用换元法推导函数 y=Asin(ωx+φ) 及 y=Acos(ωx+φ)（A≠0,ω>0）的最小正周期公式 T=2π/ω。"
先修知识: ["[[KnowledgeGraph/讲解性知识点/知识点-周期函数、周期与最小正周期的定义.md]]"]
来源总结（拓展）: ["[[KnowledgeGraph/总结性知识点/总结-5 函数y=Asin(ωx+φ)和y=Acos(ωx+φ)(A≠0,ω≠0)的性质（2026高中知识清单·数学）.md]]"]
被引用: ["[[KnowledgeGraph/知识串联/人教A-必修第一册/第五章 三角函数/探究与发现 函数y=Asin(ωx+φ)及函数y=Acos(ωx+φ)的周期（学习单元）.md]]", "[[KnowledgeGraph/总结性知识点/总结-5 函数y=Asin(ωx+φ)和y=Acos(ωx+φ)(A≠0,ω≠0)的性质（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/概念或公式/重点/重点-函数y=Asin(ωx+φ)及y=Acos(ωx+φ)的周期公式.md]]", "[[KnowledgeGraph/问题袋/思考-探究正弦余弦型函数周期与解析式系数的关系.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/miaomathmap.canvas]]"]
---

从前面的例子中可以看出，函数

$$
y = A \sin (\omega x + \varphi), x \in \mathbf {R}
$$

及函数

$$
y = A \cos (\omega x + \varphi), x \in \mathbf {R}
$$

（其中 $A, \omega, \varphi$ 为常数，且 $A \neq 0, \omega > 0$ ）的周期仅与自变量的系数有关。那么，如何用自变量的系数表示上述函数的周期呢？

事实上，令 $z = \omega x + \varphi$ ，那么由 $x\in \mathbf{R}$ 得 $z\in \mathbf{R}$ ，且函数 $y = A\sin z$ ， $z\in \mathbf{R}$ 及函数 $y = A\cos z$ ， $z\in \mathbf{R}$ 的周期都是 $2\pi$

因为

$$
z + 2 \pi = (\omega x + \varphi) + 2 \pi = \omega \left(x + \frac {2 \pi}{\omega}\right) + \varphi ,
$$

所以，对于任意 $x$ ，当自变量 $x$ 增加 $\frac{2\pi}{\omega}$ 时，函数值就重复出现；并且当增加量小于 $\frac{2\pi}{\omega}$ 时，函数值不会总重复出现．即

$$
T = \frac {2 \pi}{\omega}
$$

是使等式

$$
A \sin [ \omega (x + T) + \varphi ] = A \sin (\omega x + \varphi),
$$

$$
A \cos [ \omega (x + T) + \varphi ] = A \cos (\omega x + \varphi)
$$

成立的[最小正数](../%E6%A6%82%E5%BF%B5%E6%88%96%E5%85%AC%E5%BC%8F/%E5%85%AC%E5%BC%8F/%E5%85%AC%E5%BC%8F-%E6%AD%A3%E5%BC%A6%E5%9E%8B%E4%B8%8E%E4%BD%99%E5%BC%A6%E5%9E%8B%E5%87%BD%E6%95%B0%E7%9A%84%E5%91%A8%E6%9C%9F%E5%85%AC%E5%BC%8F.md)。从而，函数

$$
y = A \sin (\omega x + \varphi), x \in \mathbf {R}
$$

及函数

$$
y = A \cos (\omega x + \varphi), x \in \mathbf {R}
$$

的周期 $T = \frac{2\pi}{\omega}$

根据这个结论，我们可以由这类函数的解析式直接写出函数的周期.
