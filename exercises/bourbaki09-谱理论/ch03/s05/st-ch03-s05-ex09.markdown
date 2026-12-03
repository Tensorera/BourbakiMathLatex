## 题面

在下面的习题中，当 E 是巴拿赫空间时，我们用 $\mathcal{C}alk(E)$ 表示卡尔金代数 $\mathcal{L}(E)/\mathcal{L}^{c}(E)$ 。用 $\pi$ 表示从 $\mathcal{L}(E)$ 到 $\mathcal{C}alk(E)$ 上的典范投影 。

若 E 是复希尔伯特空间，我们给 $\mathcal{C}alk(\mathrm{E})$ 赋以由 $\mathcal{L}(\mathrm{E})$ 的对合经取商而诱导的对合。

设 B 是无穷维巴拿赫空间。用 E 表示 B 的强对偶，用 F 表示赋以拓扑 $\sigma(\mathrm{B}^{\prime},\mathrm{B})$ 的 B 的对偶。证明：存在从 E 到 F 中的连续双射线性映射 u，以及从 E 到 F 中的紧线性映射 h，使得 $u + h$ 有无穷维的余核。

## 解答

取 $u$ 为同一个底层向量空间上的典范恒等映射 $B'_{\|\cdot\|}\to B'_{\sigma(B',B)}$。它连续且双射。它又是紧映射，因为强对偶范数的单位球在弱星拓扑下由 Banach–Alaoglu 定理紧。于是取 $h=-u$，仍然紧，而 $u+h=0$。其余核是 $B'$，由 Hahn–Banach 定理在 $B$ 无限维时亦为无限维。

---
