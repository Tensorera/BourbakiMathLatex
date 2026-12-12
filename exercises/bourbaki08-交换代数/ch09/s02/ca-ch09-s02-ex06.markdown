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

**a)** 习题 5 的唯一映射 $\varphi_n$ 在投影下相容。取极限得 $\varphi$，其唯一性与乘法性均可在各商检验。若 $A$ 的特征为 $p$，$p^n$ 次幂保持加法，$R$ 中取 $p^n$ 次根也保持加法，故第 5 题的公式在这一情形还给出加法性。

**b)** 记 $\Phi_n$ 为第 $n$ 个幽灵分量同态。若两 Witt 向量在 $W_{n+1}(A/J_0)$ 中相同，则第 $i$ 项 $p^i X_i^{p^{n-i}}$ 的差在 $J_n$，这是习题 2 的估计。故 $\pi_n\Phi_n$ 通过 $W_{n+1}(A/J_0)$ 因子化。逐坐标取代表元表明该投影满射，因而所诱导的 $v_n$ 唯一。

**c)** 在特征 $p$ 的完美环上 $F^{-n}$ 逐坐标取 $p^n$ 次根。所以
$$
u_n((a_i)_{0\le i\le n})
=\sum_{i=0}^n p^i\varphi_n(a_i^{p^{-i}}).
$$
事实上 $\varphi_n(a_i^{p^{-i}})$ 可由第 5 题直接计算；也可取 $\overline\varphi(a_i^{p^{-n}})$ 的代表元的 $p^{n-i}$ 次幂来计算，因两种所得值模 $J_{n-i}$ 相同，乘以 $p^i$ 后在 $A/J_n$ 中相同。各 $\varphi_n$ 相容，且 $p^{n+1}A\subset J_n$，故此公式在投影下相容。

**d)** 取逆极限得 $u$。任何给定剩余同态的环同态都满足 $u\circ\tau=\varphi$，因为 Teichmüller 映射与取 $p$ 次幂交换。又它把 $p^{n+1}W(R)$ 送入 $J_n$，所以连续。利用
$$
(a_i)=\sum_{i\ge0}V^i\tau(a_i)=\sum_{i\ge0}p^i\tau(a_i^{p^{-i}}),
$$
便得题述公式及唯一性。

**e)** 令 $R=k$ 为完美剩余域，取 $J_n=\mathfrak m_A^{n+1}$，并取剩余同态为恒等映射。所得 $W(k)$ 的像是 $W(k)$ 模一个理想，且剩余域映射为同构，故为 Cohen 子环。反之，完美剩余域的 Cohen 环是 $W(k)$ 模一个 $p$ 的幂理想或零理想（比较剩余域与各 $p$-进分次层，取完备化）。也可直接先对该 Cohen 环自身用 d) 才得到这个满射。其嵌入与满射的复合同样提升恒等映射，由 d) 的唯一性，像只能为 $u(W(k))$。

---
