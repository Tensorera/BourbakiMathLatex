## 题面

设 n 是自然数。令拓扑群 $\mathrm{SO}(n+1,\mathbf{R})$ 作用于 $S_{n}$，即 $R^{n+1}$ 的球面。

**a)** 证明向量 $e_{n+1}$ 的固定子可识别为拓扑群 $\mathrm{SO}(n,\mathbf{R})$。

**b)** 设 $f \colon \mathbf{I} \to \mathbf{S}_n$ 是连续映射。假设 $f(t) \neq (0, \ldots, 0, 1)$ 对所有 $t \in \mathbf{I} .$ 都成立。证明，存在连续映射 $g \colon \mathbf{I} \to \mathrm{SO}(n + 1, \mathbf{R})$，使得 $f(t) = g(t) \cdot \mathbf{e}_{n+1}$ 对所有 $t \in \mathbf{I}$。

**c)** 若 $n \geqslant 3$，证明 $\mathrm{SO}(n, \mathbf{R})$ 到 $\mathrm{SO}(n+1, \mathbf{R})$ 的包含映射在庞加莱群之间诱导同构。

## 解答

**a)** 固定 $e=e_{n+1}$ 的正交变换保持 $e^\perp$，在直和 $\mathbb R e\oplus e^\perp$ 上的行列式等于在 $e^\perp$ 上的行列式。限制及按恒等扩张互逆连续，故稳定子为 $SO(n)$。

**b)** 对单位向量 $u\ne e$，令 $R(u)$ 为关于法向量 $e-u$ 的超平面反射，即
$$
R(u)z=z-2\,\frac{\langle z,e-u\rangle}{\|e-u\|^2}(e-u).
$$
它把 $e$ 送到 $u$。若 $n\ge1$，固定一个保持 $e$ 的反射 $J$，则 $R(u)J$ 行列式为一，且连续地给出球面去掉 $e$ 上的局部截面。取 $g(t)=R(f(t))J$ 即可。若把 $0$ 算作自然数，则对 $n=0$ 题面 **b)** 不成立，因为 $SO(1)$ 平凡，不能把 $e_1=1$ 送到 $-1\in S^0$。

**c)** 由转动这些局部截面，$SO(n+1)\to S^n,\ g\mapsto ge$ 是以 $SO(n)$ 为纤维的局部平凡主丛。其同伦长正合列给
$$
\pi_2(S^n)\longrightarrow\pi_1(SO(n))\longrightarrow
\pi_1(SO(n+1))\longrightarrow\pi_1(S^n).
$$
对 $n\ge3$ 两端都为零（球面 $(n-1)$ 连通），中间箭头即包含所诱导的同构。

---
