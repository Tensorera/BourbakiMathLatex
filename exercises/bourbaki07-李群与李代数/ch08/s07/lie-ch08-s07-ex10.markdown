## 题面

**第 10 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 $\Gamma$ 为 $P$ 的包含 $Q$ 的子群。这样的子群在 $W$ 下稳定。

**a)** 证明若 $\lambda \in \mathrm{P}_{++} \cap \Gamma$，则 $\operatorname{E}(\lambda)$ 的每个权都属于 $\Gamma$。

**b)** 令 $\mathrm{R}_{\Gamma}(\mathfrak{g})$ 为 $\mathrm{R}(\mathfrak{g})$ 的子群，其基为 $[\lambda]$，其中 $\lambda \in \mathrm{P}_{++} \cap \Gamma$。若 $\mathrm{E}$ 是 $\mathfrak{g}$-模，则 $[\mathrm{E}] \in \mathrm{R}_{\Gamma}(\mathfrak{g})$ 当且仅当 $\mathrm{E}$ 的权属于 $\Gamma$。推出 $\mathrm{R}_{\Gamma}(\mathfrak{g})$ 是 $\mathrm{R}(\mathfrak{g})$ 的子环。

**c)** 证明同态 $\operatorname{ch} : \mathrm{R}_{\Gamma}(\mathfrak{g}) \to \mathbf{Z}[\Gamma]$ 是从 $\mathrm{R}_{\Gamma}(\mathfrak{g})$ 到 $\mathbf{Z}[\Gamma]$ 中由 W 不变元素组成的子环的同构。（使用定理2 (ii)。）

$d$ ) 具体描述 $\mathrm{R}(\mathfrak{g})$ 和 $\mathrm{R}_{\Gamma}(\mathfrak{g})$：当 $\mathfrak{g} = \mathfrak{sl}(2,k)$ 且 $\Gamma = \mathrm{Q}$ 时。

## 解答

反射 $s_\alpha$ 改变一个权一个 $Q$ 中的向量，所以稳定 $\Gamma$。

**a)** 所有权与最高权模 $Q$ 同余。

**b)** 分解为单模，充分性由 a)；必要性因每个出现在模中的最高权本身就是权。张量积的权为两个因子的权之和，故给出子环。

**c)** $\mathrm{ch}$ 把 $R(\mathfrak g)$ 同构到 $\mathbf Z[P]^W$。Weyl 轨道和按所在的 $P/Q$ 陪集分次，最高权角色也在同一陪集内，且在轨道和基下为单位三角展开。所以限制同构到 $\mathbf Z[\Gamma]^W$。

**d)** 置 $z=e^\omega$。全环为对称 Laurent 多项式环 $\mathbf Z[z+z^{-1}]$。根格部分为 $\mathbf Z[z^2+z^{-2}]=\mathbf Z[(z+z^{-1})^2]$。

---
