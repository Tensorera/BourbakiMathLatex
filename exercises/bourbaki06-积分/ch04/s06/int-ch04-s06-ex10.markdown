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

---
