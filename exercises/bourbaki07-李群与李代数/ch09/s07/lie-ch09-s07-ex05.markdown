## 题面

**第 5 题**

设 $k$ 是一个特征为零的交换域，$V$ 是 $k$ 上的一个向量空间，而 $\varPsi$ 是 $V$ 上一个分离的二次型。设 $\varGamma \in \mathbf{S}^2(V^*)$（相应地 $\varGamma^* \in \mathbf{S}^2(V)$）是伴随于 $\varPsi$ 的元素（相应地 $\varPsi$ 的逆型）。用 $Q$ 表示 $S(V)$ 上取与 $\varGamma^*$ 的乘积所给出的自同态，用 $\varDelta$ 表示 $S(V)$ 上取与 $\varGamma$ 的内积所给出的自同态，用 $h$ 表示 $S(V)$ 上在 $S^r(V)$ 上约为乘以 $-\frac{n}{2} - r$ 的自同态。$a$ ) 若 $(x_i)_{1\leq i\leq n}$ 是 $V$ 的一个标准正交基，则 $Q(P) = \frac{1}{2}\left(\sum x_i^2\right).P$ 与 $\varDelta(P) = \frac{1}{2}\sum \frac{\partial^2P}{\partial x_i^2}$（对 $P \in S(V)$）。

**b)** 证明公式 $[\Delta, \mathrm{Q}] = -h$，$[h, \Delta] = 2\Delta$，$[h, \mathrm{Q}] = -2\mathrm{Q}$。

**c)** 设 $H_{r}$ 是 $\mathbf{S}^{r}(\mathrm{V})$ 中被 $\Delta$ 零化的子空间（「r 次齐次调和多项式」）。由 b) 推出存在一个在 $\mathbf{O}(\varPsi)$ 下稳定的直和分解

$$
\mathbf {S} ^ {r} (\mathrm{V}) = \mathrm{H} _ {r} \oplus \mathrm{QH} _ {r - 2} \oplus \mathrm{Q} ^ {2} \mathrm{H} _ {r - 4} \oplus \dots .
$$

$d$ ) 证明表示 $\mathrm{H}_r$ 是不可约的（参见~第 VIII 章，§13，节 3，(IV)）。

**e)** 取 $k = \mathbf{C}$，$V = \mathbf{C}^n$ 带通常的二次型（$n \geq 3$）。我们于是得到不可约表示 $\tau_r$（$\mathbf{SO}(n, \mathbf{R})$ 的）；用 §4 习题 2 的记号，证明 $\tau_r$ 的最高权是 $r\varpi_1$。

$f$ ) 设 $\Gamma$ 是由 Killing 型得到的 G 的 Casimir 元。证明公式 $\Gamma_{\mathbf{S}(\mathrm{V})} = \frac{1}{2n - 4}\left(-4\mathrm{Q}\Delta +\left(\mathrm{H} + \frac{n}{2}\mathrm{I}\right)\left(\mathrm{H} + \left(2 - \frac{n}{2}\right)\mathrm{I}\right)\right)$。计算 $\tilde{\Gamma} (\tau_r)$ 并由此推出型 $Q_{\Gamma}$ 的值（命题 4）。

## 解答

**a)–b)** 在标准正交坐标，逆型与型的二次张量给 $Q=\frac12\sum_i x_i^2$ 的乘法与 $\Delta=\frac12\sum_i\partial_i^2$。置 $D=\sum_i x_i\partial_i$，则 $h=-n/2-D$。逐坐标有 $[\frac12\partial_i^2,\frac12 x_i^2]=x_i\partial_i+1/2$，得 $[\Delta,Q]=-h$；次数变化给另外两式。这些计算扩到分裂域后可检验，因此不要求原域实际存在正交归一基。

**c)** 对 $v\in H_s$，交换式给 $\Delta Q^jv=j(n/2+s+j-1)Q^{j-1}v$。对正维空间、$j\ge1$ 系数非零。对次数归纳，前一调和分解使 $\Delta$ 在 $QS^{r-2}$ 上到 $S^{r-2}$ 为同构，所以 $S^r=H_r\oplus QS^{r-2}$。两算子与正交群交换，故各项稳定。

**d)–e)** 在代数闭包上，$n\ge3$ 时取各向同性正最高权向量 $x$，则 $x^r\in H_r$ 的最高权为 $r\varepsilon_1$。Weyl 维数乘积给
$$
\binom{n+r-1}{r}-\binom{n+r-3}{r-2},
$$
也就是 c) 的核维数（后一项在 $r<2$ 时为零）。可直接从 $B_l,D_l$ 的根乘积验证：只改变第一坐标，含 $\varepsilon_1$ 的和、差两组因子望远镜相消；$B_l$ 另乘短根因子 $(2r+n-2)/(n-2)$。$n=3$ 时这是 $2r+1$；$n=4$ 的两个秩一因子给 $(r+1)^2$。因此该最高权模就是全核。$n=2$ 时正交群还交换两个各向同性方向，$r>0$ 的核由二者的 $r$ 次幂张成，作为整个 $O$ 的模仍简单；$n=1$ 时只有 $H_0,H_1$ 非零。原域上用有限维不变方程下降；若按有理点解释，$O(k)$ 在代数群中是 Zariski 稠密的，可用 Cayley 参数在行列式一分量得到稠密开集，再乘一个有理反射。对紧实群 $\mathrm{SO}(n)$，最高权就是上述 $r\varepsilon_1$。按通常简单根编号，$n\ge5$ 时 $\varepsilon_1=\varpi_1$；$n=3$ 时 $\varepsilon_1=2\varpi_1$，$n=4$ 时 $\varepsilon_1=\varpi_1+\varpi_2$（$D_2$）。题面 $r\varpi_1$ 在这两个低秩情形须按向量权解释。

**f)** 正交基下令 $L_{ij}=x_i\partial_j-x_j\partial_i$。Killing 型在对应的反对称矩阵上为 $-2(n-2)$ 倍单位型。展开平方和得到
$$
\sum_{i<j} L_{ij}^2=4Q\Delta-D(D+n-2).
$$
故 Casimir 为 $(-4Q\Delta+D(D+n-2))/(2n-4)$。代入 $D=-h-n/2$ 即题式。在 $H_r$ 上标量为 $r(r+n-2)/(2n-4)$。更一般地，Cartan 对偶型由标准旋转基的 Killing 长度 $-2(n-2)$ 得出
$Q_\Gamma(\sum_i a_i\varepsilon_i)=\sum_i a_i^2/(2n-4)$，
和上述标量一致。

---
