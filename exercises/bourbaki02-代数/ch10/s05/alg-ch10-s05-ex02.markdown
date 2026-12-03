## 题面

设 M 是一个 A-模。我们称 M 的子模 $\mathbf{M}'$ 是纯的，如果由正合序列 $0 \to \mathbf{M}' \to \mathbf{M} \to \mathbf{M} / \mathbf{M}' \to 0$ 所定义的复形是纯的（练习 1）。

a) 证明：当A是主理想环时，纯子模的概念与VII，§2，习题7中的概念一致。

b) 假设A-模M是平坦的。证明以下条件是等价的： $\alpha$ 子模 M' 是纯的；

β) 商模 M/M' 是平坦的；

$\gamma)$ 对每个理想 $\mathfrak{a}$ ⊂ $\mathbf{A}$ ，都有 $\mathbf{M}' \cap \mathfrak{a}\mathbf{M} = \mathfrak{a}\mathbf{M}'$ 。

## 解答

**(a)** 设 $A$ 为主理想整环。对循环右模 $A/(a)$，张量后左端的单射正是
$$
M'\cap aM=aM'.
$$
因此纯性推出所有这样的等式。反之，有限表示模分解为有限个自由与循环挠模的直和，故这些等式蕴含与任意有限表示右模张量保持单射；取滤过直极限便适用于任意右模。这正是 VII §2 习题 7 的判据。

**(b)** 对任意右模 $U$，$M$ 平坦使得长正合列给出
$$
\operatorname{Tor}_1^A(U,M/M')=
\ker(U\otimes_A M'\to U\otimes_A M).
$$
故 $\alpha$ 等价于 $\beta$。取 $U=A/\mathfrak a$ 得 $\alpha\Rightarrow\gamma$，这里在非交换情形平坦判据所需的是所有右理想 $\mathfrak a$。假设这些等式，则上式给出 $\operatorname{Tor}_1^A(A/\mathfrak a,M/M')=0$ 对每个右理想成立。由平坦性的右理想判据得 $\beta$。

---
