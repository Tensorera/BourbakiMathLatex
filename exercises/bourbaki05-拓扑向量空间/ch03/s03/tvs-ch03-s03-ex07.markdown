## 题面

设 $\mathrm{E}$ 、$\mathrm{F}_1$ 、$\mathrm{F}_2$ 是三个拓扑向量空间，$f$ 是从 $\mathrm{F}_1$ 到 $\mathrm{F}_2$ 中的一个连续线性映射，$\mathfrak{S}$ 是 $\mathrm{E}$ 的有界子集的一个集；证明 $u \mapsto f \circ u$ 是从 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E};\mathrm{F}_1)$ 到 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E};\mathrm{F}_2)$ 中的一个连续线性映射。

## 解答

线性显然。给定 $F_2$ 的零邻域 $V$，取 $F_1$ 的零邻域 $W$ 使 $f(W)\subset V$。对任一 $B\in\mathfrak S$，若 $u(B)\subset W$，则 $(f\circ u)(B)\subset V$。对有限多个控制条件取交，即得连续性。

---
