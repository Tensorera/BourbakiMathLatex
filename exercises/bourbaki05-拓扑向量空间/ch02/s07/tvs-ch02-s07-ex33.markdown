## 题面

设 E 是一个 Hausdorff 局部凸空间，A 是 E 的一个子集。

**a)** 用 $\Gamma_0(\mathbf{A})$ 表示这样的点 $x \in \mathbf{E}$ 所成之集：对每个连续线性映射 $u$ （从 $\mathbf{E}$ 到一个有限维向量空间的映射），像 $u(x)$ 属于 $u(\mathbf{A})$ 的凸包。这等价于说：对每个闭线性流形 $\mathbf{V}$ （$\mathbf{E}$ 中包含 $x$ 且余维数为有限数 $n > 0$ 的闭线性流形），存在 $\mathbf{A}$ 的一个至多含 $n + 1$ 个元素的子集，其凸包与 $\mathbf{V}$ 相交。证明：$\Gamma_0(\mathbf{A})$ 是一个包含 $\mathbf{A}$ 的凸集，$\Gamma_0(\Gamma_0(\mathbf{A})) = \Gamma_0(\mathbf{A})$ ，且 $\Gamma_0(\mathbf{A})$ 含于 $\mathbf{A}$ 的闭凸包（利用 II, 第 38 页, 命题 4）。

**b)** 设 $(x_{\alpha})_{\alpha \in \mathbb{I}}$ 是 A 的元素的一个族，$(\lambda_{\alpha})_{\alpha \in \mathbb{I}}$ 是正数的一个族，使得 $\sum_{\alpha \in \mathbb{I}}\lambda_{\alpha} = 1$ 且族 $(\lambda_{\alpha}x_{\alpha})$ 在 E 中可和。证明：和 $s = \sum_{\alpha \in \mathbb{I}}\lambda_{\alpha}x_{\alpha}$ 属于

$\Gamma_0(\mathbf{A})$ 。（借助 $a$ ）化归为 $\mathbf{E}$ 有限维且等同于由诸 $\lambda_{\alpha}x_{\alpha}$ 生成的线性流形的情形；然后用反证法论证：对每个有限子集 $\mathbf{J}$ （$\mathbf{I}$ 的有限子集），考虑一个闭超平面 $\mathbf{H}_{\mathbf{J}}$ （它过 $s$ ，且不与诸 $x_{\alpha}$ （满足 $\alpha \in \mathbf{J}$ ）所成之集的凸包相交），再利用有限维空间中单位球的紧性。）

**c)** 证明：如果 A 是紧的，那么 $\Gamma_0(A)$ 等同于 A 的闭凸包。d) 如果 K 是 E 中一个紧凸集，而 A 是其极点所成之集，证明 $K = \Gamma_0(A)$ （利用 II, 第 90 页, 习题 22, b) 与习题 32）。

**d)** 沿用 II, 第 74 页, 习题 3 的记号，设 A 是由诸 $\varepsilon_{x}$ 构成的集合，其中 $x$ 取遍满足 $0 \leqslant x \leqslant 1$ 的有理数。证明：$\Gamma_0(A)$ 异于 A 的凸包，也异于 A 的闭凸包。

## 解答

**a)** 对 $u$ 用其像作目标，则 $u(x)\in\operatorname{conv}u(A)$ 恰好是 $x+\ker u$ 遇到 $\operatorname{conv}A$。Carathéodory 定理在维数 $n$ 的目标中把组合缩为至多 $n+1$ 项，反之对任一闭有限余维仿射流形可用对应商映射。若 $A$ 非空，余维零的条件没有限制。定义给出 $A\subset\Gamma_0(A)$，且 $\Gamma_0(A)$ 是凸的，因为是所有 $u^{-1}(\operatorname{conv}u(A))$ 的交。再取一次时，每个 $u(\Gamma_0(A))$ 已包含在 $\operatorname{conv}u(A)$ 中，故没有添入新点。若某点不在 $A$ 的闭凸包中，严格分离它的一个连续实线性型已经使它不满足定义。故有最后一个包含。

**b)** 投影到任一有限维空间后可在其中证明。设 $S$ 是所有 $x_\alpha$ 的凸包。在有限维情形，可用归一化的有限部分和看出 $s\in\overline S$。若 $s\notin S$，那么 $s$ 不在 $\overline S$ 的相对内部，因为凸集包含其闭包的相对内部。在仿射包上取过 $s$ 的非恒定支撑仿射型 $h$，归一为 $h(s)=0$、$h(x_\alpha)\ge0$。由可和性和 $\sum_\alpha\lambda_\alpha=1$，有 $\sum_\alpha\lambda_\alpha h(x_\alpha)=0$，且所有权重严格正，故所有 $h(x_\alpha)=0$，与其在仿射包上非恒定矛盾。因此 $s$ 在该凸包中，在所有有限维像中均如此。

**c)** 若 $A$ 紧，则其每个有限维像的凸包紧，故闭。由连续性，$\overline{\operatorname{conv}}A$ 内的点投影后仍属于这些凸包，另一包含在 a) 已证。

**题面 c) 末的 d)。** 对紧凸集 $K$，有限维像 $u(K)$ 是其极点的凸包。由练习 32 b)，每个像的极点都来自 $K$ 的极点。故每个 $x\in K$ 均满足 $u(x)\in\operatorname{conv}u(A)$，从而 $x\in\Gamma_0(A)$。另一包含由 a) 和 $K$ 闭凸得到。

**最后一问（原版 e)）。** 取两两不同的有理数 $q_n\in[0,1]$，并取 $\lambda_n>0$ 且 $\sum_n\lambda_n=1$。逐坐标可和的测度 $\mu=\sum_n\lambda_n\delta_{q_n}$ 由 b) 属于 $\Gamma_0(A)$。它不是有限凸组合，可在某个未被有限组支撑取到的 $q_n$ 处，用一个非负连续函数使其在该点为正且在有限组上为零来区别。另一方面，任取无理数 $t\in[0,1]$，$\delta_t$ 是 $A$ 中点的极限，却不在 $\Gamma_0(A)$。单个连续坐标 $u(\nu)=\nu((\,\cdot-t)^2)$ 已见这一点，因为 $u(\delta_t)=0$，而 $u(A)$ 的所有元素以及其有限凸组合严格正。

---
