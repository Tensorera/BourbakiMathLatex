## 题面

对每个数 $p$（满足 $0 < p < 1$），用 $\mathcal{L}_F^p$ 表示可测映射 $\mathbf{f}$（$X$ 到 Banach 空间 $F$ 中的，满足 $N sub p(\mathbf{f}) < +\infty$）组成的集。

**a)** 证明 $\mathcal{L}_{\mathrm{F}}^{p}$ 是向量空间，且若用 $\mathrm{B}_a$ 表示由 $\mathbf{f} \in \mathcal{L}_{\mathrm{F}}^{p}$（满足 $\mathrm{N}_p(\mathbf{f}) \leqslant a$）组成的集，则诸 $\mathrm{B}_a$（当 $a$ 跑遍数 $>0$ 的集时）构成 $\mathcal{L}_{\mathrm{F}}^{p}$ 的与向量空间结构相容的可度量化拓扑的 0 的基本邻域系。

**b)** 证明映射 $\mathbf{f} \mapsto |\mathbf{f}|^{p-1} \cdot \mathbf{f}$ 是 $\mathcal{L}_{\mathrm{F}}^{p}$ 到 $\mathcal{L}_{\mathrm{F}}^{1}$ 上的一致连续映射，且其逆映射在 $\mathcal{L}_{\mathrm{F}}^{1}$ 的每个有界子集上一致连续（参见习题 10）。由此推出空间 $\mathcal{L}_{\mathrm{F}}^{p}$ 完备，且 $\mathcal{H}_{\mathrm{F}}(\mathrm{X})$ 在 $\mathcal{L}_{\mathrm{F}}^{p}$ 中稠密。

**c)** 若测度 $\mu$ 有界，则 $\mathcal{L}_{\mathrm{F}}^{1} \subset \mathcal{L}_{\mathrm{F}}^{p}$，且平均收敛拓扑细于 $\mathcal{L}_{\mathrm{F}}^{1}$ 上由 $\mathcal{L}_{\mathrm{F}}^{p}$ 的拓扑诱导出的拓扑。

**d)** 取 $\mu$ 为 $X = [0,1]$ 上的 Lebesgue 测度。证明对每个连续函数 $f \geqslant 0$，存在一个分解 $f = \frac{1}{2}(f_1 + f_2)$，其中 $f_1$ 与 $f_2$ 是两个函数 $\geqslant 0$（$\mathcal{L}^p$ 中的），满足 $\mathrm{N}_p(f_1) = \mathrm{N}_p(f_2) = 2^{1 - (1/p)}\mathrm{N}_p(f)$。由此推出，在 $\mathcal{L}^p$ 中，每个邻域 $\mathrm{B}_a$ 的闭凸包都是整个空间 $\mathcal{L}^p$，因而 $\mathcal{L}^p$ 上每个连续线性形式恒等于零。

## 解答

**a)** 由 $0<p<1$ 有 $(u+v)^p\le u^p+v^p$，故空间对加法封闭，且 $d(\mathbf f,\mathbf g)=N_p(\mathbf f-\mathbf g)^p$ 满足三角不等式。齐次性给出对数乘封闭。$d$ 的球给出的邻域正是题述邻域；加法由三角不等式连续，数乘由
$$
N_p(a\mathbf f-b\mathbf g)^p
\le |a|^pN_p(\mathbf f-\mathbf g)^p+|a-b|^pN_p(\mathbf g)^p
$$
连续。若保留逐点不同但几乎处处相等的函数，$d$ 是伪距离；模可忽略函数后才是距离。

**b)** 以习题 10 的 $1/p>1$ 替代该题的指数，得到互逆的径向映射 $T_p$ 与 $T_{1/p}$，前者从 $\mathcal L_F^p$ 到 $\mathcal L_F^1$ 一致连续，后者在 $N_1$ 有界子集上一致连续。$d$-Cauchy 序列的像在 $L^1$ 中为 Cauchy，因而有极限。对该有界序列和极限使用逆映射的一致连续性，得到原序列收敛。$T_s$ 把 $\mathcal H_F(X)$ 映入自身，因为径向映射连续、把零映为零，且保持紧支集。由 $\mathcal H_F(X)$ 在 $\mathcal L_F^1$ 中稠密以及逆映射连续，得 $\mathcal H_F(X)$ 在 $\mathcal L_F^p$ 中稠密。

**c)** 有限测度下用指数 $1/p$ 和 $1/(1-p)$ 的 Hölder 不等式得 $N_p(\mathbf f)\le |\mu|(X)^{1/p-1}N_1(\mathbf f)$，同时给出所求包含与连续性。

**d)** 取 $t$ 使得 $\int_0^t f^p=\frac12\int_0^1 f^p$，这由原函数的连续性保证。对由 $t$ 分成的两段 $J_i$，取 $f_i=2f\mathbf1_{J_i}$，即有题述等式与范数。更一般地，对任意 $f\in\mathcal L^p$，用连续函数 $t\mapsto\int_0^t|f|^p$ 将区间分为 $m$ 个积分相等的部分 $J_i$。则 $f$ 为 $m f\mathbf1_{J_i}$ 的平均，每一个的 $p$ 范数为 $m^{1-1/p}N_p(f)$，随 $m\to\infty$ 趋于零。因此 $B_a$ 的凸包已是整个空间。连续线性泛函在某个 $B_a$ 上有界，因而由线性在全空间有界，只能为零。

---
