## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

我们用 D 表示 C 中以 0 为心、以 1 为半径的开圆盘，用 H $^{2}$ (D) 表示 D 上的哈代空间（EVT, V, p. 7, 例 5）。我们记 T = R/2πZ，并赋以规范化的哈尔测度。设 j 是由下式定义的从 H $^{2}$ (D) 到 L $^{2}$ (T) 的等距：

$$
j (f) (\theta) = \sum_ {n \geqslant 0} \frac {f ^ {(n)} (0)}{n !} e ^ {i n \theta}.
$$

H $^{2}$ (D) 在 $j$ 下的像将记为 H $^{2}$ (T)。

设 $\widetilde{\mathrm{P}}$ 是 $\mathrm{L}^2 (\mathbf{T})$ 的以 $\mathrm{H}^2 (\mathbf{T})$ 为像的正交投影，并设 P 是线性映射 $f\mapsto \widetilde{\mathrm{P}} (f)$，它从 $\mathrm{L}^2 (\mathbf{T})$ 到 $\mathrm{H}^2 (\mathbf{T})$。若 $f$ 是 $\mathrm{L}^{\infty}(\mathbf{T})$ 的一个元素，设 $\mathrm{M}_f$ 是自同态 $g\mapsto fg$，它作用于 $\mathrm{L}^2 (\mathbf{T})$。

证明若 $f$ 是连续函数，则换位子 $\widetilde{\mathrm{P}}\mathrm{M}_f - \mathrm{M}_f\widetilde{\mathrm{P}}$ 是一个紧线性映射。（考虑 $f$ 是三角多项式的特殊情形。）

## 解答

令 $e_n(\theta)=e^{in\theta}$，则 $\widetilde P e_n=\mathbf1_{\{n\ge0\}}e_n$。对 $f=e_k$，
$$
(\widetilde P M_{e_k}-M_{e_k}\widetilde P)e_n
=(\mathbf1_{\{n+k\ge0\}}-\mathbf1_{\{n\ge0\}})e_{n+k}.
$$
只有有限个跨过频率零点的 $n$ 给出非零值，故此算子有限秩。线性组合给出所有三角多项式的情形。对连续 $f$，取三角多项式 $p_j$ 一致逼近，则换位子的差范数至多 $2\|f-p_j\|_\infty$，故所求算子是有限秩算子的范数极限，因而紧。

---
