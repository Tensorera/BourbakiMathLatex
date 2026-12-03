## 题面

¶ 沿用习题 21 至 23 的记号。设 $\mathbf{p} = (p_i)_{1 \leqslant i \leqslant d} \in \mathcal{S}_n$；用 $\mathbf{p}$ 表示元素 $(p_1, \ldots, p_d, 0, \ldots, 0)$（$\mathcal{D}_n$ 的元素）。若 $\boldsymbol{\alpha} = (\alpha_1, \ldots, \alpha_n)$ 是 $\mathbf{N}^n$ 的满足 $\sum_i i\alpha_i = n$ 的一个元素，则用 $C_{\boldsymbol{\alpha}}$ 表示 $\mathfrak{S}_n$ 的由如下元素组成的共轭类：这些元素是一族支集两两不交的轮换的乘积，其中 $\alpha_2$ 个轮换的阶为 2，$\alpha_3$ 个轮换的阶为 3，等等。

a) 证明表示 $\rho_{\mathbf{p}}$（$\mathfrak{S}_n$ 在 A-模 $\mathrm{Aa}_{\mathbf{p}}$ 中的表示）是由 $\mathcal{P}$ 的平凡表示诱导的表示。利用习题 20 推出公式 $\chi_{\rho_{\mathbf{p}}}(\mathrm{C}_{\alpha}) = [f^{\alpha}]_{\mathbf{p}}$。

b) 对任意 $\mathbf{q} \in \mathcal{S}_n$，用 $\lambda_{\mathbf{q}}$ 表示 $\mathfrak{S}_n$ 在 A-模 $V_{\mathbf{q}}$ 中的表示。证明存在正整数 $n_{\mathbf{pq}}$，使得我们有 $\chi_{\rho_{\mathbf{p}}} = \sum_{\mathbf{q} \in \mathcal{S}_n} n_{\mathbf{pq}} \chi_{\lambda_{\mathbf{q}}}$（其中 $n_{\mathbf{pp}} > 0$）。

c) 设 $\eta_{\mathbf{p}}$ 是 $\mathfrak{S}_n$ 上的取值 $\omega_{\mathbf{p}}(f^{\alpha})$（在类 $\mathrm{C}_{\alpha}$ 的元素上）的中心函数。证明 $\eta_{\mathbf{p}}$ 是诸特征标 $\chi_{\lambda_{\mathbf{q}}}$（$\mathbf{q} \in \mathcal{S}_n$）的具有整系数的线性组合（利用习题 21, c) 与 e)）。由此推出，$\eta_{\mathbf{p}}$ 相差一个符号等于某个特征标 $\chi_{\lambda_{\mathbf{q}}}$。（利用习题 21, f) 计算 $\langle \eta_{\mathbf{p}}, \eta_{\mathbf{p}} \rangle$。）d) 推出等式 $\chi_{\lambda_{\mathbf{p}}}(\mathrm{C}_{\alpha}) = [\Delta f^{\alpha}]_{\mathbf{p}'}$（“弗罗贝尼乌斯公式”）。

d) 证明不可约表示 $\lambda_{p}$ 在表示 $\rho_{q}$ 中的重数等于 $K_{pq}$。

$f$ ) 证明 $\lambda_{\mathbf{p}}$ 的次数为 $\frac{n!}{\mathbf{p}^{\prime}!}\Delta (\mathbf{p}^{\prime})$（展开多项式 $\Delta (\mathbf{X})(\sum \mathrm{X}_i)^n$）。

## 解答

令 $z_\alpha=\prod_i i^{\alpha_i}\alpha_i!$，它是该循环类型的中心化子阶（同长轮换可以互换，各可循环平移）。

a) $Aa_{\mathbf p}$ 以左陪集代表乘 $a_{\mathbf p}$ 为基，$G$ 置换它们，故是指定诱导模。一个陪集可视为把 $\{1,\ldots,n\}$ 分成有标号、大小为 $p_i$ 的块。它在某置换下固定恰当每一轮换全放在同一块。长 $j$ 的每个轮换独立选择块，贡献 $\sum_i X_i^j$，取指数 $\mathbf p$ 的系数就得到所有固定陪集数。

b) 半单性给非负整数重数（并非每项都正）。因 $Ac_{\mathbf p}\subseteq Aa_{\mathbf p}A b_{\mathbf p}$，可直接用右乘 $b_{\mathbf p}$ 的满射 $Aa_{\mathbf p}\to Ac_{\mathbf p}$ 得 $n_{\mathbf p\mathbf p}>0$。若 $\mathbf p>\mathbf q$，习题 23(a) 给 $a_{\mathbf p}A c_{\mathbf q}=0$，而这（缩放成幂等元后）是从 $Aa_{\mathbf p}$ 到 $V_{\mathbf q}$ 的同态空间，故重数为零。

c) 习题 21(e) 应用于 $f^\alpha$ 给 $\chi_{\rho_{\mathbf p}}=\sum_{\mathbf q}K_{\mathbf q\mathbf p}\eta_{\mathbf q}$。此矩阵按分拆字典序幺三角，在整数上可逆，故每个 $\eta_{\mathbf q}$ 都是虚特征标。由 21(f) 在总次数 $n$ 中的公式，
$$
\langle\eta_{\mathbf p},\eta_{\mathbf q}\rangle
=\sum_\alpha z_\alpha^{-1}\omega_{\mathbf p}(f^\alpha)
                       \omega_{\mathbf q}(f^\alpha)
=\delta_{\mathbf p\mathbf q}.
$$
普通特征标正交，故每个 $\eta_{\mathbf p}$ 是某个不可约特征标乘 $\pm1$，且不同 $\mathbf p$ 的类型不同。

**公式及重数。** 两个表达 $\chi_{\rho_{\mathbf p}}=\sum_{\mathbf q\ge\mathbf p} K_{\mathbf q\mathbf p}\eta_{\mathbf q}=\sum_{\mathbf q\ge\mathbf p} n_{\mathbf p\mathbf q}\chi_{\lambda_{\mathbf q}}$ 均三角，首者对角为 $1$，后者正。按字典序从最大分拆向下归纳：已知更大者匹配时，取这些共同的正交补，便得 $\eta_{\mathbf p}=n_{\mathbf p\mathbf p}\chi_{\lambda_{\mathbf p}}$，范数 $1$ 使系数为 $1$。故 $\chi_{\lambda_{\mathbf p}}(C_\alpha)=[\Delta f^\alpha]_{\mathbf p'}$，且 $\lambda_{\mathbf p}$ 在 $\rho_{\mathbf q}$ 中重数为 $K_{\mathbf p\mathbf q}$。

f) 在恒等类上 $f^\alpha=(\sum X_i)^n$。展开 $\Delta$ 及多项式系数，得次数
$$
n!\det\left(\frac{1}{(p_j'-(n-i))!}\right)_{i,j=1}^n,
$$
负阶乘倒数理解为零。对每列提 $1/p_j'!$，所余为各 $p_j'$ 的 $n-i$ 次降阶乘，首项为同次幂。行改换成这些幂不改行列式，恰得 $\Delta(\mathbf p')$，即所求公式。

---
