## 题面

**a)** 设 $\mathbf{K}$ 是 Hausdorff 局部凸空间 $\mathbf{E}$ 的一个紧凸子集，$\mu$ 是 $\mathbf{K}$ 上质量为 1 的一个正测度，$\mathbf{b}_{\mu}$ 是它的重心。试证：对每个正函数 $f$ （$\mathbf{K}$ 上的、凹的下半连续者），有 $f(\mathbf{b}_{\mu}) \geqslant \int^{*} f d\mu$ 。（注意 $f$ 有界（TVS, II, §2 习题 32），因而 $-f$ 是 $\mu$ -可积的。）由此推出：若 $f$ 是 $\mathbf{K}$ 上既凸又凹的下半连续（或上半连续）函数，则 $\int f d\mu = f(\mathbf{b}_{\mu})$ 。

**b)** 设 I 是 R 中的区间 $[0,1]$ ，K 是 $\mathcal{M}_{+}(I)$ 中由总质量为 1 的正测度所组成的子集，它对淡拓扑是凸的且紧的，并设 $j: x \mapsto \varepsilon_{x}$ 是 I 到 K 中的典范单射，它是 I 到 K 的一个子空间上的同胚。对每个测度 $\nu \in K$ ，令 $g(\nu) = \sum_{x \in I} \nu(\{x\})$ ；这是一个

在 K 中既凸又凹的函数；此外，若 $g_{n}(\nu)$ 是对 I 的至多含 n 个元素的所有有限子集 A 取的诸 $\nu(A)$ 的上确界，则 $g_{n}$ 在 K 上上半连续，且 $g(\nu) = \lim_{n \to \infty} g_{n}(\nu)$ 对每个 $\nu \in K$ 成立，因此 g 对 K 上每个测度 $\lambda$ 都是 $\lambda$ -可积的。设 $\mu$ 是 K 上满足 $\int f d\mu = \int_{\mathrm{I}} f(j(x)) dx$ （对 $f \in \mathcal{K}(\mathrm{X}; \mathbf{R})$ ）的测度，它是正的且总质量为 1；试证 $\mathbf{b}_{\mu}$ 是 I 上的 Lebesgue 测度，且 $\int g d\mu \neq g(\mathbf{b}_{\mu})$ 。

## 解答

**a)** 非负、有限的下半连续凹函数 $f$ 在 $K$ 上有界。事实上，闭集 $\{f\le n\}$ 覆盖 $K$，由 Baire 定理某一个含有相对内点 $x_0$。紧性给出充分小的 $t>0$，使 $(1-t)x_0+tK$ 都落入该内点邻域。凹性及 $f(x_0)\ge0$ 就给出 $tf\le n$。

取任意连续函数 $u\le f$ 和 $\varepsilon>0$。对每个 $x\in K$，由 $f$ 的下半连续性及 $u$ 的连续性，选取 $x$ 的凸邻域 $V_x$，使 $\overline V_x\cap K$ 上有 $f\ge u(x)-\varepsilon$ 且 $|u-u(x)|\le\varepsilon$。从 $V_x\cap K$ 中取有限覆盖并逐次作差，得到 Borel 分割 $B_i\subset V_{x_i}$。对正质量部分 $\mu_i=\mu(B_i)$，令 $b_i$ 是归一化限制测度的重心。由闭凸性，$b_i\in\overline V_{x_i}\cap K$；且 $b_\mu=\sum_i\mu_i b_i$。故
$$
f(b_\mu)\ge\sum_i\mu_i f(b_i)\ge\sum_i\mu_i(u(x_i)-\varepsilon)\ge\int u\,d\mu-2\varepsilon.
$$
令 $\varepsilon\downarrow0$，再对连续下界 $u$ 取上确界，便得所求，因为下半连续函数的积分由这些连续下界给出。

若 $f$ 既凸又凹且下半连续，则其在紧集上有下界，平移后可用刚证的不等式。另一方面，其凸性和下半连续性给出通常的 Jensen 下界：以仿射连续下界逼近 $f$ 在重心处的值，这是对闭凸上图作分离的结果。合起来即等号。上半连续时改用 $-f$。

**b)** 原子总质量对非负线性组合可加且齐次，因此 $g$ 为仿射函数。把至多 $n$ 个点组成的集合用 $I^n$ 中允许重复的点来表示。映射
$$
(\nu,x_1,\ldots,x_n)\longmapsto\nu(\{x_1,\ldots,x_n\})
$$
联合上半连续。给定右方值以上的界，先由外正则性取包含这有限集的开集 $U$，使 $\nu(U)$ 仍小于该界。取连续 $0\le v\le1$ 支于 $U$，在各 $x_i$ 的某闭邻域上等于 $1$。当各点仍在这些邻域内，且 $\nu'(v)$ 与 $\nu(v)$ 足够接近时，$\nu'$ 对各点组成之集的质量不超过 $\nu'(v)$，遂得所称上半连续性。对紧参数空间 $I^n$ 取最大值，仍上半连续，故 $g_n$ 上半连续。$g_n\uparrow g$，所以 $g$ 为有界 Borel 函数，可对每个 Radon 测度积分。

题中的 $\mu$ 是 Lebesgue 测度经 $j$ 的像。对任意 $v\in C(I)$，连续线性坐标 $\nu\mapsto\nu(v)$ 在 $b_\mu$ 的值为 $\int_I j(x)(v)\,dx=\int_Iv\,dx$，故 $b_\mu$ 是 Lebesgue 测度。$g(b_\mu)=0$，但 $g(j(x))=1$，所以 $\int g\,d\mu=1$。

---
