## 题面

设 T 为局部紧空间，X 为 T 的局部紧子空间，j 为 X 到 T 中的典则单射。设 $\lambda$ 为 X 上的正测度，使对每个紧集 $K \subset T$，$K \cap X$ 是本质 $\lambda$ -可积的。证明：测度 $\nu = j(\lambda)$ 是 T 上最小的正测度 $\rho$（使 $\rho_{X} = \lambda$），且其支集是 $\lambda$ 的支集在 T 中的闭包。

## 解答

由本节命题 3，假设保证 $j$ 为 $\lambda$-适当映射，且 $\nu_X=\lambda$。若另一正测度 $\rho$ 满足 $\rho_X=\lambda$，则该命题还给出 $\nu=j_*\rho_X=\mathbf1_X\rho\le\rho$，故 $\nu$ 为最小者。

对开集 $G\subset T$，如习题 1 中所证，$\nu(G)=\lambda(G\cap X)$，而此值为正恰当 $G\cap X$ 遇到 $\operatorname{supp}(\lambda)$。因此 $T$ 中不遇到 $\operatorname{supp}(\lambda)$ 的所有开集都为 $\nu$ 零，且任何 $\operatorname{supp}(\lambda)$ 的闭包中点的每个开邻域均为 $\nu$ 正，故
$\operatorname{supp}\nu=\overline{\operatorname{supp}\lambda}^{\,T}$。

---
