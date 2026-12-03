## 题面

¶ 设 E 是域 A 上维数 n = 2m 为偶数的向量空间；设 Φ 与 Ψ 是 E 上的两个交错双线性型；假设 Ψ 非退化。设 u 与 v 分别是在右边与 Φ 及 Ψ 相伴的从 E 到 E\* 的线性映射；v 是从 E 到 E\* 上的同构；令 w = v⁻¹ ∘ u，于是 w 是 E 的自同态。

a) 令 $\mathbf{M}_{\mathbf{0}} = \mathbf{E}$ ，并递归地令 $\mathbf{M}_{k+1} = w(\mathbf{M}_{k})$ （对 $k > 0$ ）。证明：若 $\mathbf{M}_{k}^{\prime}$ 是 $\mathbf{M}_{k}$ 关于 $\Phi$ 的正交子空间，则 $\mathbf{M}_{k+1}$ 是 $\mathbf{M}_{k}^{\prime}$ 关于 $\Psi$ 的正交子空间。

b) 设 $n_{0}$ 是 $\mathbf{M}_{0}^{\prime}$ 的维数；令 $m_{0}=0$ ，且对 $k\geqslant1$ ，以 $m_{k}$ 表示 $\mathbf{M}_{k}\cap\mathbf{M}_{0}^{\prime}$ 的维数。证明：对 $k\geqslant1$ ，$\mathbf{M}_{k}$ 的维数是 $n-n_{0}-(m_{1}+\ldots+m_{k-1})$ ，而 $\mathbf{M}_{k}^{\prime}$ 的维数是 $n_{0}+(m_{1}+\ldots+m_{k})$ 。

c) 证明：对一切 $k \geqslant 0$ ，$\mathbf{M}_k \cap \mathbf{M}_k'$ 的维数是 $m_k + m_{k+1} + \ldots + m_{2k}$ ，而 $\mathbf{M}_k' \cap \mathbf{M}_{k+1}$ 的维数是 $m_{k+1} + m_{k+2} + \ldots + m_{2k+1}$ （应用 § 3 的习题 2 b) 来计算 $\mathbf{M}_h \cap \mathbf{M}_{2k-h}'$ 与 $\mathbf{M}_h' \cap \mathbf{M}_{2k+1-h}$ 的维数，对 $h$ 作归纳）。

d) 由 c) 推出数 $m_{k}$ 都是偶数（利用习题 2）。

e) 由 d) 得出：自同态 w 的对应于特征根 $\lambda = 0$ 且有给定次数的初等因子之个数是偶数（参见第 VII 章，§ 5，习题 20）。

## 解答

由定义 $\Psi(x,wy)=\Phi(x,y)$。因两型交错且因而反对称，也有 $\Psi(wx,y)=\Phi(x,y)$，故 $w$ 关于 $\Psi$ 自伴随。按递推应从 $k=0$ 开始，$M_k=\operatorname{im}w^k$。

**a)** $y$ 在 $M_k$ 的 $\Phi$-正交补等价于 $\Psi(w M_k,y)=0$，故 $M_k'=(M_{k+1})^{0_\Psi}$，取 $\Psi$-正交补即得所求。自伴随性又给出 $M_k'=\ker w^{k+1}$，特别 $M_0'=\ker w$。

**b)** $\dim M_1=n-n_0$。$w:M_k\to M_{k+1}$ 的核维数为 $m_k$（$k\ge1$），逐项相减给出 $\dim M_k=n-n_0-\sum_{j=1}^{k-1}m_j$；再用 $\dim M_k'=n-\dim M_{k+1}$ 得第二式。

**c)** 对 $M_k$ 限制 $w^{k+1}$，其核为 $M_k\cap M_k'$，像为 $M_{2k+1}$，所以其核维数为 $\dim M_k-\dim M_{2k+1}=\sum_{j=k}^{2k}m_j$ 对 $k\ge1$ 成立。题面定义 $m_0=0$ 时，这条式在 $k=0$ 的左边为 $n_0$，未必为零（若改定义 $m_0=n_0$ 即统一）。同样，$w^{k+1}$ 在 $M_{k+1}$ 上的核维数为 $\dim M_{k+1}-\dim M_{2k+2}=\sum_{j=k+1}^{2k+1}m_j$，对 $k\ge0$ 均成立。

**d)** 由习题 2，$n-n_0=\operatorname{rank}\Phi$ 偶，故 $n_0$ 偶。限制 $\Phi$ 到 $M_k$，其秩为 $\dim M_k-\dim(M_k\cap M_k')=n-n_0-\sum_{j=1}^{2k}m_j$（$k\ge1$）。限制 $\Psi$ 到 $M_{k+1}$，其秩为 $n-n_0-\sum_{j=1}^{2k+1}m_j$（$k\ge0$）。这些秩全为偶数，故每一个前缀和为偶数，取差得每个 $m_j$ 偶。

**e)** 在零准素分量上，每个大小为 $h$ 的 Jordan 块对 $\dim(\operatorname{im}w^k\cap\ker w)$ 的贡献，当且仅当 $h\ge k+1$ 时为 $1$。其余准素分量不贡献。因此大小恰为 $h$ 的块数是连续两个这样维数之差（$k=0$ 时维数为 $n_0$）。由 d)，此数为偶数。

---
