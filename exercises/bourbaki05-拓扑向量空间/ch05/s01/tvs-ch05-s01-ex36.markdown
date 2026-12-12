## 题面

\* 记号与习题 35 中的相同。

**a)** 设 $a$ 是 $\mathbf{E}$ 中范数为 1 的向量，$\mathrm{K}_{\varepsilon}$ 是所有 $x \in \mathbf{S}$（满足 $|\langle x|a\rangle| \leqslant \sin \varepsilon$）组成的集，$\mathrm{L}_{\varepsilon}$ 是所有 $x \in \mathbf{S}$（满足 $d(x, \mathrm{S}_a) \geqslant \varepsilon$）组成的集（其中 $\mathrm{S}_a$ 是 $\mathbf{S}$ 中所有正交于 $a$ 的点组成的集）。证明：对足够小的 $\varepsilon > 0$，我们有 $m(\mathrm{K}_{\varepsilon}) \geqslant 4e^{-n\varepsilon^2 / 2}$ 与 $m(\mathrm{L}_{\varepsilon}) \leqslant 4e^{-n\varepsilon^2 / 2}$（注意测度 $m$ 在映射 $x \mapsto \langle x|a\rangle$（从 $\mathbf{S}$ 到区间 $[-1, 1]$（$\mathbf{R}$ 的）中）下的像形如 $c_n(1 - t^2)^{(n-3)/2}dt$，其中 $c_n > 0$ 为适当的常数）。

**b)** 设 f 是从 S 到 R 中的连续映射，$\mathbf{M}(f)$ 是一个实数，使得所有 $x \in S$（对之 $f(x) \leqslant \mathbf{M}(f)$（相应地 $f(x) \geqslant \mathbf{M}(f)$）者）组成的集对 m 有测度 $\geqslant \frac{1}{2}$。设 B 是所有 $x \in S$（满足 $f(x) = \mathbf{M}(f)$）组成的集。由 a) 推出：对每个足够小的 $\varepsilon > 0$，所有 $x \in S$（满足 $d(x, B) \geqslant \varepsilon$）组成的集对 m 的测度至多等于 $4e^{-n\varepsilon^{2}/2}$。

**c)** 对每个 $\varepsilon > 0$，令 $h(n, \varepsilon)$ 为最小的整数 $h \geqslant 1$，对它存在 S 中的点 $x_1, \ldots, x_h$ 使得 $S = \bigcup_{i=1}^{h} B(x_i, \varepsilon)$；证明 $\lim_{\varepsilon \to 0} (\log h(n, \varepsilon)) / |\log \varepsilon| = n$。

**d)** 回顾 E 是维数 n 的实希尔伯特空间。设 k 是一个正整数，$\varepsilon$、$\varepsilon'$ 是两个严格正的数，满足 $4h(k, \varepsilon) < e^{n\varepsilon'^{2}/2}$。设 f 是从 S 到 R 中的映射，使得对 S 中所有 x, y 有 $|f(x) - f(y)| \leqslant \|x - y\|$，并设 $\mathbf{M}(f)$ 是满足 b) 中所述关系的实数。证明：存在 E 的一个维数为 k 的向量子空间 F，满足下列条件：对每个 $x \in F \cap S$，存在 $F \cap S$ 中的一点 y，使得 $\|x - y\| < \varepsilon$ 且 $|f(y) - \mathbf{M}(f)| \leqslant \varepsilon'$。

## 解答

**a)** 第一条下界应为 $m(K_\varepsilon)\ge1-4e^{-n\varepsilon^2/2}$，因为当 $\varepsilon\downarrow0$ 时原右边趋于 $4$。令 $G_1,\ldots,G_n$ 为独立标准高斯，方向 $G/\|G\|$ 均匀。对 $0<\varepsilon<\pi/2$，纬度绝对值至少 $\varepsilon$ 等价于 $|G_1|\ge\tan\varepsilon\,(\sum_{j>1}G_j^2)^{1/2}$。高斯尾界 $\Pr(|G_1|\ge s)\le e^{-s^2/2}$ 可将积分从 $s$ 平移到零、舍去交叉项得到。对其余坐标取平均，得上界 $(\cos\varepsilon)^{n-1}$。因 $\log\cos\varepsilon\le-\varepsilon^2/2$ 且 $e^{\pi^2/8}<4$，得到所需。$K_\varepsilon$ 是球面带，测度为尾部的补数（边界零测），即得校正的下界。$\varepsilon\ge\pi/2$ 的尾部零测。

**b)** 中位数的两个闭次水平集与超水平集各有质量至少 $1/2$。若 $f(x)>M$，它到 $\{f\le M\}$ 的距离就是到 $\{f=M\}$ 的距离，因为沿到前一集合的最短弧须经过水平集；对另一侧同理。习题 35 的等周结论说明每个半球质量的集合的膨胀补集至多是相应半球的膨胀补集。两个方向相加后至多为赤道带的补数，因此用 a) 得界。非严格距离阈值可先用略小的 $\varepsilon$ 再取极限。

**c)** 指数是球面的维数 $n-1$。小帽的测度与 $\varepsilon^{n-1}$ 同阶，由极坐标测度 $\sin^{n-2}t\,dt$ 的积分得到。覆盖所需球数至少是此质量的倒数；取极大的 $\varepsilon$ 分离集时，半径 $\varepsilon/2$ 的帽内点不交，而半径 $\varepsilon$ 的帽能覆盖，给同阶上界。取对数得极限 $n-1$；$n=1$ 的球面为两点，对小半径为常数，极限同为 $0$。

**d)** 应假定 $k\le n$，否则无所求子空间。先在固定 $k$ 维子空间的球面取 $h(k,\varepsilon)$ 个覆盖点，再一起施以随机 Haar 正交变换。每个覆盖点在全球面均匀。若点的 $|f-M|>\varepsilon'$，由 Lipschitz 界知到中位水平集的球面距离至少 $\varepsilon'$，故 b) 的概率上界适用。并合估计表明由题设的严格不等式，有一次旋转令所有覆盖点皆满足 $|f-M|\le\varepsilon'$。取旋转后的子空间为 $F$；每点与某覆盖点的弦长严格小于其非零弧长，若本身是覆盖点则距离为零，故得到题定严格邻近。

---
