## 题面

设 $A$ 是一个无穷集。

**a)** 设 E 是 $\overline{\mathcal{K}(\mathbf{A})}$ 在 $\mathbf{R}$ 上的 Banach 空间，由满足下列条件的实数族 $x = (x_{\alpha})_{\alpha \in \mathbf{A}}$ 组成：$\alpha \mapsto x_{\alpha}$ 对于 A 的有限子集的余集滤子趋于 0，赋以范数 $\| x\| = \sup_{\alpha \in \mathbf{A}}|x_{\alpha}|$（当 $\mathbf{A} = \mathbf{N}$ 时，这个空间记作 $c_0$ 或 $c_0(\mathbf{N})$。证明 E 上的每个连续线性型都可以唯一地写成 $x \mapsto \sum_{\alpha \in \mathbf{A}} u_{\alpha} x_{\alpha}$，其中 $(u_{\alpha})_{\alpha \in \mathbf{A}}$ 是一个满足 $\sum_{\alpha \in \mathbf{A}} |u_{\alpha}| < +\infty$ 的族；于是 E 的对偶 $\mathrm{E}'$

可以（作为非拓扑向量空间）与空间 $\ell^1 (\mathbf{A})$ 视为同一 (I, 第 4 页, 例)。$b)$ 设 $\mathrm{F}$ 是 Banach 空间 $\ell^1 (\mathbf{A})$ (I, 第 4 页, 例)（当 $\mathbf{A} = \mathbf{N}$ 时，也记作 $\ell^1$）。证明 $\mathrm{F}$ 上的每个连续线性型都可以唯一地写成 $x\mapsto \sum_{\alpha \in \mathbf{A}}u_{\alpha}x_{\alpha}$，其中 $(u_{\alpha})_{\alpha \in \mathbf{A}}$ 是一个有界的实数族；于是 $\mathrm{F}'$（$\mathrm{F}$ 的对偶）可以（作为非拓扑向量空间）与空间 $\mathcal{B}(\mathbf{A}) = \ell^{\infty}(\mathbf{A})$ 视为同一。

**c)** 设 B 是任意一个集，$(c_{\alpha \beta})_{(\alpha ,\beta)\in \mathrm{A}\times \mathrm{B}}$ 是任意一个 $\geqslant 0$ 的数族。设 G 是由满足下列条件的实数族 $x = (x_{\alpha})_{\alpha \in \mathbf{A}}$ 所成的向量空间：对每个 $\beta \in \mathbf{B}$，我们有 $p_{\beta}(x) = \sum_{\alpha \in \mathbf{A}}c_{\alpha \beta}|x_{\alpha}| < + \infty$；诸 $p_{\beta}$ 是 G 上的半范数。为使 G（赋以由该半范数族定义的拓扑）是 Hausdorff 的，必须且只需：对每个 $\alpha \in \mathbf{A}$，至少存在一个 $\beta \in \mathbf{B}$ 使得 $c_{\alpha \beta} > 0$。证明这时 $\mathbf{G}$ 完备，且 $\mathbf{G}$ 上的每个连续线性型都可以唯一地写成 $x \mapsto \sum_{\alpha \in \mathbf{A}} u_{\alpha} x_{\alpha}$，其中

$(u_{\alpha})_{\alpha \in \mathbf{A}}$ 是满足下列条件的实数族：存在有限多个指标 $\beta_{i}\in \mathrm{B}(1\leqslant i\leqslant n)$ 与一个数 $a > 0$，使得 $|u_{\alpha}|\leqslant a.c_{\alpha \beta_i}$ 对所有 $\alpha \in \mathbf{A}$ 与 $1\leqslant i\leqslant n$ 成立。证明其逆，并把这些结果推广到标量域为 $\mathbf{C}$ 的情形。

## 解答

记 $e_\alpha$ 为第 $\alpha$ 个坐标向量。对连续线性型 $\ell$，设 $u_\alpha=\ell(e_\alpha)$。有限支集向量稠密，因为截去有限集外的坐标会使 $c_0$ 的一致误差、$\ell^1$ 的求和误差以及 (c) 中任意有限组半范数的误差趋于零，所以这些系数唯一。

**(a)** 给定有限集 $J$，选支于 $J$ 的单位球向量，使 $u_\alpha x_\alpha=|u_\alpha|$（$u_\alpha=0$ 时任取零）。于是 $\sum_{\alpha\in J}|u_\alpha|\le\|\ell\|$，故 $u\in\ell^1(A)$。反过来，$\ell^1$ 系数给出绝对收敛的级数，且 $|\sum u_\alpha x_\alpha|\le\|u\|_1\|x\|_\infty$。

**(b)** 由 $|u_\alpha|\le\|\ell\|$ 得 $u\in\ell^\infty(A)$。反向用 $|\sum u_\alpha x_\alpha|\le\|u\|_\infty\|x\|_1$。两问中的公式都由有限支集上的公式延拓。

**(c)** 若某坐标所有权重为零，则 $e_\alpha$ 的任一半范数均为零，空间不分离；若每坐标至少有一个正权重，则各坐标连续，拓扑分离。设 $(x_i)$ 是 Cauchy 网，每坐标有极限 $x_\alpha$。对固定 $\beta$、$\varepsilon>0$，取 $i_0$ 使 $p_\beta(x_i-x_j)\le\varepsilon$ 对 $i,j\ge i_0$ 成立。在任一有限坐标集上令 $j$ 趋极限，再对有限子集取上确界，得 $p_\beta(x_i-x)\le\varepsilon$。故 $p_\beta(x)\le p_\beta(x_i)+\varepsilon<\infty$，且网在每个半范数中收敛到 $x\in G$。

题面最后的系数条件应为 $|u_\alpha|\le a\sum_{i=1}^n c_{\alpha\beta_i}$，即由有限组权重的**和**支配。连续性给 $|\ell(x)|\le a\sum_i p_{\beta_i}(x)$；代入 $e_\alpha$ 得该条件。反之该条件保证 $\sum_\alpha |u_\alpha x_\alpha|\le a\sum_i p_{\beta_i}(x)$，故级数定义连续线性型。原先要求分别受每个权重支配时，取 $B=\{1,2\}$，以 $c_{\alpha,1},c_{\alpha,2}$ 分别为 $A$ 的两个非空互补子集的指示函数。求和泛函的系数处处为一，它连续，却不能由任何单个权重处处支配。上述证明也适用于复数，在 (a) 用相位使 $u_\alpha x_\alpha$ 成为非负实数。

---
