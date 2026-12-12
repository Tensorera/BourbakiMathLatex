## 题面

**第 11 题**

设 A 为 Krull 整环，M、N 为 A 的分式域上有限秩 n 向量空间 V 中的两个有限生成格。对 A 中每个 $c \neq 0$（设它满足 $cN \subset M$），考虑行列式理想 $\mathfrak{d}_{k}(M/cN)$（习题 10）并记：

$$
d _ {k} (\mathbf {N}, \mathbf {M}) = \operatorname{div} \left(\mathfrak {d} _ {k} (\mathbf {M} / c \mathbf {N})\right) - (n - k) \operatorname{div} (c).
$$

**(a)** 证明 $d_{k}(\mathbf{N}, \mathbf{M})$ 不依赖于使 $cN \subset M$ 的 c 的选取；$d_{k}(\mathbf{N}, \mathbf{M})$ 称为 N 关于 M 的指标为 k 的行列式因子。

**(b)** $d_{k}(\mathbf{N},\mathbf{M})\geqslant d_{k + 1}(\mathbf{N},\mathbf{M})$ 且 $d_{n}(\mathbf{N},\mathbf{M}) = 0$。证明：若记

$$
e _ {k} (\mathrm{N}, \mathrm{M}) = d _ {n - k} (\mathrm{N}, \mathrm{M}) - d _ {n - k + 1} (\mathrm{N}, \mathrm{M}),
$$

则

$$
e _ {k} (\mathbf {N}, \mathbf {M}) \leqslant e _ {k + 1} (\mathbf {N}, \mathbf {M})
$$

对 $1 \leqslant k \leqslant n$ 成立；除子 $e_k(\mathbf{N}, \mathbf{M})$ 称为 $\mathbf{N}$ 关于 $\mathbf{M}$ 的不变因子（归结为 $\mathbf{A}$ 是主理想整环的情形）。

**(c)** 证明 $d_0(\mathbf{N}, \mathbf{M}) = \chi(\mathbf{M}, \mathbf{N})$（第 5 节）。

**(d)** 若 M 是 V 中的格而 N 是 V 的秩为 q < n 的子空间 W 中的格，则 N 关于 $M \cap W$ 的不变因子称为 N 关于 M 的不变因子。说明《代数》第 VII 章 § 4 习题 8 至 10 与 14 至 16 可以怎样推广（在某些情形必要时假设 A 是整闭 Noether 整环）。

## 解答

**(a)** 指标取 $0\le k\le n$。在高度一素理想 $\mathfrak p$ 处取 $M_{\mathfrak p}$ 的基 $u_i$，使 $N_{\mathfrak p}=\bigoplus_i\pi^{a_i}A_{\mathfrak p}u_i$，其中 $a_1\le\cdots\le a_n$ 可以为负。这可先对 $cN_{\mathfrak p}\subset M_{\mathfrak p}$ 用 Smith 标准形，再减去 $v_{\mathfrak p}(c)$。$M_{\mathfrak p}/cN_{\mathfrak p}$ 的第 $k$ 行列式理想的赋值为 $\sum_{i=1}^{n-k}(a_i+v_{\mathfrak p}(c))$。所以
$$
[d_k(N,M)]_{\mathfrak p}=\sum_{i=1}^{n-k}a_i.
$$
这与 $c$ 无关。由于 $M,N$ 有限生成，可取一个共同分母使两者互相包含对方的倍数，所以这些系数只有有限多个非零。对于 $k>n$，原定义不再具有该独立性，因为所减的主除子系数仍含 $k-n$。

**(b)** 上式给出 $d_n=0$、$[e_k]_{\mathfrak p}=a_k$，故 $e_k\le e_{k+1}$ 对 $k<n$ 成立。若 $N\subseteq M$（或一般地 $N_{\mathfrak p}\subseteq M_{\mathfrak p}$ 对所有高度一 $\mathfrak p$ 成立），$a_i\ge0$，于是 $d_k\ge d_{k+1}$。对任意分式格不必有后一单调性，例如 $A=\mathbf Z,M=\mathbf Z,N=(1/2)\mathbf Z$，则 $d_0=-[(2)]<d_1=0$。

**(c)** 按第 6 段对相对不变量的定义，$\chi(M,N)$ 在 $\mathfrak p$ 处等于 $M$ 与 $N$ 的顶外幂赋值之差，即 $-\sum_i a_i$。所以题中符号反了，正确的等式是 $d_0(N,M)=\chi(N,M)=-\chi(M,N)$。例如 $N=2\mathbf Z\subset M=\mathbf Z$ 时，$d_0(N,M)=[(2)]$。

**(d)** 对任一有限生成格 $P$，在每个高度一局部环中用不变因子的赋值比较、求和或取最小值，再把得到的赋值组成除子。对 $N$ 秩较小的情形用 $M\cap KN$ 为环境格；在 Noether 情形它有限生成，且有限交与局部化交换。这给出以下具体推广。

