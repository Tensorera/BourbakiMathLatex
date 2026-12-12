## 题面

**第 17 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是环 $\mathbf{Q}[\mathbf{X}]$。设 $\boldsymbol{\Omega} = (\Omega_n)_{n \in \mathbb{N}}$ 是 $\mathrm{W}(\mathrm{A})$ 中满足 $\Phi_{\mathbf{A}}(\boldsymbol{\Omega}) = (\mathbf{X}, \mathbf{X}, ..., \mathbf{X}, ...)$ 的元素。对每个元素 $a$（属于 $\mathbf{Z}_p$），令

$$
\boldsymbol {\Omega} (a) = \left(\Omega_ {n} (a)\right) _ {n \in \mathbf {N}}.
$$

**a)** 对每个 $a \in \mathbf{Z}_p$ 与每个整数 $n \in \mathbb{N}$，有 $\Omega_n(a) \in \mathbf{Z}_p$。

**b)** 对每个 $a \in \mathbf{Z}$ 与每个整数 $n \in \mathbf{N}$，有 $\Omega_n(a) \in \mathbf{Z}$，且当 $a \in \mathbf{N}$ 时，$\Omega(a)$ 是 $\mathbf{W}(\mathbf{Z})$ 中 $a$ 个都等于 $\mathbf{W}(\mathbf{Z})$ 的单位元的项之和。

**c)** 映射 $a \mapsto \Omega(a)$ 定义了一个从 $\mathbf{Z}_{p}$ 到 $\mathrm{W}(\mathbf{Z}_{p})$ 的同态，当把 $\mathbf{Z}_{p}$ 与 $\mathrm{W}(\mathbf{F}_{p})$ 等同看待时（$\S$ 1, 第 7 目，例 3），该同态与习题 15 中定义的同态 $s_{\mathbf{F}_{p}}$ 相重合。

## 解答

**a)** 鬼多项式递推给 $\Omega_0(X)=X$，且
$$
\Omega_n(X)=\frac{X-\sum_{i<n}p^i\Omega_i(X)^{p^{n-i}}}{p^n},
$$
所以这些是有理多项式并在 $\mathbf Q_p$ 上连续。对整数 $a$，$a\,1$ 在 $W(\mathbf Z)$ 的鬼分量全为 $a$。嵌入 $W(\mathbf Q)$ 后，由鬼映射的单射性，坐标正是 $\Omega_n(a)$，从而它们为整数。现用 $\mathbf Z$ 在 $\mathbf Z_p$ 中的稠密性及 $\mathbf Z_p$ 在 $\mathbf Q_p$ 中闭，得任意 $a\in\mathbf Z_p$ 时坐标都在 $\mathbf Z_p$ 中。

**b)** 上述整数论证已给所求；$a\ge0$ 时 $a1$ 依定义是 $a$ 个单位元之和。

**c)** 鬼像是对角映射 $a\mapsto(a,a,\ldots)$，故由单射性得环同态。对 $W(\mathbf F_p)=\mathbf Z_p$，内层 $F$ 逐坐标为 $p$ 次幂，等于恒等。习题 15 的外层鬼刻画即要求所有鬼分量都等于 $a$，因此两映射相同。

---
