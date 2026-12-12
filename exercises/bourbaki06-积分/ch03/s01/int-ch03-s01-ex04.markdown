## 题面

**a)** 设 $\mathbf{B}_n$ 是欧氏空间 $\mathbf{R}^n$ 中的闭单位球，并设 $\mathbf{A}_n$ 是这样的函数 $f \in \mathcal{C}(\mathbf{B}_n; \mathbf{R})$ 所成的集：它形如

$$
f (x) = \lambda (\| x \| ^ {2} - 1) + (x | a)
$$

（其中 $|\lambda| \leqslant 1/n$ 且 $\|a\| \leqslant 1/n$ ）。集 $A_n$ 在 Banach 空间 $\mathcal{C}(\mathbf{B}_n; \mathbf{R})$ 中是凸的且紧的，并具有下述性质：对任意函数 $f_1, \ldots, f_n$ 属于 $A_n$ 者，存在点 $x \in B_n$ 使 $f_1(x) = \ldots = f_n(x) = 0$ ；然而，存在 $n + 1$ 个函数 $g_1, \ldots, g_{n+1}$ 属于 $A_n$ ，它们在

$\mathbf{B}_n$ 的任何点处都不同时为零（可以考虑映射 $x \mapsto x / (1 - \|x\|^2)$ ，它把 $\mathbf{B}_n$ 映入 $\mathbf{R}^n$ ）。 b) 设 $\mathbf{B}_n'$ 是赋以离散拓扑的集 $\mathbf{B}_n$ ，并令 $\mathrm{D}_n = \beta \mathrm{B}_n'$ 。设 Y （相应地 $\mathrm{Y}'$ ）是诸空间 $\mathrm{D}_n$ （相应地 $\mathrm{B}_n'$ ）的局部紧拓扑和空间。试证 $\beta \mathrm{Y} = \beta \mathrm{Y}'$ 。

**c)** 对每个整数 $n$ ，设 $\mathrm{K}_n \subset \mathcal{C}(\mathrm{D}_n; \mathbf{R})$ 是这样的实值函数全体所成的集：它们在 $\mathrm{B}_n' = \mathbf{B}_n$ 上的限制属于 $\mathrm{A}_n$ 。设 $\mathrm{K}$ 是 $\mathcal{C}(\beta\mathrm{Y}; \mathbf{R})$ 的由满足以下条件的函数组成的子集：其在 $\mathrm{D}_n$ 上的限制属于 $\mathrm{K}_n$ 对每个 $n \in \mathbf{N}$ 成立。试证 $\mathrm{K}$ 是 Banach 空间 $\mathcal{C}(\beta\mathrm{Y}; \mathbf{R})$ 的一个紧凸子集。对函数的每个有限族 $(f_i)_{1 \leqslant i \leqslant n}$ （诸函数属于 $\mathrm{K}$ ），设 $W(f_1, \ldots, f_n)$ 是由满足下述条件的 $y \in Y'$ 所成之集：$f_i(y) = 0$ （对 $1 \leqslant i \leqslant n$ ）。试证诸 $W(f_1, \ldots, f_n)$ 构成某个滤子 $\mathfrak{W}$ 在离散空间 $Y'$ 上的基。由此得出：存在点 $\omega \in \beta\mathrm{Y} - \mathrm{Y}$ ，使得在 $Y'$ 上，由 $\omega$ 在 $\beta\mathrm{Y}$ 中的邻域滤子诱导的滤子是比 $\mathfrak{W}$ 更细的滤子。令 $X = \beta Y - \{\omega\}$ ，由此推出 $K \subset \mathcal{K}(X; \mathbf{R})$ ，并借助习题 2 断定：在 $\mathcal{K}(X; \mathbf{R})$ 中，集 $K$ 是凸的且紧的，但不是严格紧的。

## 解答

**(a)** $A_n$ 是有限维紧凸参数集 $[-1/n,1/n]\times (B_n/n)$ 的连续线性像。给 $n$ 个方程，若它们的线性部向量 $a_i$ 不张成 $\mathbb R^n$，取与其全垂直的单位向量 $x$，则每式都为零。若张成，先解 $z\cdot a_i=\lambda_i$，再由 $x\mapsto x/(1-\|x\|^2)$ 在开球上双射到 $\mathbb R^n$，取对应 $x$，仍同时为零。反面取 $n$ 个坐标函数 $x_i/n$ 加 $(\|x\|^2-1)/n$，只能前 $n$ 个同时在原点为零，最后一个在那里非零。

**(b)** 每个 $Y'$ 上的有界函数分别在离散块 $B_n'$ 的 Stone–Čech 紧化 $D_n$ 上唯一连续延拓，且保持一致范数。因此延拓在和空间 $Y$ 上连续仍有界，并再延到 $\beta Y$。$Y'$ 在 $Y$ 及 $\beta Y$ 稠密，故由泛紧化性质 $\beta Y=\beta Y'$（典范同胚）。

**(c)** 逐块限制把 $K$ 等同于各 $A_n$ 的乘积。每块延拓范数仍 $\le2/n$，所以这个乘积映射到一致范数空间连续：给误差，只需控制有限多块。因乘积紧，$K$ 一致紧，凸性也是逐块的。任意有限个函数的共同零集在所有维数足够大的块中非空（可以补零到 $n$ 个），而有限交仍是某个共同零集，故这些集成真滤子基。对每块 $n$，用 (a) 不能共同为零的函数组，把它们只放在该块、其他块取零，可见基中已有集避开整块。将基延拓为 $Y'$ 上超滤子，则相应 $\omega\in\beta Y'$ 不落在任何 $D_n$，故在 $\beta Y\setminus Y$。

每个 $f\in K$ 的离散零集属于该超滤子，其在 $\beta Y'$ 中的闭包是包含 $\omega$ 的开闭邻域，延拓函数仍在上面为零。所以 $f$ 在 $X=\beta Y\setminus\{\omega\}$ 上有紧支集。$Y$ 是非紧可数个紧块的和，依习题 2，$K$ 在 $\mathcal K(X)$ 中也紧。若它有共同紧支集，该集须包含 $Y'$，因为对每个离散块点都可选一个 (a) 中的函数在它非零，并令其他块为零。这将包含 $\omega$，矛盾，故不严格紧。

---
