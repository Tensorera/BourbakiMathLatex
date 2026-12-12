## 题面

**a)** 设 $\mathbf{E}$ 是一个 Banach 空间，$(x_{\alpha})_{\alpha \in \mathbf{A}}$ 是 $\mathbf{E}$ 的单位球面中的一个处处稠密集。设 $u$ 是从空间 $\ell^1 (\mathbf{A})(\mathrm{I},\mathrm{p.~4})$ 到 $\mathbf{E}$ 中的线性映射，由 $u(t) = \sum_{\alpha \in \mathbf{A}}t(\alpha)x_{\alpha}$ 定义。

对所有 $t = (t(\alpha))_{\alpha \in \mathbf{A}}$ （属于 $\ell^1 (\mathbf{A})$ ）成立。证明：$u$ 是从 $\ell^1 (\mathbf{A})$ 到 $\mathbf{E}$ 上的一个严格态射，从而 $\mathbf{E}$ 同构于 $\ell^1 (\mathbf{A})$ 的一个商空间。

**b)** 由 a) 出发，给出 $\ell^{1}(\mathbf{N})$ 的一个在 $\ell^{1}(\mathbf{N})$ 中没有拓扑补的闭子空间的例子（对 E 取 $c_{0}(\mathbf{N})$ ，并利用 IV, 第 54 页, exerc. 15, b) 与第 55 页, exerc. 18）。

## 解答

**(a)** 所定义的级数绝对收敛，因为 $\|x_\alpha\|=1$ 且 $E$ 完备；任意可和族至多可数支集，并有 $\|u(t)\|\le\|t\|_1$。给 $x\in E$，设初余项 $r_0=x$。若 $r_{k-1}\ne0$，选 $x_{\alpha_k}$ 距 $r_{k-1}/\|r_{k-1}\|$ 不超过 $1/2$，令 $c_k=\|r_{k-1}\|$、$r_k=r_{k-1}-c_kx_{\alpha_k}$。零余项时停止。则 $\|r_k\|\le2^{-k}\|x\|$，且 $\sum c_k\le2\|x\|$。合并重复指标，得 $x=u(t)$ 且 $\|t\|_1\le2\|x\|$。所以 $u$ 满射且开，给严格商映射。

**(b)** 对可分 Banach 空间 $c_0(\mathbb N)$，上问可取可数稠密单位向量族，得 $\ell^1\to c_0$ 的连续开满射。其核 $M$ 闭。如果有拓扑补，则 $c_0$ 将同构于 $\ell^1$ 的某范数闭子空间。弱序列完备性由闭子空间继承（用 Hahn–Banach 识别诱导弱拓扑），而 $\ell^1$ 由 §2 第 15 题弱序列完备。另一方面，$c_0$ 中 $s_n=\sum_{j=1}^n e_j$ 对每个 $\ell^1$ 系数都有配对极限，故弱 Cauchy，但它的逐坐标极限是常值一，不属于 $c_0$，所以无弱极限。矛盾。故 $M$ 无拓扑补。

---
