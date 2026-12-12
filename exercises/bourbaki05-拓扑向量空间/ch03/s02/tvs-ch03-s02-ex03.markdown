## 题面

设 $\mathbf{E}$ 是一个局部凸空间，$\mathbf{L}$ 是 $\mathbf{E}$ 的一个有限余维数的向量子空间，$\mathbf{S}$ 是 $\mathbf{L}$ 中一个凸的均衡的吸有界集的集合（III, 第 39 页, 习题 11）。我们将证明存在一个凸的、均衡的且吸有界集的集合 $\mathbf{S}'$ （$\mathbf{E}$ 中），使得 $\mathbf{S} = \mathbf{S}' \cap \mathbf{L}$ 。

**a)** 可化归到如下情形：L 是一个超平面，使得 $E = L \oplus Ra$ （对一点 $a \notin L$ ），且存在 E 中的有界序列 $(x_{n})$ ，使得若记 $x_{n} = \lambda_{n}(y_{n} + a)$ ，其中 $\lambda_{n} \in R$ 、$y_{n} \in L$ ，则 $|\lambda_{n}|$ 趋于 $+\infty$ ；若 $B_{0}$ 是由 a 与诸 $x_{n}$ 组成的集的均衡凸包，则对一切 n 有 $y_{n} + a \in \lambda_{n}^{-1}B_{0}$ 。

**b)** 设 $\mathfrak{B}$ 是 $E$ 中包含 $\mathbf{B}_0$ 的有界凸均衡子集全体所成的集；根据假设，对每个 $\mathbf{B} \in \mathfrak{B}$ ，存在 $\rho_{\mathbf{B}} > 0$ ，使得 $2\rho_{\mathbf{B}}\mathbf{B} \cap \mathbf{L} \subset \mathbf{S}$ 。证明：若 $\mathbf{R}$ 是诸集 $\rho_{\mathbf{B}}\mathbf{B}$ （$\mathbf{B} \in \mathfrak{B}$ ）的并的均衡凸包，则有 $\mathbf{R} \cap \mathbf{L} \subset \mathbf{S}$ 。

## 解答

**a)** 逐一划过有限余维的子空间链，只需处理实余维一。令 $\ell:E\to\mathbf R$ 满足 $\ker\ell=L$、$\ell(a)=1$。若 $\ell$ 在每个有界集上有界，则投影 $x\mapsto x-\ell(x)a$ 把有界集送入 $L$ 的有界集。因此可直接取 $S'=S+[-1,1]a$。它凸、均衡、吸有界，且与 $L$ 的交为 $S$。

否则选 $E$ 中有界集的点列 $x_n$，使 $\lambda_n=\ell(x_n)$ 非零且 $|\lambda_n|\to\infty$。置 $y_n=x_n/\lambda_n-a\in L$。$B_0$ 为 $\{a,x_1,x_2,\ldots\}$ 的凸均衡包，仍有界，且 $y_n+a\in\lambda_n^{-1}B_0$。这就是所需归约。

**b)** 对每个 $B\in\mathfrak B$，$B\cap L$ 在 $L$ 中有界，故可取 $\rho_B>0$ 使 $(2\rho_B B)\cap L\subset S$。取 $r\in R\cap L$，把它写成有限凸组合 $\sum_j t_j z_j$，其中 $z_j\in\rho_{B_j}B_j$。均衡性保证使用普通凸组合已经足够。取 $n$ 足够大，使得对各 $j$ 有 $|\ell(z_j)/\lambda_n|\le\rho_{B_j}$。由于 $B_0\subset B_j$，
$$
z_j-\ell(z_j)(y_n+a)\in (2\rho_{B_j}B_j)\cap L\subset S .
$$
又 $\sum_jt_j\ell(z_j)=\ell(r)=0$，故 $r$ 就是这些修正项的原权重凸组合，因而 $r\in S$。

取 $S'=\operatorname{conv}(S\cup R)$。它凸且均衡。每个有界集可并入某个 $B\in\mathfrak B$，故被 $R$ 吸收，也被 $S'$ 吸收。若由 $S$ 和 $R$ 的点组成的一个凸组合属于 $L$，只要 $R$ 项的总权重大于零，它们的归一化凸组合就属于 $R\cap L\subset S$，因此整个组合属于 $S$。得 $S'\cap L=S$。对于复空间，可先在实基础空间上逐次应用该证明，再将所得延拓集与其全部单位复旋转取交。若 $D$ 有界，则其单位复旋转饱和仍有界，故这一步仍保持吸有界性，并因原 $S$ 复均衡而保持与 $L$ 的截取。

---
