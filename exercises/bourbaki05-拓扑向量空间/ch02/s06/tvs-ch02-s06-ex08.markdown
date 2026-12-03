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

---
