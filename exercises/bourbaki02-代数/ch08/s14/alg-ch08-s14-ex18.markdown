## 题面

设 $\mathrm{K}$ 是一个交换域，$\mathbf{Z}$ 是 $\mathrm{K}$ 的一个次数为 $n \geqslant 3$ 的循环扩张（V, §11, No. 6, 第 85 页），$\sigma$ 是 $\mathbf{Z}$ 在 $\mathbf{K}$ 上的伽罗瓦群的一个生成元。用 A 表示环 $\mathbf{M}_2(\mathbf{Z})$，用 B 表示 A 的由诸矩阵 $\left( \begin{array}{cc}z & 0\\ 0 & \sigma (z) \end{array} \right)$（$z\in \mathbf{Z}$）组成的子环。a) 保留习题 17 的记号。证明存在 A 的自同构的一个伽罗瓦群 $\mathbf{G}$，使得 $\mathrm{A}^{\mathrm{G}} = \mathrm{K}$、$(\mathrm{G}:\mathrm{G}_0) = n$ 且 $\mathrm{U}_0(\mathrm{G}) = \mathrm{A}$。

b) 证明 B 是 A 的一个单子环，但它在 A 中的交换子 $B_{0}^{\prime}$ 同构于 $Z \times Z$。

c) 设 H 是 A 的固定 B 的自同构群。证明 $A^{H}$ 等于 $B_{0}^{\prime}$。构造一个从 B 到 Z 的同构，它固定 K 但不能扩张为 A 的一个自同构（参见习题 17, b)）。

d) 证明 A 的子环 B 是弱伽罗瓦的但不是伽罗瓦的（习题 16；描述 B 在 $\Omega$ 中的交换子）。

## 解答

**(a)** 将 $\sigma$ 逐矩阵项作用记为 $\widehat\sigma$。令 $G$ 为 $\operatorname{Inn}(A)$ 与 $\widehat\sigma$ 生成的群。内自同构群正规，且 $\widehat\sigma^i$ 若为内的，则它在中心的作用 $\sigma^i$ 必为恒等，故 $G/G_0$ 循环而阶为 $n$。单位生成矩阵环的加法群（第 16 题），所以 $U_0(G)=A$，是有限维单 $Z$ 代数，且其每个单位的共轭都已在 $G_0$。因此 $G$ 伽罗瓦。由全体内自同构固定的元素是中心（同样因为单位加法生成），再取 $\widehat\sigma$ 的不变量，得 $A^G=Z^\sigma=K$。

**(b)** 映射 $z\mapsto\operatorname{diag}(z,\sigma(z))$ 给出 $Z\simeq B$，故 $B$ 单。一个矩阵与所有这些对角矩阵交换时，其每个非对角项都被所有 $z-\sigma(z)$ 消灭。选一个不被 $\sigma$ 固定的 $z$，迫使非对角项为零。故交换子为所有对角矩阵，等于 $Z\times Z$。

**(c)** 任意固定 $B$ 的自同构固定 $K$，故在中心上的限制 $\tau$ 属于 $\langle\sigma\rangle$。除去逐项作用的 $\tau$ 后，由 Skolem–Noether 剩下内自同构，所以该自同构形如 $a\mapsto P\,\tau(a)\,P^{-1}$。固定 $B$ 等价于
$$
P\operatorname{diag}(\tau(z),\tau\sigma(z))
=\operatorname{diag}(z,\sigma(z))P
\quad\text{对所有 }z\in Z.
$$
若 $P$ 的任一对角项非零，则 $\tau=\mathrm{id}$，上式又迫使非对角项为零。若 $P$ 的两个对角项都为零，其可逆性迫使两个非对角项都非零；相应两条等式分别给出 $\tau=\sigma^{-1}$ 和 $\tau=\sigma$，与 $n\ge3$ 矛盾。因此 $H$ 恰是可逆对角矩阵实施的内自同构群。其固定环就是对角矩阵环，因为任选 $\lambda\in Z^\times$ 且 $\lambda\ne1$，与 $\operatorname{diag}(\lambda,1)$ 交换已迫使非对角项为零。故 $A^H=B_0'$。

同构 $\operatorname{diag}(z,\sigma(z))\mapsto z I_2$ 固定 $K$，但不能延拓，因为它把某个非中央元素送到中央元，而环自同构保持中心。

**(d)** 将 $V$ 视为 $Z^2$，其加法算子的 $(i,j)$ 块是 $Z\to Z$ 的加法映射 $Q_{ij}$。与 $B$ 交换恰要求
$$
Q_{ij}(\sigma^{j-1}(z)x)=\sigma^{i-1}(z)Q_{ij}(x).
$$
取 $x=1$ 即得 $Q_{ij}(x)=c_{ij}\sigma^{i-j}(x)$，且这些映射都满足等式。所以 $B'$ 是形如
$$
\begin{pmatrix}
L_a & L_b\sigma^{-1}\\
L_c\sigma & L_d
\end{pmatrix},
\qquad a,b,c,d\in Z,
$$
的加法算子环，其中 $L_a$ 表示乘以 $a$。每个单块算子半线性，故 $B$ 弱伽罗瓦。由于 $\mathrm{id},\sigma,\sigma^{-1}$ 两两不同，半线性双射的所有非零块必须有相同的伴随自同构。若为 $\sigma$ 或 $\sigma^{-1}$，只能有一个非对角块，不可能双射。于是所有半线性双射都为对角的，而它们不能生成非零的非对角块。因此 $B$ 不是伽罗瓦的。

---
