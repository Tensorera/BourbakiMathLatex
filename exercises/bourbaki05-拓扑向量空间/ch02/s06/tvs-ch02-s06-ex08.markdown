## 题面

设 $\mathbf{T}$ 是紧空间，$\mathbf{L}$ 是 $\mathcal{C}(\mathbf{T};\mathbf{R})$ 的一个维数为 $r$ 的向量子空间；给 $\mathbf{L}$ 装备由 $\mathcal{C}(\mathbf{T};\mathbf{R})$ 的范数诱导的范数，并给其对偶 $\mathbf{L}^*$ 装备范数 $\| x'\| = \sup_{\| x\| \leqslant 1} \langle x, x' \rangle$ ，于是，若 $\mathbf{B}$ 是球 $\| x\| \leqslant 1$ （在 $\mathbf{L}$ 中），则 $\mathbf{B}^\circ$ 是球 $\| x'\| \leqslant 1$ （在 $\mathbf{L}^*$ 中）。

**a)** 对每个 $t \in \mathbf{T}$ ，用 $e_t'$ 表示线性型 $x \mapsto x(t)$ （$\mathbf{L}$ 上的）。证明：$\mathbf{B}^\circ$ 是诸 $\pm e_t'$ 所成之集的凸包，其中 $t$ 取遍 $\mathbf{T}$ （利用 II, 第 38 页, prop. 4 得出矛盾）。

由此推出：每个线性型 $x' \in \mathbf{L}^*$ （满足 $\| x' \| = 1$ ）都可写成 $x' = \sum_{i=1}^{r} \lambda_i e_{t_i}'$ ，其中

诸 $t_i$ 是 $r$ 个属于 $\mathbf{T}$ 的点，诸 $\lambda_i$ 是实数，满足 $\sum_{i=1}^{r} |\lambda_i| = 1$ （参见 II, 第 66 页, 习题 9, a)）。

**b)** 对每个 $y \in \mathcal{C}(\mathbf{T}; \mathbf{R})$ ，存在唯一的 $x \in \mathbf{L}$ 使 $\| y - x \| = d(y, \mathbf{L})$ ，其充要条件是：对每个非零的 $z \in \mathbf{L}$ ，至多存在 $r - 1$ 个互异的点 $t_i \in \mathbf{T}$ 使 $z(t_i) = 0$ （Haar 定理）。（为证此条件是充分的，首先注意它等价于说：对 $r$ 个互异的点 $t_i \in \mathbf{T}$ （ $1 \leqslant i \leqslant r$ ），诸 $e_{t_i}'$ 在 $\mathbf{L}^*$ 中线性无关。然后通过假设结论不真并得出矛盾来论证。如果存在两个互异的点 $x', x''$ （属于 $\mathbf{L}$ ）使 $\| y - x' \| = \| y - x'' \| = d(y, \mathbf{L})$ ，那么存在 $x_0 \in \mathbf{L}$ 与 $z \in \mathbf{L}$ ，使得对一切充分小的实数 $\lambda$ ，有 $\| y - (x_0 + \lambda z) \| = d(y, \mathbf{L})$ 。把 $a$ ) 的最后一部分应用于子空间 $\mathbf{L} \oplus \mathbf{R}y$ （$\mathcal{C}(\mathbf{T}; \mathbf{R})$ 的）以及该空间上一个在 $\mathbf{L}$ 上为零的适当线性型。为看出该条件是必要的，注意若它不真，则存在 $r$ 个互异的点 $t_i \in \mathbf{T}$ （ $1 \leqslant i \leqslant r$ ），使诸 $e_{t_i}'$ 线性相关，且存在一个非零的函数 $z \in \mathbf{L}$ ，它在诸点 $t_i$ 处为零。若 $\alpha_i (1 \leqslant i \leqslant r)$ 是不全为零的数，使 $\sum_{i=1}^{r} \alpha_i e_{t_i}' = 0$ ，则考虑一个函数 $w \in \mathcal{C}(\mathbf{T}; \mathbf{R})$ ，使 $\| w \| = 1$ ，$w(t_i) = \text{sgn}(\alpha_i)$ （对 $1 \leqslant i \leqslant r$ ），以及函数 $y = w(1 - |\beta z|)$ ，其中 $|\beta|$ 充分小且 $\neq 0$ 。）

