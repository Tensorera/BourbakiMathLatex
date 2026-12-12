## 题面

**第 10 题** ¶

设 A 为交换环。对有限生成自由 A-模 $L = A^n$ 的每个子模 R，用 $c_1(R)$ 表示由诸 $\langle x, x^* \rangle$ 生成的理想，其中 $x$ 取遍 R，$x^*$ 取遍对偶 $L^*$；记 $c_k(R) = c_1\left(\operatorname{Im}\left(\bigwedge^k R\right)\right)$，其中 $\operatorname{Im}\left(\bigwedge^k R\right)$ 是 R 的 $k$ 次外幂在 $\bigwedge^k L$ 中的典范像。若 $R_1 \subset R_2$ 是 L 的两个子模，则 $c_k(R_1) \subset c_k(R_2)$ 对所有 $k$ 成立。

**(a)** 设 M 为有限生成 A-模；M 同构于一个商模 L/R，其中对某个适当的 n 有 $L = A^{n}$。证明：理想序列 $(\mathfrak{a}_{k})_{k \geqslant 0}$（满足 $\mathfrak{a}_{k} = \mathfrak{c}_{n-k}(R)$，这里 $k \leqslant n$；$\mathfrak{a}_{k} = A$，这里 k > n）与 M 表成 L/R 的方式无关。（先考虑 L/R 与 L/R' 同构的情形；然后注意，$A^{n}/R$ 同构于 $A^{n+h}/(R \times A^{h})$，对所有 h > 0。）我们记 $\mathfrak{d}_{k}(M) = \mathfrak{a}_{k}$（对所有 $k \geqslant 0$），并称它们为与 M 相伴的行列式理想。于是 $\mathfrak{d}_{k}(M) \subset \mathfrak{d}_{k+1}(M)$ 对 $k \geqslant 0$ 成立。

**(b)** 若 $\mathbf{A}$ 是主理想整环且 $\mathbf{M} = \mathbf{L} / \mathbf{R}$，其中 $\mathbf{L}$ 是自由且有限生成的，证明理想 $\mathfrak{c}_{k + 1}(\mathbb{R})(\mathfrak{c}_k(\mathbb{R}))^{-1}$ 是 $\mathbf{R}$ 在 $\mathbf{L}$ 中的不变因子。

**(c)** 设 $r = \gamma(\mathbf{M})$ 为 $\mathbf{M}$ 的生成系的最小基数，$r_0$ 为最小整数 $h$，使 $\mathfrak{d}_h(\mathbf{M}) = \mathbf{A}$。证明 $r_0 \leqslant r$，并给出一个使 $r_0 < r$ 的例子（取 $\mathbf{A}$ 为 Dedekind 整环）。

**(d)** 若 $a$ 是 $\mathbf{M}$ 的零化子，证明 $\mathfrak{d}_0(\mathbf{M}) \subset \mathfrak{a}$，且 $\mathfrak{a}^{r - k} \subset \mathfrak{d}_k(\mathbf{M})$ 对 $k \leqslant r = \gamma (\mathbf{M})$ 成立。

**(e)** 设 $\mathbf{M}$ 是子模 $\mathbf{M}_i$（$1 \leqslant i \leqslant h$）的直和。证明

$$
\mathfrak {d} _ {k} (\mathbf {M}) = \sum \mathfrak {d} _ {k _ {1}} (\mathbf {M} _ {1}) \dots \mathfrak {d} _ {k _ {n}} (\mathbf {M} _ {n})
$$

其中和式取遍有限序列 $(k_{i})_{1\leqslant i\leqslant h}$（满足 $\sum_{i = 1}^{h}k_{i} = k.$）

**(f)** 若 N 是 M 的有限生成子模，则 $\mathfrak{d}_{k}(\mathbf{M}/\mathbf{N}) \subset \mathfrak{d}_{k}(\mathbf{M})$ 对所有 $k \geqslant 0$ 成立。证明：

$$
\sum_ {j = 0} ^ {k} \mathfrak {d} _ {j} (\mathrm{N}) \mathfrak {d} _ {k - j} (\mathrm{M} / \mathrm{N}) \subset \mathfrak {d} _ {k} (\mathrm{M}).
$$

**(g)** 设 K 为域，A 为多项式环 K[X, Y, Z]，m 为极大理想 AX + AY + AZ，q 为由 X、Y²、YZ 与 Z² 生成的理想。考虑 A-模 M = A/q 及其子模 N = m/q。证明 $\mathfrak{d}_{0}(M) = \mathfrak{q}, \mathfrak{d}_{1}(M) = A, \mathfrak{d}_{0}(N) = m^{2}$ 且 $\mathfrak{d}_{1}(N) = m$。

## 解答

