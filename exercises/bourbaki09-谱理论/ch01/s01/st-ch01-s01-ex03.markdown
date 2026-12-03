## 题面

**a)** 设 H 为具有可数正交基 $(e_{0}, e_{1}, e_{2}, \ldots)$ 的 Hilbert 空间，A = L(H)。设 $u \in \mathcal{L}(H)$ 满足：对每个 i 有 $u(e_{i}) = e_{i+1}$ 。设 $u' \in \mathcal{L}(H)$ 满足：$u'(e_{i}) = e_{i-1}$ 对 $i \geqslant 1$ 成立，且 $u'(e_{0}) = 0$ 。我们有 $u'u = 1$ ，但 $uu'(e_{0}) = 0$ ，于是 $\mathrm{Sp}_{\mathrm{A}}(u'u) \neq \mathrm{Sp}_{\mathrm{A}}(uu')$ 。

**b)** 设 A 为交换域上的幺 Noether 代数。若 $x, y \in A$ ，则有 $\mathrm{Sp}_{\mathrm{A}}(xy) = \mathrm{Sp}_{\mathrm{A}}(yx)$ （利用 A，VIII，第 37 页，习题 6）。

## 解答

a) $u'u=1$，而 $uu'=1-P_{\mathbb K e_0}$。后一个投影既有核又有非零像，故两谱分别为 $\{1\}$ 和 $\{0,1\}$。

b) 对任意 $\lambda\ne0$，由 $(1-ab)^{-1}$ 存在时 $(1-ba)^{-1}=1+b(1-ab)^{-1}a$（直接乘开）得 $\lambda-xy$ 与 $\lambda-yx$ 同时可逆。零点处，用 Noether 环单侧正则模的 Hopf 性：其任意满射自同态可逆，因为核的递增链稳定，而满射使一个非零首核会令该链严格增长。因而 $ab=1$ 时，左乘 $a$ 是右正则模的满射，故单射，从 $a(ba-1)=0$ 得 $ba=1$（只有左 Noether 条件时同理用右乘）。所以若 $xy$ 可逆，$x$ 有右逆即双侧逆，$y$ 也可逆，$yx$ 可逆。逆向交换 $x,y$。

---
