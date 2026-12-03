## 题面

设 (A, B) 是一个自然基础代数，且 A 的秩有限。

**a)** 对每个 $x \in A$ ，元素

$$
\sum_ {b \in \mathcal {B}} b x \iota (b)
$$

是中心元。

在本习题的其余部分，我们进一步假设 (A, $\mathcal{B}$ ) 是幺的。

**b)** 对所有 $b$ 与 $b'$ （$\mathcal{B}$ 中的），存在 $b_1$ 与 $b_2$ （$\mathcal{B}$ 中的），使得 $b'$ 在 $bb_1$ 中以及在 $b_2b$ 中的系数非零。

**c)** 对每个 $x \in B$ ，在基 B 中表示从 A 到 A 的映射 $y \mapsto xy$ 的矩阵是一个实矩阵，其所有系数都是正的。用 pf 表示从 A 到 R 的唯一同态，使得 $\operatorname{pf}(b)$ （当 $b \in B$ 时）是这个矩阵的谱半径。

$d)$ 对每个 $b \in \mathcal{B}$ ，实数 $\alpha = \mathrm{pf}(b)$ 是一个代数整数，满足 $\alpha \geqslant 1$ ；对每个共轭数 $\alpha' \in \mathbf{C}$ （$\alpha$ 的），有 $|\alpha'| \leqslant \alpha$ 。

**e)** 设 $a_0 \in \mathrm{A}$ 是 $\mathcal{B}$ 的诸元素之和。表示映射 $f: y \mapsto ya_0$ 的矩阵在基 $\mathcal{B}$ 中的所有系数都严格为正。存在一个元素 $r \in \mathbf{C} \otimes \mathrm{A}$ ，它在基 $(1 \otimes b)_{b \in \mathcal{B}}$ 中的系数都严格为正，使得 $f_{\mathbf{C}}(r) = \varrho(f_{\mathbf{C}})r$ 。

$f)$ 对每个 $x \in \mathrm{A}$ ，存在唯一的复数 $\delta(x)$ ，使得 $xr = \delta(x)r$ 在 $\mathbf{C} \otimes \mathrm{A}$ 中成立。映射 $\delta: \mathrm{A} \to \mathbf{C}$ 是 $\mathrm{A}$ 的一个特征标。

**g)** $\delta(x) = \mathrm{pf}(x)$ 对所有 $x \in \mathrm{A}$ 成立。特别地，映射 $x \mapsto \mathrm{pf}(x)$ 是 A 的一个特征标。

$h)$ 映射 pf 是 A 的唯一特征标，使得 $\mathrm{pf}(b) \geqslant 0$ 对所有 $b \in \mathcal{B}$ 成立；此外，$\mathrm{pf}(b) > 0$ 对所有 $b \in \mathcal{B}$ 成立。

**i)** 对每个 $y \in \mathrm{A}$ ，有 $ry = \delta(y)r$ （在 $\mathbf{C} \otimes \mathbf{A}$ 中）。

**j)** 元素

$$
r _ {0} = \sum_ {b \in \mathcal {B}} \mathrm{pf} (b) b
$$

具有问题 i) 所要求的性质。

## 解答

a) 记 $b^*=\iota(b)$。两组 $b,b^*$ 对非退化迹配对互为对偶基。张量 $C=\sum_b b\otimes b^*$ 满足 $(a\otimes1)C=C(1\otimes a)$：以第二因子的线性泛函 $z\mapsto\tau(zc)$ 评价，两边均得 $ac$。再施 $y\otimes z\mapsto yxz$，得题中元素与 $a$ 交换。

**b)** 因 $bb^*$ 含单位元且系数非负，$b(b^*b')$ 中 $b'$ 的系数为正。因此在 $b^*b'$ 的展开中至少有一项 $b_1$，使 $bb_1$ 含 $b'$。第二个断言对 $(b'b^*)b$ 同理。

c)、e)、f)、g) 每个左乘基元素的矩阵 $L_b$ 非负；题中「正」在这里允许零（例如 $L_1$ 是单位矩阵）。由 b)，右乘 $a_0$ 的矩阵严格正。Perron 定理给它严格正的特征向量 $r$ 与一维 Perron 特征空间。左乘 $x$ 与右乘 $a_0$ 交换，故 $xr=\delta(x)r$，加法、乘法与单位兼容。对 $b\in B$，$r$ 各坐标正且 $L_b$ 非负，所以 $\delta(b)\ge0$，并且 $\max_i |x_i|/r_i$ 的加权最大范数给 $\|L_b\|=\delta(b)$。因此 $\delta(b)=\rho(L_b)$，这证明 pf 的存在与所列等式；在基上定值也给唯一性。

d) $\delta(b)$ 为整数矩阵的特征值，故为代数整数；其代数共轭都是该矩阵的特征值，模不超过谱半径。由迹配对及结构常数恒等式，$L_{b^*}=L_b^{\mathsf T}$（可写 $\gamma_{bc}^d=\tau(bc d^*)=\tau(c d^*b)$），故 $\delta(b^*)=\delta(b)$. 又因 $bb^*$ 含单位且其余系数非负，$\delta(b)^2=\delta(bb^*)\ge1$。

h) 若另一个特征标 $\chi$ 在基上的值非负，由 $\chi(1)=1$ 且 $bb^*$ 含单位得 $\chi(b)\chi(b^*)\ge1$。故其在 $r$ 上为正。对 $br=\delta(b)r$ 用 $\chi$，消去 $\chi(r)$，得到 $\chi(b)=\delta(b)$。

i)、j) 令 $r_0=\sum_b\delta(b)b$，则 $\tau(cr_0)=\delta(c)$，因 $\delta(b^*)=\delta(b)$。对任意 $z$，由迹性与乘法性，$\tau(zxr_0)=\delta(zx)=\delta(x)\tau(zr_0)$，同样 $\tau(zr_0x)=\delta(x)\tau(zr_0)$，故 $xr_0=r_0x=\delta(x)r_0$。特别地 $r_0$ 严格正且为右乘 $a_0$ 的正特征向量，从而与 e) 的 $r$ 成比例。

---