- 《代数》习题 8。令挠模的局部秩为 $\mu_{\mathfrak p}(G)=\dim_{\kappa(\mathfrak p)}G_{\mathfrak p}/\mathfrak pG_{\mathfrak p}$，将非单位局部不变因子记为 $\alpha_1\mid\cdots\mid\alpha_r$。Smith 分解给出 $\mu_{\mathfrak p}(\lambda G)=\#\{i:\alpha_i\nmid\lambda\}$。因此使该数 $\le r-k$ 的标量在 $A_{\mathfrak p}$ 中组成 $(\alpha_k)$。子模或商模的局部生成数不能增加：对商模上推生成元即可；对子模，取它在秩 $r$ 的自由呈示模中的原像，原像仍生成于至多 $r$ 元。这给出局部不变因子的移位整除关系。反向实现可逐点作出，一个环商 $R/(\beta)$ 在 $\beta\mid\alpha$ 时既是 $R/(\alpha)$ 的商（约化），也是它的子模（乘以 $\alpha/\beta$）。
- 习题 9。以 $Q=M\cap KN$ 为局部环境格，令相对不变因子为 $\alpha_i$。用对角基，在任何分式标量 $\lambda$ 下，$(N+\lambda Q)/N$ 的局部生成数就是 $\alpha_i\nmid\lambda$ 的个数。这给出标量刻画。若秩 $q$ 的 $P\subset KN$ 关于 $M,N$ 的局部因子分别为 $\beta_j,\gamma_j$，则 $N\subset\alpha_1Q$ 及上述标量刻画给出 $\alpha_1\gamma_j\mid\beta_j$：对 $\lambda$ 满足 $\beta_j\mid\lambda$，$(P+(\lambda/\alpha_1)(N\cap KP))/P$ 是 $(P+\lambda(M\cap KP))/P$ 的子模。另一个关系 $\gamma_1\alpha_j\mid\beta_j$ 可利用如下极小性质。对秩 $j$ 的 $H\subset N$，使 $\lambda(Q\cap KH)\subseteq H$ 的理想包含于 $(\alpha_j)$：在 $KH$ 中消去前 $j-1$ 个坐标，取一个后面有单位坐标的向量，便从 $\lambda(Q\cap KH)\subseteq N$ 得到 $\alpha_j\mid\lambda$。而令 $H$ 由 $N$ 的前 $j$ 个对角生成元张成就取到等号。对 $\gamma_1^{-1}P\subset N$ 的前 $j$ 个对角生成元应用它即得另一个关系。这也给出了原题关于这些标量理想的最大公因子公式。
- 习题 10。若 $N$ 为 $M$ 的饱和子格，且 $M=N\oplus P$，则 $(P+(M_0\cap KN))/M\simeq(M_0\cap KN)/N$ 是恒成立的同构，其中 $M_0$ 是所给环境格。局部用上一条挠模子模的移位关系得相应的因子整除性。扩张不一定分裂，例如取离散赋值环、$M_0=R^2$、$N=R\pi e_1$、$P=R(e_1+\pi e_2)$，则中间商为 $R/(\pi^2)$，两端均为 $R/(\pi)$。
- 习题 14。对短正合列 $0\to H\to G\to Q\to0$，在每个局部环有 $\mu(G)\le\mu(H)+\mu(Q)$，因为可加入商模生成元的提升。用在 $\lambda H\subseteq\lambda G$，因商是 $Q$ 的商，得到 $\mu(\lambda G)\le\mu(\lambda H)+\mu(Q)$。代入习题 8 的标量刻画，就给出习题 14(b) 的移位反向整除式，其中秩和移位均取该处的局部值。
- 习题 15。局部循环商的构造可原样用在赋值环。若 $\beta_i\mid\alpha_i\mid\beta_{i+1}$，加上原题给出的关系列，记其第 $i$ 个分量为 $b_i=\prod_{j\le i}\beta_j/\prod_{j<i}\alpha_j$。其与前 $s-1$ 个对角列产生子式 $\beta_1\cdots\beta_s$（这里用分量 $b_s$）。其余 $s$ 阶子式都是这个积的倍数：若取 $b_i$ 且 $i\ge s$，用 $b_s\mid b_i$；若 $i<s$，最小对角乘积取前 $s$ 个 $\alpha_j$ 中除去 $\alpha_i$ 的各项，再用 $\beta_j\mid\alpha_j$。故所得商的确有不变因子 $\beta_i$。对于由 $q$ 个生成元控制的商，在 $\beta$ 列首补单位至长度等于 $\alpha$ 列，再按指标模 $q$ 分成 $q$ 列，每列满足上述交错条件。这样先构造到所给类型的满射及至多 $q$ 元生成的核。对有限呈示挠模用 $\operatorname{Hom}_R(-,K/R)$ 对偶（对循环因子 $R/(a)$ 自对偶，且由 $K/R$ 可除以及这些模的自由分解知对偶正合），得到所求类型的子模。局部直和因子的判据是只取给定不变因子多重集的子重集，因为两个直和因子的局部循环分解合并后必须恢复原不变因子。
- 习题 16。特征子模对各直和投影稳定，因此按循环因子拆开。若 $G=\bigoplus_i R/I_i$，且子模为 $\bigoplus_i J_i/I_i$，保持于所有端同态的充要条件是 $J_i(I_j:I_i)\subseteq J_j$ 对所有 $i,j$ 成立，这是逐一写出从第 $i$ 项到第 $j$ 项的乘法映射所得。局部按整除顺序排各 $I_i$，此条件等价于 $J_i$ 和 $I_iJ_i^{-1}$ 两列都按整除顺序排列，恢复题中的两个条件，并显示特征子模由其不变因子确定。

这些是高度一处的推广。借除子读出的各类等式与有序关系只需这些局部计算。一般 Krull 环不能据此把局部循环分解或局部构造升级为整个模的分解，例如本节习题 4(b) 的挠模在各高度一处已循环分解，但原模没有对应的全局直和分解。在 Dedekind 环中有限型挠模有有限支集，按素理想用中国剩余定理分解，因此上面的局部构造可以合并成全局构造。

---
