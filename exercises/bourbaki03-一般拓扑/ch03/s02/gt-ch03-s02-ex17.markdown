## 题面

\* 设 G 是 N 到 Q 中的映射 $n \to f(n)$ （使得 $\lim_{n \to \infty} f(n)$ 在 R 中存在）组成的加法群。对每个 $\alpha > 0$ ，设 $V_{\alpha}$ 是 $f \in G$ （满足 $|f(n)| < \alpha$ ，对一切 $n \in \mathbb{N}$ ）组成的集合。试证诸 $V_{\alpha}$ 满足公理 $(GV_{I})$ 与 $(GV_{II})$ ，且带由诸 $V_{\alpha}$ 所定义的拓扑，群 G 是豪斯多夫的且全不连通。设 H 是所有 $f \in G$ （满足 $\lim_{n \to \infty} f(n) = 0$ ）组成的子群。试证 H 是闭的，且 G/H 同构于 R ，因而是连通的。 *

## 解答

有 $V_{\alpha/2}+V_{\alpha/2}\subset V_\alpha$，且 $-V_\alpha=V_\alpha$。由于 $G$ 交换，故得到群拓扑。它就是上确界距离 $d(f,g)=\sup_n|f(n)-g(n)|$ 的拓扑：严格小于 $\alpha$ 的上确界球含于 $V_\alpha$，而 $V_{\alpha/2}$ 含于前者。因此它 Hausdorff。若两序列不同，某个有理坐标不同，用介于两值间的无理数所得的开闭分割，经连续的坐标映射拉回，即可分离它们。这说明 $G$ 全不连通。

取极限的同态 $L:G\to\mathbb R$ 满射，因为每个实数都是一个有理数列的极限。又 $|L(f)|\le\sup_n|f(n)|$，故连续且 $H=\ker L$ 闭。对每个 $|t|<\alpha$，取均在 $(-\alpha,\alpha)$ 内的有理数列趋于 $t$，得到 $t\in L(V_\alpha)$。因此 $L$ 把单位元邻域送到邻域，平移后知它为开映射。诱导的 $G/H\to\mathbb R$ 是连续开群同构，故商连通。

---
