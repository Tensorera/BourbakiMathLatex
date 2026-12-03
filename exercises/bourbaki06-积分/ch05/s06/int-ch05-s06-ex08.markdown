## 题面

设 T 为紧空间，μ 为 T 上总质量为 1 的弥散正测度。

**a)** 证明存在一个连续映射 $\pi$（从 T 到 E = {}0,1{} 上），使 $\mu$ 在 $\pi$ 下的像是 E 上的 Lebesgue 测度 $\lambda$。（按 Urysohn 定理（GT, IX, §4, 定理 1）证明的方式进行：对每个 $t$（其中 $0 \leqslant t \leqslant 1$），定义一个开集 $\mathrm{U}(t) \subset \mathrm{T}$（对 $\mu$ 可求积（Ch. IV, §5, 习题 17）），使 $\mathrm{U}(0) = \varnothing$，$\mathrm{U}(1) = \mathrm{T}$，$\overline{\mathrm{U}(t)} \subset \mathrm{U}(t')$（当 $t < t'$ 时），最后 $\mu(\mathrm{U}(t)) = t$；利用 §5 的习题 7 证明：若 V、W 为 T 中两个可求积开集，使 $\overline{\mathrm{V}} \subset \mathrm{W}$ 且 $\mu(\mathrm{V}) < \mu(\mathrm{W})$，则存在一个可求积开集 U 使 $\overline{\mathrm{V}} \subset \mathrm{U} \subset \overline{\mathrm{U}} \subset \mathrm{W}$ 且使

$$
\frac {1}{3} \mu (\mathrm{W-V}) \leqslant \mu (\mathrm{U-V}) \leqslant \frac {2}{3} \mu (\mathrm{W-V}).
$$

最后，应用习题 5 a)）。

**b)** 由 a) 推出：存在 T 的不是 $\mu$ -可测的子集（Ch. IV, §4, 习题 8）；存在 $\mathcal{L}^{p}(\mathrm{T},\mu)$ 中的序列，它 p 阶平均收敛于 0 但在 T 的任何点都不收敛于 0（$1 \leqslant p < +\infty$；Ch. IV, §3, 习题 1）；还存在序列 $(f_{n})$，使 $(\widetilde{f}_{n})$ 对 $\mathrm{L}^{p}(\mathrm{T},\mu)$ 的弱化拓扑收敛于 0 但不依测度收敛于 0（§5, 习题 19）。

**c)** 再假设 T 可度量化。证明存在 T 的 $\mu$ -可忽略子集 N、E 的 $\lambda$ -可忽略子集 M，以及 E−M 到 T−N 上的一个同胚 $\pi$，使得：若把 $\pi$（任意地）延拓为 E 到 T 中的一个映射 $\varphi$，并把 $\pi^{-1}$ 延拓为 T 到 E 中的一个映射 $\psi$，则 $\varphi(\lambda)=\mu$ 且 $\psi(\mu)=\lambda$。（利用 Ch. IV, §5 的习题 17 证明：对每个整数 n > 0，存在 T 的一个有限分割，由一个 $\mu$ -可忽略集以及一些可求积开集组成，其直径 $\leqslant1/n$（对与 T 的拓扑相容的度量而言）且测度 $\leqslant1/n$。递归地进行，然后通过取极限，由此推出存在 E−D 到 T 中的一个连续映射 f，其中 D 是 E 的可数子集，使 $f(\lambda)=\mu$；证明可以做到使 f 是 E−D 到 T 中一个测度为 1 的子集上的同胚（参见 §8, 习题 14）。）

## 解答

---
