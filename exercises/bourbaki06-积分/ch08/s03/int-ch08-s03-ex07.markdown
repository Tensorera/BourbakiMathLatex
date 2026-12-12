## 题面

设 $G$ 为局部紧群。

**a)** 证明：若正测度 $\mu \in \mathcal{C}'(\mathrm{G})$ 在 $\mathcal{C}'(\mathrm{G})$ 中有一个作为正测度的逆，则 $\mu$ 必是点测度。

**b)** 取 G 为有限群 $\mathbf{Z}/2\mathbf{Z}$ ，给出一个非点测度 $\mu \in \mathcal{M}(\mathbf{G})$ 的例子，它在 $\mathcal{M}(\mathbf{G})$ 中可逆。

## 解答

**a)** 若 $\mu,\nu\ge0$ 且 $\mu*\nu=\varepsilon_e$，则任取 $x\in\operatorname{supp}\mu$、$y\in\operatorname{supp}\nu$，有 $xy\in\operatorname{supp}(\mu*\nu)$：乘积的任一邻域包含形如 $UV$ 的邻域积，两因子对相应邻域的测度都正。因此 $xy=e$。固定一个 $y$，可知 $\mu$ 的支集为单点 $y^{-1}$，故为点测度的正倍。

**b)** 以 $a$ 表示非平凡元。取 $\mu=2\varepsilon_e+\varepsilon_a$，其逆为 $(2\varepsilon_e-\varepsilon_a)/3$，由 $a^2=e$ 直接验证。

---
