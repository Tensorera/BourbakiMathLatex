## 题面

**第 30 题**

设 $p$ 是素数。设 A 是一个滤环，$(\mathbf{J}_r)_{r \in \mathbf{Z}}$ 是它的滤链。我们假设 $\mathbf{J}_0 = \mathbf{A}$ 且 $p, 1_{\mathbf{A}} \in \mathbf{J}_1$。设 $\boldsymbol{a}$ 与 $\boldsymbol{b}$ 是 $\mathbf{A}^{\mathbf{J}}$ 的元素，$r \in \mathbf{N}$。

**a)** 若有 $a_d \equiv b_d \mod J_r$（对每个 $d \in \mathbf{J}_n$），则有 $\Phi_n(\boldsymbol{a}) \equiv \Phi_n(\boldsymbol{b}) \mod J_{r+k}$，其中 $k = w_p(n)$。

**b)** 假设对每个整数 $m \geqslant 1$ 与每个 $x \in \mathbf{A}$，关系 $p, x \in J_{m+1}$ 蕴含 $x \in J_m$。若有 $\Phi_d(\boldsymbol{a}) \equiv \Phi_d(\boldsymbol{b}) \mod J_{r+w_p(d)}$（对所有 $d \in J_n$），则 $a_d \equiv b_d \mod J_r$（对每个 $d \in J_n$）。

## 解答

题中的 $p,1_A$ 及 $p,x$ 分别指 $p\cdot1_A$ 及 $p\cdot x$。a) 需 $r\ge1$。若容许 $r=0$，取 $A=\mathbf Z_{(p)},J_s=p^sA$（$s\le0$ 时为 $A$）、$n=p$、$a_1=1$ 而其余坐标和 $b$ 全零，鬼分量差为 $1$，不在 $J_1$。

**a)** 若 $x-y\in J_s$ 且 $s\ge1$，二项式展开说明 $x^p-y^p\in J_{s+1}$：中间二项式系数被 $p$ 整除，最后一项在 $J_{ps}\subseteq J_{s+1}$。普通整数幂也至少保持同余。因此对 $d\mid n$，$a_d^{n/d}-b_d^{n/d}$ 属于 $J_{r+w_p(n/d)}$。再乘因子 $d$ 使指数增加至少 $w_p(d)$，故每一项都在 $J_{r+w_p(n)}$，和也在。

**b)** $r=0$ 的结论平凡，故设 $r\ge1$。对 $d$ 从小到大归纳，已知所有真因子的坐标差在 $J_r$，则 a) 的逐项论证将它们的贡献放在 $J_{r+w_p(d)}$。由假设得到 $d(a_d-b_d)\in J_{r+w_p(d)}$。写 $d=p^w u$，$(p,u)=1$；按题设反复约去 $p$ 得 $u(a_d-b_d)\in J_r$。又 $p^r A\subseteq J_r$，用 $u,p^r$ 的 Bézout 等式得到 $a_d-b_d\in J_r$，完成归纳。

---