按给定自由基，$c_s(R)$ 由从 $R$ 中取 $s$ 个列向量所得的 $s$ 阶子式生成，约定 $c_0=A$、大小超出自由秩时 $c_s=0$。以下允许关系模不是有限生成，所用子式总只涉及有限多列。

**(a)** 自由基变换保持子式理想，因为外幂上的变换是可逆矩阵。加上一个生成元并同时把它列为关系，使 $(A^n,R)$ 变为 $(A^{n+1},R\oplus A)$。此时 $c_{n+1-k}$ 等于旧的 $c_{n-k}$：可选新坐标的单位列来取得右侧的全部子式，而不使用新坐标的较大子式由展开包含于右侧。给两个自由呈示 $L\to M$ 和 $L'\to M$，在共同呈示 $(x,y)\mapsto f(x)+g(y)$ 下，选 $g$ 到 $L$ 的线性提升 $\tilde g$。基变换 $(x,y)\mapsto(x+\tilde g(y),y)$ 把共同的关系模变为 $R\oplus L'$。交换两呈示亦得到 $L\oplus R'$，所以稳定化后数值相同。又每个 $s+1$ 阶子式按一行展开为 $s$ 阶子式的组合，故 $d_k\subseteq d_{k+1}$。

**(b)** 以 Smith 标准形写 $R=\bigoplus_{i=1}^t A\alpha_i e_i$，其中 $\alpha_i\mid\alpha_{i+1}$ 且均非零。$c_s(R)=(\alpha_1\cdots\alpha_s)$ 对 $0\le s\le t$，因为任一 $s$ 阶非零子式是 $s$ 个对角元的积，皆被这最小的积整除。因此对 $0\le k<t$，$c_{k+1}(R)c_k(R)^{-1}=(\alpha_{k+1})$，即不变因子。

**(c)** 用 $r=\gamma(M)$ 个生成元得到 $d_r(M)=A$，故 $r_0\le r$。如在 Dedekind 环 $\mathbf Z[\sqrt{-5}]$ 中取 $M=(2,1+\sqrt{-5})$。这是非主理想：理想范数为 $2$，而 $a^2+5b^2=2$ 无整数解。局部化到每个极大理想处 $M$ 自由秩一，故 $d_1(M)=A$、$d_0(M)=0$，但 $\gamma(M)>1$。

**(d)** 对任取的 $n$ 个关系向量成方阵 $D$，伴随矩阵公式说明 $\det(D)L$ 包含于它们所张成的模，故 $\det(D)$ 零化 $M$。得到 $d_0(M)\subseteq\mathfrak a$。若取 $r$ 个生成元呈示，则 $\mathfrak a A^r\subseteq R$。从 $r-k$ 个不同坐标各取一个向量 $a_i e_i$，其相应子式是 $\prod_i a_i$。这些积生成 $\mathfrak a^{r-k}$，故 $\mathfrak a^{r-k}\subseteq d_k(M)$。

**(e)** 取各 $M_i$ 的自由呈示的直和。关系矩阵分块对角，一个非零子式须在每块选相等数目的行和列，因而是这些块的子式之积（差一个符号）。全部选法给出所列和式。允许某个 $k_i$ 超出自由秩不会改变和：若总 $k$ 未超出总自由秩，可把该 $k_i$ 降到自由秩，同时增大其他 $k_j$。由 (a)，原乘积包含于这样得到的一项。

**(f)** 题面第一处包含号反了：商模增加关系，所以 $d_k(M)\subseteq d_k(M/N)$。例如 $M=A,N=M$ 在非零环上已有 $d_0(M)=0$、$d_0(0)=A$。所给乘积包含式仍成立。分别以 $A^r,A^s$ 呈示 $N,Q=M/N$，用 $N$ 的生成元及 $Q$ 的生成元的提升呈示 $M$。关系中包括 $(R_N,0)$，且 $Q$ 的每个关系都可提升为某个 $(a,b)$，其中 $b\in R_Q$。取一个关系子式，选择 $r-j$ 个来自 $R_N$ 的列及 $s-(k-j)$ 个这种提升关系的列，并选相应的上、下两组行。它是一个分块上三角行列式，为所选两个子式的乘积，故属于 $d_k(M)$。超出自由秩的指标按 (e) 调整。对所有 $j$ 求和得到所求式。

**(g)** $M$ 循环，按其自然呈示 $d_0(M)=\mathfrak q$、$d_1(M)=A$。$N$ 由 $Y,Z$ 的像生成，且二者在 $N$ 中线性无关（在 $k=A/\mathfrak m$ 上），并且 $\mathfrak m N=0$。故 $N\simeq(A/\mathfrak m)^2$，由 (e) 或对角关系矩阵得 $d_0(N)=\mathfrak m^2$、$d_1(N)=\mathfrak m$。

---
