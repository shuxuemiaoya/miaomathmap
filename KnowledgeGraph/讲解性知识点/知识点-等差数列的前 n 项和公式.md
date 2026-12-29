---
id: "K1f623639d50a19"
kind: "knowledge"
title: "等差数列的前 n 项和公式"
knowledge_number: 965
learning_objective: "由倒序相加推导含首末项和含公差的两种求和公式。"
先修知识: ["[[KnowledgeGraph/讲解性知识点/知识点-前 n 个正整数求和的倒序相加法.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-等差数列的通项公式.md]]"]
来源总结: ["[[KnowledgeGraph/总结性知识点/总结-等差数列的前 n 项和公式（2026高中知识清单·数学）.md]]"]
来源总结（拓展）: ["[[KnowledgeGraph/总结性知识点/总结-等差数列前 n 项和的常用性质（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/总结性知识点/总结-等差数列的前 n 项和公式与二次函数的关系（2026高中知识清单·数学）.md]]"]
被引用: ["[[KnowledgeGraph/知识串联/人教A-选择性必修第二册/第四章 数列/4.2 等差数列/等差数列的前 n 项和公式.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-两个独立条件确定等差数列.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-中国古代数列求和与垛积方法.md]]", "[[KnowledgeGraph/讲解性知识点/知识点-数列的函数观点、求和方法和推理结构.md]]", "[[KnowledgeGraph/总结性知识点/总结-等差数列前 n 项和的常用性质（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/总结性知识点/总结-等差数列的前 n 项和公式与二次函数的关系（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/总结性知识点/总结-等差数列的前 n 项和公式（2026高中知识清单·数学）.md]]", "[[KnowledgeGraph/概念或公式/重点/重点-等差数列的前 n 项和公式.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/miaomathmap.canvas]]", "[[KnowledgeGraph/canvas/三层/人教A-选择性必修第二册/canvas-等差数列.canvas]]", "[[KnowledgeGraph/canvas/四层/人教A-选择性必修第二册/canvas-等差数列的前 n 项和公式.canvas]]"]
---

可以发现，上述方法的妙处在于将 $1+2+3+\cdots+n$ “倒序”为 $n+(n-1)+(n-2)+\cdots+1$ ，再将两式相加，得到 n 个相同的数（即 $n+1$ ）相加，从而把不同数的求和转化为 n 个相同的数求和.

对于等差数列 $\{a_{n}\}$ ，因为 $a_{1}+a_{n}=a_{2}+a_{n-1}=\cdots=a_{n}+a_{1}$ ，由上述方法得到启示，我们用两种方式表示 $S_{n}$ ：

$$
S _ {n} = a _ {1} + a _ {2} + \dots + a _ {n},\tag{②}
$$

$$
S _ {n} = a _ {n} + a _ {n - 1} + \dots + a _ {1}.\tag{③}
$$

②+③，得

$$
\begin{array}{r l} 2 S _ {n} & = (a _ {1} + a _ {n}) + (a _ {2} + a _ {n - 1}) + \dots + (a _ {n} + a _ {1}) \\ & = \underbrace {(a _ {1} + a _ {n}) + (a _ {1} + a _ {n}) + \cdots + (a _ {1} + a _ {n})} _ {n \text {个}} \\ & = n (a _ {1} + a _ {n}). \end{array}
$$

由此得到等差数列 $\{a_{n}\}$ 的前 $n$ 项和公式

$$
\boxed {S _ {n} = \frac {n \left(a _ {1} + a _ {n}\right)}{2}.}\tag{1}
$$

$$
\frac {a _ {1} + a _ {n}}{2} = \frac {a _ {1} + a _ {2} + \cdots + a _ {n}}{n},
$$

对于等差数列 $\{a_{n}\}$ ，利用公式（1），只要已知等差数列 $\{a_{n}\}$ 的首项 $a_{1}$ 和末项 $a_{n}$ ，就可以求得前 $n$ 项和 $S_{n}$ 。另外，如果已知首项 $a_{1}$ 和公差 $d$ ，那么这个等差数列就完全确定了，所以我们也可以用 $a_{1}$ 和 $d$ 来表示 $S_{n}$ 。

把等差数列的通项公式 $a_{n} = a_{1} + (n - 1)d$ 代入公式(1)，可得

$$
S _ {n} = n a _ {1} + \frac {n (n - 1)}{2} d.\tag{2}
$$
