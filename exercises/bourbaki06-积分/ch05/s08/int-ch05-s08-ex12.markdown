## 题面

设 $\mathrm{T}_i$（$1 \leqslant i \leqslant n$）为 $n$ 个局部紧空间，$\mu_i$ 为 $\mathrm{T}_i$ 上的正测度（$1 \leqslant i \leqslant n$）。对每个指标 $i$，用 $\mathrm{E}_i$ 表示乘积 $\prod_{j \neq i} \mathrm{T}_j$；设 $f_i$

为函数 $\geqslant 0$（在 $\mathrm{T} = \prod_{i=1}^{n} \mathrm{T}_i$ 上），关于 $\mu = \bigotimes_{i=1}^{n} \mu_i$ 可测且不依赖

于 $t_{i}$；证明：若对 $1 \leqslant k \leqslant n$，函数 $f_{k}^{n-1}$ 关于测度 $\mu_{1} \otimes \cdots \otimes \mu_{k-1} \otimes \mu_{k+1} \otimes \cdots \otimes \mu_{n}$ 可积，则 $f_{1}f_{2} \cdots f_{n}$ 是 $\mu$ -可积的，且

$$
\int f _ {1} f _ {2} \dots f _ {n} d \mu_ {1} d \mu_ {2} \dots d \mu_ {n} \leqslant \left(\prod_ {k = 1} ^ {n} \mathrm{J} _ {k}\right) ^ {1 / (n - 1)}
$$

其中，对每个指标 k，令 $J_{k}=\int f_{k}^{n-1}d\mu_{1}\cdots d\mu_{k-1}d\mu_{k+1}\cdots d\mu_{n}$（对 n 作归纳，应用 Lebesgue--Fubini 定理与 Hölder 不等式）。

由此推出：若 A 是 T 的 $\mu$ -可测子集，$A_{i}$ 是它在 $E_{i}$ 上的投影，且 $A_{i}$ 可积并具有测度 $m_{i}$（关于测度 $\bigotimes_{j\neq i}\mu_{j}$，在 $E_{i}$ 上），则 A 是

$\mu$ -可积的，且

$$
\mu (\mathrm{A}) \leqslant (m _ {1} m _ {2} \dots m _ {n}) ^ {1 / (n - 1)}.
$$

考察这两个不等式中取等号的情形。

推广到下述情形：不考察 $n$ 个由 $n - 1$ 个 $\mathrm{T}_i$ 作成的乘积，而是考察 $\binom{n}{p}$ 个由 $p$ 个 $\mathrm{T}_i$ 作成的乘积，并且在 $\mathrm{T}$ 上积分 $\binom{n}{p}$ 个函数 $\geqslant 0$ 的乘积，其中每个函数只依赖 $p$ 个变量 $t_i$。例如，若 $\mathrm{F}_{ij} = \mathrm{T}_i \times \mathrm{T}_j (i < j)$ 且 $f_{ij}$ 只依赖变量 $t_i$ 与 $t_j$，证明

$$
\int \left(\prod_ {i <   j} f _ {i j}\right) d \mu_ {1} d \mu_ {2} \dots d \mu_ {n} \leqslant \left(\prod_ {i <   j} \int f _ {i j} ^ {n - 1} d \mu_ {i} d \mu_ {j}\right) ^ {1 / (n - 1)}.
$$

## 解答

设 $n\ge2$。先证明更一般的式子。对每个 $p$ 元指标集 $S$ 给定 $f_S\ge0$，只依赖 $S$ 中的坐标。令 $r=\binom{n-1}{p-1}$，则
\[
\int_T\prod_{|S|=p} f_S\,d\mu
\le
\prod_{|S|=p}\left(\int_{\prod_{j\in S}T_j}f_S^r\prod_{j\in S}d\mu_j\right)^{1/r}.
\]
只需在右端各积分有限的情形证明。此时每个 $f_S^r$ 除零集外承载在可数个紧集的并中。在各坐标上取这些紧集投影的并，可把积分限制到适度的因子。由于局部零集拉回到柱集仍局部零，限制以外不影响结果。现在依次消去各坐标。积分一个坐标时，恰有原来包含该坐标的 $r$ 个因子参与，在这些因子上应用指数均为 $r$ 的 Hölder；其余因子保持不变。参与的每一因子 $h$ 被改成 $(\int h^r)^{1/r}$，依赖变量中删除刚积分的坐标。继续后续步骤，同一因子的 $r$ 次方恰是把消去的坐标积分掉的 $f_S^r$，所以末项正是右端。所有变换由 Tonelli 合法。取 $p=n-1$ 得第一个公式，取 $p=2$ 得题末公式。