**c)** 设 $T$ 是 $R$ 中的一个紧区间，且 $L$ 满足 Haar 定理的条件；设 $(t_i)_{1 \leqslant i \leqslant r+1}$ 是由 $r + 1$ 个属于 $T$ 的点组成的严格递增序列；则存在 $r + 1$ 个非零实数 $\lambda_i$ ，使 $\sum_{i=1}^{r+1} \lambda_i e_{t_i}' = 0$ 。证明此时 $\text{sgn}(\lambda_i) \text{sgn}(\lambda_{i+1}) = -1$ 对 $1 \leqslant i \leqslant r$ 成立。（分别考虑 $r = 1$ 与 $r > 1$ 两种情形。在第二种情形，相反地假设：对某个指标 $i \leqslant r - 1$ ，数 $\lambda_i$ 与 $\lambda_{i-1}$ 或与 $\lambda_{i+1}$ 同号，且 $\lambda_{i-1}$ 与 $\lambda_{i+1}$ 异号。若例如 $\lambda_i > 0$ ，取 $\alpha_{i-1} > 0$ 、$\alpha_{i+1} > 0$ 使 $\alpha_{i-1} \lambda_{i-1} + \alpha_{i+1} \lambda_{i+1} = 0$ ，再取 $z \in L$ 使 $z(t_{i-1}) = \alpha_{i-1}$ 、$z(t_{i+1}) = \alpha_{i+1}$ ，且 $z(t_j) = 0$ ，其中 $j$ 异于 $i - 1, i$ 与 $i + 1$ 。推出 $z(t_i) < 0$ ，并证明这与所给假设矛盾。）

$d)$ ）在与 $c$ ) 相同的假设与记号下，设存在 $y \in \mathcal{C}(\mathrm{T}; \mathbf{R})$ 与 $z \in \mathrm{L}$ ，使 $y(t_i) - z(t_i) = (-1)^i \alpha_i$ ，其中 $\alpha_i > 0$ （对 $1 \leqslant i \leqslant r + 1$ ）。证明此时有 $d(y, \mathrm{L}) \geqslant \inf \alpha_i$ 。（把 $a$ ) 应用于 $\mathrm{L} \oplus \mathbf{R}y$ ，并用 $c$ 。）

**e)** 在 $c$ ) 的假设下，设 $y \in \mathcal{C}(\mathbf{T};\mathbf{R})$ ，并设 $z$ 是 $\mathbf{L}$ 中使 $\| y - z \| = d(y,\mathbf{L})$ 的唯一点。证明：存在一个严格递增序列 $(t_i)_{1\leqslant i\leqslant r + 1}$ （在 $\mathbf{T}$ 中），使得

$$
y (t _ {i}) - z (t _ {i}) = (- 1) ^ {i} \varepsilon \| y - z \|
$$

其中 $\varepsilon = \pm 1$ 。反之，若 $z$ 具有此性质，则 $z$ 是 $\mathbf{L}$ 中使 $\| y - z \| = d(y, \mathbf{L})$ 的唯一点。（利用 $c$ ) 与 $d$ ）。考察 $\mathbf{T}$ 是 $\mathbf{R}$ 的一个区间且 $\mathbf{L}$ 是限制到 $\mathbf{T}$ 上的、次数 $< r$ 的多项式所成之集的情形（$Tchebycheffs$ 定理）。

## 解答

**a)** 记 $K=\operatorname{conv}\{\pm e_t':t\in T\}$。由紧性及有限维，$K$ 闭且凸；对每个 $z\in L$，$\sup_{x'\in K}\langle z,x'\rangle=\sup_t|z(t)|=\|z\|$，故 $K^\circ=B$。双极即给 $K=B^\circ$。若 $\|x'\|=1$，由有限维紧性取 $\|z\|=1$ 且 $x'(z)=1$。在任一凸组合表示中，正权重项都必须满足相同等号，落在维数至多 $r-1$ 的支承平面内。对此平面用 Carathéodory 得至多 $r$ 项。恢复各评价泛函前的符号，系数绝对值和为 $1$；不足 $r$ 项可补零。

