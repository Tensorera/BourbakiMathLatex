## 题面

**a)** 在 Banach 空间 F 中，设 a 与 b 是两个向量，满足 $|a| = |b| = 1$。证明对每个数 t（满足 $0 \leqslant t \leqslant 1$）以及每个 p（满足 $1 \leqslant p < +\infty$），

$$
| \mathbf {a} - t \mathbf {b} | ^ {p} \leqslant 2 ^ {p} | \mathbf {a} - t ^ {p} \mathbf {b} |\tag{1}
$$

$$
| \mathbf {a} - t ^ {p} \mathbf {b} | \leqslant 3 p | \mathbf {a} - t \mathbf {b} |\tag{2}
$$

（把 $\mathbf{a} - t^{p}\mathbf{b}$ 表示为 $\mathbf{a} - tb$ 与 $\mathbf{a} - \mathbf{b}$ 的线性组合，并注意对 $0\leqslant p\leqslant 1$，有 $|\mathbf{a} - pb|\geqslant 1 - p$ 与 $|\mathbf{a} - \mathbf{b}|\leqslant 2|\mathbf{a} - pb|)$）。由此推出，若 $\mathbf{y}$ 与 $\mathbf{z}$ 是 $\mathbb{F}$ 中任意两个向量，则

$$
\left| \mathbf {y} - \mathbf {z} \right| ^ {p} \leqslant 2 ^ {p} \left| \left| \mathbf {y} \right| ^ {p - 1} \cdot \mathbf {y} - \left| \mathbf {z} \right| ^ {p - 1} \cdot \mathbf {z} \right|\tag{3}
$$

$$
\left| | \mathbf {y} | ^ {p - 1} \cdot \mathbf {y} - | \mathbf {z} | ^ {p - 1} \cdot \mathbf {z} \right| \leqslant 3 p | \mathbf {y} - \mathbf {z} | (| \mathbf {y} | + | \mathbf {z} |) ^ {p - 1}.\tag{4}
$$

**b)** 证明映射 $\mathbf{f} \mapsto |\mathbf{f}|^{(1/p)-1} \cdot \mathbf{f}$ 是 $\mathcal{L}_{\mathrm{F}}^{1}$ 到 $\mathcal{L}_{\mathrm{F}}^{p}$ 上的一致连续双射（利用不等式 (3)）。

**c)** 证明映射 $\mathbf{f} \mapsto |\mathbf{f}|^{p-1} \cdot \mathbf{f}$（$\mathcal{L}_{\mathrm{F}}^{p}$ 到 $\mathcal{L}_{\mathrm{F}}^{1}$ 上的）在空间 $\mathcal{L}_{\mathrm{F}}^{p}$ 的每个有界子集上一致连续（利用不等式 (4) 与 Hölder 不等式）。由此推出拓扑空间 $\mathcal{L}_{\mathrm{F}}^{1}$ 与 $\mathcal{L}_{\mathrm{F}}^{p}$ 同胚。

## 解答

**a)** 记 $D_s=|\mathbf a-s\mathbf b|$，则 $D_s\ge1-s$，且 $|\mathbf a-\mathbf b|\le D_s+(1-s)\le2D_s$。因为 $t^p\le t\le1$，向量 $\mathbf a-t\mathbf b$ 是 $\mathbf a-t^p\mathbf b$ 与 $\mathbf a-\mathbf b$ 的凸组合，所以 $D_t\le2D_{t^p}$。又 $D_t\le2$，从而 $D_t^p\le 2^{p-1}D_t\le2^pD_{t^p}$。另一方面，$1-t^p\le p(1-t)$，故 $D_{t^p}\le D_t+(t-t^p)\le(1+p)D_t\le3pD_t$。

若 $|\mathbf y|\ge|\mathbf z|>0$，令 $\mathbf a=\mathbf y/|\mathbf y|,\ \mathbf b=\mathbf z/|\mathbf z|,\ t=|\mathbf z|/|\mathbf y|$，乘以上述各式中的 $|\mathbf y|^p$ 就得 (3)、(4)（在 (4) 中把 $|\mathbf y|^{p-1}$ 放宽为 $(|\mathbf y|+|\mathbf z|)^{p-1}$）。交换两向量处理另一种次序，零向量的情形直接成立。

**b)** 定义 $T_s(v)=|v|^{s-1}v$ 且 $T_s(0)=0$。它是连续的，$T_{1/p}$ 与 $T_p$ 互逆，且 $|T_s(v)|=|v|^s$。因此可测性、映射到所称空间以及双射性均成立。对 $\mathbf f,\mathbf g\in\mathcal L_F^1$，将 (3) 用于 $T_{1/p}(\mathbf f),T_{1/p}(\mathbf g)$ 并积分，得
$$
N_p(T_{1/p}(\mathbf f)-T_{1/p}(\mathbf g))^p\le2^pN_1(\mathbf f-\mathbf g).
$$
这证明一致连续性。

**c)** $p=1$ 时是恒等映射。若 $p>1$，由 (4) 和 Hölder，
$$
N_1(T_p(\mathbf f)-T_p(\mathbf g))
\le3p\, N_p(\mathbf f-\mathbf g)(N_p(\mathbf f)+N_p(\mathbf g))^{p-1}.
$$
在每个界集上一致连续，故 $T_p$ 连续并与 b) 的双射互为连续逆映射。

---
