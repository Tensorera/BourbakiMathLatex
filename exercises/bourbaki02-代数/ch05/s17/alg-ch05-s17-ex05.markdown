## 题面

设 K 是一个域，p 是它的特征指数。对每个与 p 互素的整数 n > 0 ，用 $\varphi_{\mathrm{K}}(n)$ 表示 $\mathrm{R}_{n}(\mathrm{K}) = \mathrm{K}(\mu_{n})$ 在 K 上的次数，其中 $\mu_{n}$ 表示 K 的一个代数闭包中 n 次单位根所成的群。例如 $\varphi_{\mathrm{Q}}(n) = \varphi(n)$ （V，第 84 页，定理 2）；若 K 是含 q 个元素的有限域，则 $\varphi_{\mathrm{K}}(n)$ 是 q 的剩余类在 $(\mathbf{Z}/n\mathbf{Z})^{*}$ 中的阶（V，第 97 页，推论）；若 K 是代数闭的，则对所有 n 有 $\varphi_{\mathrm{K}}(n) = 1$ 。

a) 设 E 是素域 $K_{0}$ 在 K 中的相对代数闭包。证明 $\varphi_{\mathrm{K}}(n) = \varphi_{\mathrm{E}}(n)$ 。

b) 假设 K 是 $K_{0}$ 的有限生成扩张。设 m 是整数 \textgreater0 ；则存在整数 N \textgreater0 ，它被每个满足 $\varphi_{\mathrm{K}}(n) \leqslant m$ 的 n 整除。

c) 设 $s$ 是 $\mathrm{GL}_m(\mathbf{K})$ 的一个有限阶元素。证明 $s^N$ 的阶是 $p$ 的一个幂。（我们有 $s = tu = ut$ ，其中 $u$ 的阶是 $p$ 的幂，而 $t$ 的阶 $n$ 与 $p$ 互素。元素 $t$ 是可分多项式 $\mathbf{X}^n - 1$ 的根，同时也是其特征多项式的根；由此推出子代数 $\mathbf{A}$ —— $\mathbf{M}_m(\mathbf{K})$ 的、由 $t$ 生成的 —— 是平展的，次数 $\leqslant m$ ，同构于一些扩张 $\mathbf{R}_d(\mathbf{K})$ 的积，其中 $d$ 遍历 $n$ 的某些因子，包括 $n$ 本身。因此 $\varphi_{\mathbf{K}}(n) \leqslant m$ ；利用 $b$ ）。）

## 解答

**a)** $E$ 在 $K$ 中相对代数封闭。$E(\mu_n)/E$ 有限可分。若 $f\in E[T]$ 是一个可分不可约多项式，则它在 $K[T]$ 中任一首一因子的系数是根的对称多项式，因而在 $E$ 上代数。若这些系数在 $K$ 中，就已经在 $E$ 中，故 $f$ 保持不可约。应用于 $E(\mu_n)/E$ 的一个本原元，得到 $\varphi_K(n)=\varphi_E(n)$。

**b)** 取 $K/K_0$ 的超越基 $T$，则 $K/K_0(T)$ 有限。因为 $E/K_0$ 代数，而 $T$ 在 $E$ 上仍代数无关，有 $[E(T):K_0(T)]=[E:K_0]$，所以 $E/K_0$ 有限。若特征为素数 $p$，则 $E=\mathbb F_q$。当 $\varphi_E(n)=d\le m$ 时，$q^d\equiv1\bmod n$，故可以取 $N=\operatorname{lcm}_{1\le d\le m}(q^d-1)$。

特征零时，$K_0=\mathbb Q$，且
$$
\varphi(n)\le [E(\mu_n):\mathbb Q]=[E:\mathbb Q]\varphi_E(n)\le [E:\mathbb Q]m.
$$
只存在有限多个这样的 $n$：由 $\varphi(n)=\prod_{\ell^a\parallel n}\ell^{a-1}(\ell-1)$，每个素因子及其指数都受到此固定上界的限制。取这些 $n$ 的最小公倍数为 $N$。

**c)** 在循环群 $\langle s\rangle$ 中分解 $s=tu=ut$，$u$ 的阶是 $p$ 的幂，$t$ 的阶与 $p$ 互素（特征零时 $p=1$，取 $u=1$）。$t$ 的极小多项式整除可分的 $T^{\operatorname{ord}(t)}-1$，次数至多为 $m$。在代数闭包中 $t$ 可对角化。每个特征值 $\lambda$ 为某阶 $d_\lambda$ 的单位根，且 $K(\lambda)=K(\mu_{d_\lambda})$，故 $\varphi_K(d_\lambda)\le m$。由 b)，每个 $d_\lambda$ 都整除 $N$，因此 $t^N=1$，$s^N=u^N$ 的阶为 $p$ 的幂。

题面提示中“某个特征值的阶等于 $t$ 的阶”以及由此推出的 $\varphi_K(\operatorname{ord}(t))\le m$ 一般不成立。例如，在 $\mathbb Q$ 上取三次及五次本原单位根的极小多项式的两个伴随矩阵作对角块，矩阵大小为 $6$、阶为 $15$，而 $\varphi(15)=8$。上面的论证只需每个特征值的阶分别整除 $N$。

---
