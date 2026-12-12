## 题面

设 $(\mathrm{T}_{\iota})_{\iota \in \mathrm{I}}$ 为任意一族紧空间；对每个 $\iota \in \mathrm{I}$，设 $\mu_{\iota}$ 为 $\mathrm{T}_{\iota}$ 上总质量等于 1 的正测度，且设 $\mu$ 为乘积测度 $\bigotimes_{\iota \in \mathrm{I}} \mu_{\iota}$（在 $\mathrm{T} = \prod_{\iota \in \mathrm{I}} \mathrm{T}_{\iota}$ 上）。对每个 $\iota \in \mathrm{I}$，设 $f_{\iota}$ 为函数 $\geqslant 0$（定义在 $\mathrm{T}_{\iota}$ 上），$\mu_{\iota}$ -可积且满足 $\int f_{\iota} d\mu_{\iota} \leqslant 1$；令 $\mu_{\iota}' = f_{\iota} \cdot \mu_{\iota}$ 且 $\mu' = \bigotimes_{\iota \in \mathrm{I}} \mu_{\iota}'$（Ch. III, §4, 习题 6）。假设 $\mu' \neq 0$。

**a)** 对每个有限子集 $J$（含于 $I$），令 $T_J = \prod_{\iota \in J} T_\iota$，$\mu_J = \bigotimes_{\iota \in J} \mu_\iota$，$\mu_J' = \bigotimes_{\iota \in J} \mu_\iota'$，

$f_{\mathrm{J}}(t) = \prod_{\iota \in \mathbb{J}}f_{\iota}(\mathrm{pr}_{\iota}t), g_{\mathrm{J}} = \sqrt{f_{\mathrm{J}}}, \mu_{\mathrm{J}}^{\prime \prime} = \sqrt{\mu_{\mathrm{J}}\mu_{\mathrm{J}}^{\prime}}$（§5, No. 9），且 $\rho (\mu_{\mathrm{J}},\mu_{\mathrm{J}}^{\prime}) = \mu_{\mathrm{J}}^{\prime \prime}(\mathrm{T}_{\mathrm{J}}) =$

$\int g_{\mathrm{J}}d\mu_{\mathrm{J}}$。证明：为使诸函数 $g_{\mathrm{J}}$ 关于 I 的有限子集所成的有向有序集均方收敛于 $\mathcal{L}^2 (\mathrm{T},\mu)$ 中的一个函数，必须且只需数 $\rho (\mu_{\iota},\mu_{\iota}^{\prime})$ 的乘积在 $\mathbf{R}_{+}^{*}$ 中收敛，即 $>0$。（对满足 $\mathrm{J}\subset \mathrm{L}$ 的两个有限子集 J, L，估计范数 $\mathrm{N}_2(g_{\mathrm{J}} - g_{\mathrm{L}})$（借助于诸 $\rho (\mu_{\iota},\mu_{\iota}^{\prime})$）。）由此推出：诸函数 $f_{\mathrm{J}}$ 此时平均收敛于一个函数 $f\geqslant 0$，它满足 $\mu^{\prime} = f\cdot \mu$。

**b)** 证明：若乘积 $\prod_{\iota \in I} \rho(\mu_{\iota}, \mu_{\iota}')$ 为零，则测度 $\mu$ 与 $\mu'$ 互

奇异（考察集 $\mathrm{A_J}$（$t\in \mathrm{T}$ 中使 $g_{\mathrm{J}}(t) > 1$ 的点所成之集），并估计测度 $\mu (\mathrm{A_J})$ 与 $\mu '(T - A_J)$）。

## 解答

设 $a_i=\int f_i\,d\mu_i$、$r_i=\int\sqrt{f_i}\,d\mu_i$，并对任意指标子集将有限子乘积的下确界记为 $a_J,r_J$。Cauchy–Schwarz 给出 $0\le r_i\le\sqrt{a_i}\le1$。假设 $\mu'\ne0$ 即 $a_I>0$。

**a)** 当 $J\subset L$ 有限时，独立性给出
\[
\|g_J-g_L\|_2^2
=a_J(1+a_{L\setminus J}-2r_{L\setminus J}).
\]
若 $r_I>0$，对充分大的 $J$ 有 $r_{L\setminus J}\ge r_I/r_J$ 一致趋于 1，故上式至多 $2(1-r_I/r_J)$，趋零。对任意两个充分大的有限集可同其有限并比较，所以是 Cauchy 网。若 $r_I=0$，则对每个有限 $J$ 存在有限 $L\supset J$ 使 $r_{L\setminus J}<1/4$，上式至少 $a_I/2$，故不能 Cauchy。完备性给出所述等价。若 $g_J\to g$，则 $g\ge0$ 几乎处处，且
\[
\|f_J-g^2\|_1\le(\|g_J\|_2+\|g\|_2)\|g_J-g\|_2\longrightarrow0.
\]
取 $f=g^2$。对任一有限坐标连续测试函数 $\varphi$，若其坐标都在 $J$ 中，则 $\int\varphi f_J\,d\mu$ 与 $\mu'(\varphi)$ 的关系为 $\mu'(\varphi)=a_{I\setminus J}\int\varphi f_J\,d\mu$。因 $a_{I\setminus J}=a_I/a_J\to1$，极限给出 $f\mu=\mu'$，借有限坐标连续函数的一致稠密性可推广到任意测试函数。

**b)** 取 $A_J=\{g_J>1\}$。有 $\mu(A_J)\le\int g_J\,d\mu=r_J$，而在补集 $g_J^2\le g_J$，故
\[
\mu'(T\setminus A_J)=a_{I\setminus J}\int_{T\setminus A_J}f_J\,d\mu\le r_J.
\]
当 $r_I=0$，选 $J_n$ 使 $r_{J_n}<2^{-n}$。由可数次可加性，$\mu(\limsup_n A_{J_n})=0$，且 $\mu'$ 几乎每点最终属于 $A_{J_n}$。因此 $\mu'$ 集中于一个 $\mu$ 零集，给出互奇异。

---