**b)** 最佳近似总存在，因为 $L$ 有限维，寻找极小值可限制到 $\|x\|\le2\|y\|+1$ 的紧集。Haar 条件等价于任意 $r$ 个互异点的评价线性无关；取点少于 $r$ 时也无关，只需补齐到 $r$ 点，且 $\dim L=r$ 保证 $T$ 至少有 $r$ 点。若 $y\in L$，唯一性显然。否则设 $d=d(y,L)>0$。在 $L\oplus\mathbf R y$ 定义 $\ell(x+c y)=c d$，则 $|\ell(x+c y)|\le\|x+c y\|$，而在最佳残差取等，故其范数为 $1$。由 a) 它是至多 $r+1$ 个带符号的点评价的凸组合。固定一最佳近似 $x_0$，残差在每个正权重评价点都达到模 $d$，符号与评价的符号一致；否则 $\ell(y-x_0)=d$ 不可能。合并相同点，仍有非零系数。由于 $\ell|_L=0$，Haar 条件迫使点数恰为 $r+1$。

若有两个不同最佳点 $x_0+z$、$x_0-z$，则 $x_0$ 也最佳（凸性），且 $z\ne0$。上述每个接触点上的两残差均不超过 $d$，与其中点取到 $\pm d$ 一起推出 $z$ 在这些点全为零，违反 Haar 条件。

反之若条件失败，取 $z\in L\setminus\{0\}$ 在 $r$ 个互异点 $t_i$ 为零，这些评价线性相关，取 $\sum_i\alpha_i e_{t_i}'=0$ 非平凡。用紧 Hausdorff 空间的 Urysohn 引理造 $w\in C(T)$，满足 $\|w\|=1$，在 $\alpha_i\ne0$ 的点上取 $\operatorname{sgn}\alpha_i$。取 $0<|\beta|$ 使 $\|\beta z\|\le1$，置 $y=w(1-|\beta z|)$。点态有 $|y\pm\beta z|\le1$。另一方面，在大空间上取 $\Lambda=\sum_i\alpha_i e_{t_i}'/\sum_i|\alpha_i|$，它范数至多一、消去 $L$，且 $\Lambda(y)=1$。故 $d(y,L)=1$，两个不同的 $\pm\beta z$ 都最佳，唯一性失败。

**c)** 固定 $L$ 的一组基。对严格递增的 $r$ 元组，评价矩阵的行列式连续且由 Haar 条件处处非零。这些元组组成连通集（区间的坐标积加上线性严格排序条件），故行列式的符号不变。在 $r+1$ 个递增点的评价矩阵中，删去第 $i$ 个评价得到的行列式因而都非零且同号。由余子式展开，这些行列式乘交替符号即给出一条非凡关系；关系空间一维，所以任一非零关系的系数都交替变号。

**d)** 用 c) 的系数乘一个共同符号并归一化，使 $\sum|\lambda_i|=1$、$\operatorname{sgn}\lambda_i=(-1)^i$。在 $C(T)$ 上的 $\Lambda=\sum_i\lambda_i e_{t_i}'$ 范数至多 $1$ 且消去 $L$。因此
$$
d(y,L)\ge|\Lambda(y)|=\sum_i|\lambda_i|\alpha_i\ge\min_i\alpha_i .
$$

**e)** 若 $y\notin L$，在 b) 的范数型表示中已经取得 $r+1$ 个互异接触点。按大小排列，由 c) 其系数符号交替，残差符号与之一致，给出所列等式。若 $y\in L$ 且区间非退化，任取 $r+1$ 个递增点即满足等式（残差恒零）。若允许单点区间，存在 $r+1$ 个点这一说法需相应排除退化情形。反过来有交替等式且残差非零，应用 d) 得 $\|y-z\|\le d(y,L)$，故 $z$ 最佳，且由 b) 唯一；残差零时直接。若 $L$ 为非退化区间上次数 $<r$ 的多项式，非零多项式至多有 $r-1$ 个根，故该空间满足 Haar 条件，得到通常的 Chebyshev 最佳逼近交替定理。

---
