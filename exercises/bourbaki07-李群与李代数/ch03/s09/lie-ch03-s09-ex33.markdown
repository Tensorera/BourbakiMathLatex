## 题面

**第 33 题** ¶

设 $\Gamma$ 是一个群。证明下列条件等价：(a) $\Gamma$ 是幂零、无挠且有限生成的；

**(b)** 存在一个包含 $\Gamma$ 作为离散子群的 (N) 型李群（练习 29）；

**(c)** 存在一个 (N) 型李群 G（练习 29），包含 $\Gamma$ 作为离散子群，且 $G / \Gamma$ 紧。

（$\langle b\rangle$ 与 $\langle c\rangle$ 的等价性由练习 29 得出。蕴含 $(\varepsilon)\Rightarrow \langle a\rangle$ 通过对 $\dim (\mathrm{G})$ 归纳并使用练习 29 $(c)$ 的方法得到证明。为证明 $(a)\Rightarrow (c)$，先证明该李 $\mathbf{Q}$-代数（附属于 $\Gamma$ 的饱和）是有限维的（参见第 II 章 § 6 的练习 4）；然后取该代数与 $\mathbf{R}$ 的张量积以及相应的 (N) 型群。）

## 解答

**(b) 与 (c)。** (c) 蕴含 (b)。反过来，取包含离散子群 $\Gamma$ 的最小积分子群，练习 29(d) 表明它仍是 (N) 型，而模 $\Gamma$ 紧。

**(c) 蕴含 (a)。** (N) 型群幂零且因 $(\exp x)^m=\exp(mx)$ 而无挠。由练习 29(e)，紧商中的离散子群由适配基的一组指数生成，故有限生成。

**(a) 蕴含 (c)。** 设 $\Gamma$ 由 $\gamma_1,\ldots,\gamma_r$ 生成，幂零类为 $c$。按第 II 章的包络定理，它单射到无挠可除幂零包络 $\Delta$，其中每个元素的某个正整数幂在 $\Gamma$ 内。按第 II 章 §6 练习 4，$\Delta$ 是某个幂零 $\mathbb Q$-Lie 代数 $\mathfrak d$ 的 Hausdorff 群。令 $x_i=\log\gamma_i$。由 BCH 与取根，$x_i$ 生成的有理 Lie 子代数包含 $\log\Gamma$ 与全部 $\mathfrak d$；所有长度大于 $c$ 的括号消失，故 $\mathfrak d$ 有限维。

证明 $\Gamma$ 在 $G=\exp(\mathfrak d\otimes_\mathbb Q\mathbb R)$ 中离散。设 $A_j$ 是长度 $j$ 的各个 $x_i$ 括号字的整数张成。取 $M$ 为截断 BCH 多项式各有理系数分母的公倍数。则
$$
L_0=\sum_{j=1}^c M^{1-j}A_j
$$
对 BCH 封闭：若一个次数 $k\ge2$ 的 BCH 括号项的输入属于长度 $j_1,\ldots,j_k$ 的部分，则括号落在 $A_{\sum j_i}$，总分母整除 $M^{\sum (j_i-1)+1}$，因 $k\ge2$，这整除 $M^{\sum j_i-1}$。一次项与逆元也保持 $L_0$。故 $\Gamma\subseteq\exp L_0$。$L_0$ 是由有限多个有理向量加法生成的群，在 $\mathfrak d$ 的任一有理基下坐标具有统一分母，故在实化中离散。$\Gamma$ 因而离散。它的饱和包含 $\Delta$，其对数实张成 $L(G)$，所以练习 29(c) 给出 $G/\Gamma$ 紧。

---