再给出第一个公式的等号判据。若有 $J_i=0$，两边皆为零。若 $J_i>0$ 对所有 $i$，等号恰在存在各坐标的概率密度 $h_j\ge0$（$\int h_j\,d\mu_j=1$），使
\[
f_i^{\,n-1}=J_i\prod_{j\ne i}h_j
\quad\text{在 }E_i\text{ 上几乎处处},\qquad 1\le i\le n
\]
时成立。代入即可证充分性。为证必要性，对 $n$ 归纳；$n=2$ 时两个 $f_i$ 各只依赖一变量，结论由归一化给出。设 $n\ge3$，令 $z=t_n$，$y=(t_j)_{j<n}$，并设
\[
G_i(y_{\widehat i})=\int f_i(y_{\widehat i},z)^{n-1}\,d\mu_n(z)\quad(i<n),\qquad
V(y)=\prod_{i<n} G_i(y_{\widehat i})^{1/(n-1)}.
\]
先对 $z$ 应用 Hölder 得总积分至多 $\int f_nV$。再对这一积分应用指数 $n-1$ 与 $(n-1)/(n-2)$ 的 Hölder。其后一积分 $\int V^{(n-1)/(n-2)}$ 正是 $n-1$ 个函数 $G_i^{1/(n-2)}$ 的积分，故用归纳不等式得到同一个右端。总取等强迫每一步取等。归纳给出 $G_i=J_i\prod_{j<n,\ j\ne i}h_j$，第二个 Hölder 的等号条件则给 $f_n^{n-1}=J_n\prod_{j<n}h_j$。

在这些 $h_j$ 都为正的 $y$ 上，第一个 Hölder 的等号条件表明各个归一化截面
\[
\frac{f_i(y_{\widehat i},z)^{n-1}}{G_i(y_{\widehat i})}\quad(i<n)
\]
在 $z$ 上几乎处处相同。以 $\prod_{j<n}h_j\,d\mu_j$ 看作 $y$ 的概率分布。公共函数在几乎处处意义下分别不依赖于每个坐标 $y_i$。将 $y_i$ 换成独立副本，每换一次公共值几乎处处不变；用 Fubini 依次换掉所有坐标，可知对几乎每个 $z$，该函数在 $y$ 上几乎处处为常数，记作 $h_n(z)$。它可用对 $y$ 取平均定义，因此可测，且每个归一化截面的积分是 1，给出 $\int h_n=1$。所得 $f_i^{n-1}=G_i h_n$ 在 $G_i>0$ 处成立；在 $G_i=0$ 的截面，由积分定义两边均几乎处处为零。这就完成归纳。

对集合令 $f_i=\mathbf1_{A_i}$，则 $\mathbf1_A\le\prod_i f_i$，得到第二个不等式。若某 $m_i=0$，自动取等。若都正，等号要求首先 $\mathbf1_A=\prod_i\mathbf1_{A_i}$ 几乎处处，同时归一化的投影指示函数满足上述密度判据。写 $B_j=\{h_j>0\}$，该判据使每个 $A_i$ 与 $\prod_{j\ne i}B_j$ 等价。因 $\prod_{j\ne i}h_j$ 在这个正测度矩形上是常数，固定除某一坐标外的其余坐标并用 Fubini，知每个 $h_j$ 在 $B_j$ 上几乎处处为正常数，故 $0<\mu_j(B_j)<\infty$。所以这时等号等价于存在这些 $B_j$，使 $A$ 与 $\prod_jB_j$ 等价，且每个投影 $A_i$ 与相应省掉第 $i$ 个坐标的矩形等价。反向直接算乘积测度即可。

---
