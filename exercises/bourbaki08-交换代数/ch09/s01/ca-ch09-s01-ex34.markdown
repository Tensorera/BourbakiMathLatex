## 题面

**第 34 题**

设 $\mathbf{R} = \mathbf{Z}[\mathbf{X},\mathbf{Y}]$ 是 $\mathbf{Z}$ -代数，即由两个未定元族 $\mathbf{X} = (\mathbf{X}_n)_{n\in \mathbf{J}}$ 与 $\mathbf{Y} = (\mathbf{Y}_n)_{n\in \mathbf{J}}$ 的多项式所构成的代数。对每个素数 $p$，设 $\sigma_p$ 是 $\mathbf{R}$ 的自同态，由 $\sigma_p(\mathbf{X}_n) = \mathbf{X}_n^p$ 与 $\sigma_p(\mathbf{Y}_n) = \mathbf{Y}_n^p$（对每个 $n\in \mathbf{J}$）定义；于是有 $\sigma_p(a)\equiv a^p\bmod .p\mathbf{R}$（对每个 $a\in \mathbf{R}$）。此外，$\mathbf{R}$ 无 $\mathbf{Z}$ -挠。

**a)** 在 $\mathbf{R}^{\mathbf{J}}$ 中存在元素 $\mathbf{S} = (\mathrm{S}_n)_{n\in \mathbf{J}}$、$\mathbf{P} = (\mathrm{P}_n)_{n\in \mathbf{J}}$、$\mathbf{I} = (\mathrm{I}_n)_{n\in \mathbf{J}}$，以及对每个 $q\in \mathbf{J}$，$\mathbf{F}_q = (\mathrm{F}_{q,n})_{n\in \mathbf{J}}$ 与 $\mathbf{V}_q = (\mathrm{V}_{q,n})_{n\in \mathbf{J}}$，它们分别由下列等式刻画

$$
\Phi (\mathbf {S}) = \Phi (\mathbf {X}) + \Phi (\mathbf {Y}),
$$

$$
\Phi (\mathbf {P}) = \Phi (\mathbf {X}). \Phi (\mathbf {Y}),
$$

$$
\Phi (\mathbf {I}) = - \Phi (\mathbf {X}),
$$

$$
\Phi (\mathbf {F} _ {q}) = f _ {q} \big (\Phi (\mathbf {X}) \big),
$$

$$
\Phi (\mathbf {V} _ {q}) = v _ {q} \bigl (\Phi (\mathbf {X}) \bigr).
$$

（把 R 嵌入 Q ⊗ R，则用习题 33 的记号，有

$$
\mathrm{S} _ {n} (\mathbf {X}, \mathbf {Y}) = \Psi_ {n} (\Phi (\mathbf {X}) + \Phi (\mathbf {Y})), \quad \mathrm{P} _ {n} (\mathbf {X}, \mathbf {Y}) = \Psi_ {n} (\Phi (\mathbf {X}). \Phi (\mathbf {Y})), \quad \mathrm{I} _ {n} (\mathbf {X}) = \Psi_ {n} (- \Phi (\mathbf {X})),
$$

$$
\mathrm{F} _ {q, n} (\mathbf {X}) = \Psi_ {n} \left(f _ {q} (\Phi (\mathbf {X}))\right), \quad \text { and } \quad \mathrm{V} _ {q, n} (\mathbf {X}) = \Psi_ {n} \left(v _ {q} (\Phi (\mathbf {X}))\right).
$$

**b)** 对每个 $n \in \mathbf{J}$，我们赋予 $\mathrm{X}_{n}$ 与 $\mathrm{Y}_{n}$ 权 $n$。则 $\mathrm{S}_{n}$、$\mathrm{P}_{n}$ 与 $\mathrm{I}_{n}$ 只依赖于族 $(\mathrm{X}_{d})_{d \in \mathbf{J}_{n}}$ 与 $(\mathrm{Y}_{d})_{d \in \mathbf{J}_{n}}$。此外：

α) $S_{n}$ 是权 n 的等权多项式。

β) $P_{n}$ 是权 2n 的等权多项式，且对族 $(\mathrm{X}_{d})_{d\in\mathbf{J}_{n}}$ 与 $(\mathrm{Y}_{d})_{d\in\mathbf{J}_{n}}$ 的每一个而言都是权 n 的等权多项式。γ) $I_{n}$ 是权 n 的等权多项式。

**c)** $F_{q,n}$ 是权 qn 的等权多项式，且只依赖于族 $(X_{d})_{d\in\mathbf{J}_{qn}}$。

**d)** 我们有 $\mathrm{V}_{q,n}(\mathbf{X}) = \mathrm{X}_{n/q}$，这里约定 $X_{n/q} = 0$（若 n/q $\notin J$）。（只需验证：按 $V_{q}$ 的这个定义，有 $v_{q}(\Phi(\mathbf{X})) = \Phi(\mathbf{V}_{q}(\mathbf{X}))$。）

## 解答

**a)** 给定的 $\sigma_p$ 在 $R$ 模 $p$ 时确是 Frobenius。习题 32(b) 因而表明鬼像在加、减、乘、$f_q,v_q$ 下封闭，题列各向量都存在。$R$ 无整数挠，由习题 33(d) 鬼映射单射，故各向量唯一。嵌入有理化后，用习题 33(c) 的逆逐坐标计算，便得到题列所有 $\Psi_n$ 式。

**b)** 递推的第 $n$ 鬼方程通过减去真因子 $d\mid n$ 的已知项，再除以 $n$ 解出该坐标。加法及取负的左端是权 $n$，归纳中每个真因子项同权（其坐标要取 $n/d$ 次幂）；乘法的左端是对两组各权 $n$，真因子的幂同样保持双权，故总权 $2n$。这些递推只用 $n$ 的因子指标。

**c)** 同样递推，$F_{q,n}$ 的鬼方程左侧为 $\Phi_{qn}(X)$，权 $qn$。每个低项 $F_{q,d}^{n/d}$ 也有此权，且其变量指标整除 $qd$，从而整除 $qn$。得到权和变量限制。

**d)** 若 $q\nmid n$，移后的所有因子坐标均为零，鬼分量为零。若 $n=qj$，则置 $d=qe$ 得
$$
\sum_{d\mid n}d\,X_{d/q}^{\,n/d}
=q\sum_{e\mid j}e\,X_e^{j/e}=q\Phi_j(X).
$$
这正是 $v_q$ 在鬼层的定义，唯一性给 $V_{q,n}=X_{n/q}$。

---
