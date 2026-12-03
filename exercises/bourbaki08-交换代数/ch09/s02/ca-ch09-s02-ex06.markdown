## 题面

**第 6 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 A 是环，$(\mathbf{J}_{n})_{n\in\mathbb{N}}$ 是 A 的理想的递降序列。假设 A 对滤过 $(\mathbf{J}_{n})_{n\in\mathbb{N}}$ 所定义的拓扑是分离的且完备的，且有 $pJ_{n} + J_{n}^{p} \subset J_{n+1}$（对每个整数 $n \geqslant 0$）。用 $\pi_{n}$ 表示从 A 到 $A/J_{n}$ 上的典范映射。设 R 是特征为 p 的完美环，$\overline{\varphi}$ 是从 R 到 $A/J_{0}$ 的环同态。

**a)** 存在唯一的从 R 到 A 的映射 $\varphi$，使得有 $\overline{\varphi} = \pi_0 \circ \varphi$，且 $\varphi(x^p) = \varphi(x)^p$（对每个 $x \in \mathbb{R}$）。此外，我们有 $\varphi(1) = 1$ 与 $\varphi(xy) = \varphi(x)\varphi(y)$（对 R 中的 $x$ 与 $y$）。当 A 是特征为 $p$ 的环时，$\varphi$ 是环同态。（可利用前一习题。）

**b)** 对每个 $n\in\mathbf{N}$，存在唯一的环同态 $v_{n}:W_{n+1}(A/J_{0})\to A/J_{n}$，它使下图成为交换的

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part002_309b7be5.jpg)

**c)** 置 $u_n = v_n \circ \mathbf{W}_{n+1}(\overline{\varphi}) \circ \mathbf{F}^{-n}$。于是，对每个 $n \in \mathbf{N}$，下图（其中竖直箭头表示典范投影）是交换的

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part002_feb0ecf4.jpg)

**d)** 存在唯一的环同态 u，使下图成为交换的。

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part002_890d1cac.jpg)

同态 $u$ 是连续的（当 $\mathbf{W}(\mathbf{R})$ 赋有 $p$-进拓扑时），且对每个 $\boldsymbol{a} = (a_n)_{n \in \mathbb{N}} \in \mathbf{W}(\mathbf{R})$，有 $u(\boldsymbol{a}) = \sum_{n=0}^{\infty} p^n \varphi(a_n^{p^{-n}})$。

（$u$ 的存在性由前述可得。为证明 $u$ 的唯一性、连续性及其显式表达式，利用等式 $\varphi = u \circ \tau$，其中 $\varphi$ 是 a) 中构造的从 R 到 A 的映射，而 $\tau: \mathrm{R} \to \mathrm{W(R)}$ 是 § 1, n° 5 中定义的映射。）

**e)** 给出 § 2, n° 4 定理 2 的另一个证明，它不同于正文中的证明，也不同于习题 4, c) 中的证明。

## 解答

---
