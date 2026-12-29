---
id: "Kc09b7d2a5afcf8"
kind: "knowledge"
title: "前 n 个正整数的和与奇偶分类"
knowledge_number: 963
learning_objective: "分别在项数为奇数或偶数时配对，得出相同的求和公式。"
被引用: ["[[KnowledgeGraph/讲解性知识点/知识点-前 n 个正整数求和的倒序相加法.md]]", "[[KnowledgeGraph/概念或公式/重点/重点-前 n 个正整数的和与奇偶分类.md]]"]
被画布引用: ["[[KnowledgeGraph/canvas/miaomathmap.canvas]]", "[[KnowledgeGraph/canvas/三层/人教A-选择性必修第二册/canvas-等差数列.canvas]]", "[[KnowledgeGraph/canvas/四层/人教A-选择性必修第二册/canvas-等差数列的前 n 项和公式.canvas]]"]
先修知识: ["[[KnowledgeGraph/讲解性知识点/知识点-高斯首尾配对求和法.md]]"]
---

对于数列①，设 $a_{n} = n$ ，那么高斯的计算方法可以表示为

$$
(a _ {1} + a _ {1 0 0}) + (a _ {2} + a _ {9 9}) + \dots + (a _ {5 0} + a _ {5 1}) = 1 0 1 \times 5 0 = 5 0 5 0.
$$

可以发现，高斯在计算中利用了

$$
a _ {1} + a _ {1 0 0} = a _ {2} + a _ {9 9} = \dots = a _ {5 0} + a _ {5 1}
$$

这一特殊关系，这就是上一小节例 5 中性质的应用，它使不同数的求和问题转化成了相同数（即 101）的求和，从而简

化了运算.

将上述方法推广到一般，可以得到：

当 $n$ 是偶数时，有

$$
a _ {1} + a _ {n} = a _ {2} + a _ {n - 1} = \dots = a _ {\frac {n}{2}} + a _ {\frac {n}{2} + 1},
$$

于是有

$$
\begin{array}{r l} S _ {n} & = 1 + 2 + 3 + \dots + n \\ & = (1 + n) + [ 2 + (n - 1) ] + \dots + \left[ \frac {n}{2} + \left(\frac {n}{2} + 1\right) \right] \\ & = \underbrace {(1 + n) + (1 + n) + \cdots + (1 + n)} _ {\frac {n}{2} \text {个}} \\ & = \frac {n (1 + n)}{2}. \end{array}
$$

当 $n$ 为奇数时，有

$$
\begin{array}{r l} & {S _ {n} = 1 + 2 + 3 + \dots + n} \\ & {\qquad = (1 + n) + [ 2 + (n - 1) ] + \dots + \Big [ \Big (\frac {n + 1}{2} - 1 \Big) + \Big (\frac {n + 1}{2} + 1 \Big) \Big ] + \frac {n + 1}{2}} \\ & {\qquad = \underbrace {(1 + n) + (1 + n) + \cdots + (1 + n)} _ {\frac {n - 1}{2} \text {个}} + \frac {n + 1}{2}} \\ & {\qquad = \frac {n - 1}{2} \bullet (1 + n) + \frac {n + 1}{2}} \\ & {\qquad = \frac {n (1 + n)}{2}.} \end{array}
$$

所以，对任意正整数 $n$ ，都有

$$
S _ {n} = 1 + 2 + 3 + \dots + n = \frac {n (1 + n)}{2}.
$$
