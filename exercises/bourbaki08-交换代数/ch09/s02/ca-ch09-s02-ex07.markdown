## 题面

**第 7 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

**a)** 设 R 是特征为 p 的完美环，R' 是特征为 p 的环。设 f 是从 R 到 R' 中的同态。则同态 W(f): W(R) → W(R') 是使下图成为交换的唯一同态。

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part002_f36acea2.jpg)

（利用前一习题。）

特别地，取 $f$ 为 R 上的 p 次幂映射，证明 $\mathrm{F}_{\mathrm{R}}$ 是 $\mathbf{W}(\mathbf{R})$ 的使得 $\Phi_{0} \circ \mathrm{F}_{\mathrm{R}} = f \circ \Phi_{0}$ 的唯一自同态。它由等式

$$
\mathrm{F} _ {\mathbf {R}} (\tau (x)) = \tau (x ^ {p}) \quad \text { for all } \quad x \in \mathbf {R}  .
$$

**b)** 设 A 是对 p-进拓扑分离且完备的环。假设 A 中乘以 $p.1_{A}$ 的乘法是单射，且 A/pA 是完美环。则存在唯一的 A 的自同态 $\sigma$，使得 $\sigma(x) \equiv x^{p} \mod pA$（对 $x \in A$），且第 44 页习题 14 中所述的同构 $t_{\sigma}: A \to W(A/pA)$ 的逆由

$$
(a _ {i}) _ {i \in \mathbf {N}} \mapsto \sum_ {i = 0} ^ {\infty} \varphi (a _ {i}) ^ {p ^ {- i}} p ^ {i},
$$

给出，其中 $\varphi : \mathrm{A} / p\mathrm{A} \to \mathrm{A}$ 是通过过渡到商给出 $\mathrm{A} / p\mathrm{A}$ 的恒等映射、且满足 $\varphi(x^p) = \varphi(x)^p$（对 $x \in \mathbb{R}$）的唯一映射（参见习题 6, a)）。

## 解答

**a)** 在 $A=W(R')$ 中取 $J_n=V^{n+1}W(R')$。Witt 环对该滤过分离且完备。由 $p=VF$（作为加法算子）及 $V^j(a)V^j(b)=p^jV^j(ab)$，有 $pJ_n+J_n^p\subset J_{n+1}$。所以第 6 题 d) 给出唯一提升 $f$ 的同态，$W(f)$ 本身满足要求。取 $f(x)=x^p$ 即得 $F_R=W(f)$ 的唯一性，且它是自同构。$\tau$ 与 $W(f)$ 相容给出指定的等式；该等式也借助 $p$-进 Teichmüller 展开决定 $F_R$。

**b)** 令 $R=A/pA$。第 6 题给出唯一提升恒等映射的 $u:W(R)\to A$。因两环中乘 $p$ 均单射，$u$ 在每个 $p$-进分次层都诱导 $R$ 上的恒等映射。因此它在所有有限商上是同构，且由分离完备性本身是同构。于是 $\sigma=uF_Ru^{-1}$ 存在且唯一。题引 $t_\sigma$ 通过剩余环为恒等映射，所以 $t_\sigma\circ u$ 由 a) 为恒等映射。从第 6 题 d) 得
$$
t_\sigma^{-1}((a_i))=\sum_{i\ge0}p^i\varphi(a_i^{p^{-i}}).
$$
题中的分数指数是通过剩余域中取唯一 $p^i$ 次根来读的。

---
