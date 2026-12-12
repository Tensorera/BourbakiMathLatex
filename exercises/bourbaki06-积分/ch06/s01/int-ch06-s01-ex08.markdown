## 题面

设 $\mathbf{F}$ 是一个 Hausdorff 局部凸空间，$\mathbf{f}$ 是 $\mathbf{T}$ 到 $\mathbf{F}$ 中的标量局部可积映射，使得对每个紧子集 $\mathbf{K}$（$\mathbf{T}$ 中的）都有 $\int_{\mathbf{K}} \mathbf{f} d\mu \in \mathbf{F}$。

**a)** 试证：若 $\mathbf{f}$ 是标量本质可积的，且 $\mathrm{F}$ 是半自反的（或者只需每个对 $\sigma (\mathrm{F},\mathrm{F}^{\prime})$ 的 Cauchy 序列对该拓扑都在 $\mathrm{F}$ 中收敛，当 $\mathrm{T}$ 是无穷远处可数时），则 $\int g\mathbf{f}d\mu \in \mathrm{F}$ 对每个函数 $g\in \mathcal{L}^{\infty}$ 成立。

**b)** 试证：若 F 是拟完备的，且对 F 上每个连续半范数 q 都有 $\int^{\bullet} q(\mathbf{f}(t)) d\mu(t) < +\infty$，则 f 是标量本质可积的，且 $\int g\mathbf{f} d\mu \in F$ 对每个函数 $g \in L^{\infty}$ 成立。

（在两种情形中，都考察 T 的紧子集组成的递增有向集。）

## 解答

先固定紧集 $K$。对可测 $A\subset K$，取递增紧集 $L_j\subset A$ 使 $\mu(A\setminus L_j)\to0$。每个标量测试下，$\int_{L_j}f$ 收敛到 $\int_A f$。在 a 中这些向量弱有界，故在半自反情形有弱紧闭包，唯一可能的弱聚点就是所求积分；弱序列完备的情形直接用弱 Cauchy 性。于是 $K$ 中简单函数的乘积积分在 $F$ 内。将有界可测 $g$ 在 $K$ 上一致逼近为简单函数，沿用同一弱有界 Cauchy 论证，得到 $\int_K gf\in F$。现在令 $K$ 遍历全部紧子集，积分族弱有界，各标量坐标由绝对可积性收敛；半自反性给出 $F$ 中的极限。对无穷远处可数的 $T$ 可以改用递增的可数紧覆盖及弱序列完备性。

在 b 中，对每个连续半范数 $q$，取 $q\circ f$ 的本质可积非负上控制。它首先给出标量本质可积性。由半范数估计，对紧集积分有 $q(\int_L f)\le\int_L^\bullet q(f)$；用差集上的标量积分和同一估计，
$$
q\Big(\int_{L_j}f-\int_{L_i}f\Big)\le\int_{L_j\setminus L_i}^{\bullet}q(f)\qquad(j\ge i).
$$
右端由该上控制的绝对连续性趋于零，故向量列有界且 Cauchy；拟完备性给出 $\int_A f\in F$。在 $K$ 上对简单函数的积分有同样的估计，故一致逼近有界 $g$ 时积分亦收敛于 $F$。最后对紧集的有向网，差的 $q$ 由 $\|g\|_\infty$ 乘上 $q(f)$ 的上控制在相应紧集之外的积分控制。每个此种尾积分趋于零，故这也是有界 Cauchy 网，极限的各标量坐标即 $\int gf\,d\mu$。

---
