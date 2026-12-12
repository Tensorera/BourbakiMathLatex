## 题面

设 $\mathbf{E}$ 是一个实有限维向量空间，维数为 $n, f$ 是 $\mathbf{E}$ 上的一个正且非退化的对称双线性型，而 $\mathbf{B}_f$ 是由关系式 $f(x, x) \leqslant 1$ 所定义的有界凸集。若 $\mathbf{a} = (a_1, \ldots, a_n)$ 是 $\mathbf{E}$ 的一个基，$\Delta$ 是 $f$ 关于该基的判别式，则我们把 $\mathbf{B}_f$ 关于 $\mathbf{a}$ 的体积称为数 $v_{\mathbf{a}}(f) = \gamma_n |\Delta|^{-1/2}$，其中 $\gamma_n = \pi^{n/2} / \Gamma\left(\frac{n}{2} + 1\right)$。若 $\mathbf{b} = (b_1, \ldots, b_n)$ 是 $\mathbf{E}$ 的第二个基，且

$$
a _ {1} \wedge a _ {2} \wedge \dots \wedge a _ {n} = \delta b _ {1} \wedge b _ {2} \wedge \dots \wedge b _ {n},
$$

我们有 $v_{\mathbf{b}}(f) = |\delta| v_{\mathbf{a}}(f)$。

**a)** 证明：若 $f$ 与 $g$ 是两个正的非退化的对称双线性型，满足 $\mathbf{B}_f \subset \mathbf{B}_g$（它等价于 $g \leqslant f$），则 $v_{\mathbf{a}}(f) \leqslant v_{\mathbf{a}}(g)$（考虑 $E$ 的一个同时对 $f$ 和 $g$ 都正交的基）。

**b)** 设 A 是 E 中的对称紧凸集，以 0 为内点。证明：在所有正的非退化对称双线性型 $f$（在 $\mathbf{E}$ 上且满足 $\mathbf{A} \subset \mathbf{B}_f$）之中，存在且仅存在一个，使 $\mathbf{B}_f$ 的体积（关于 $\mathbf{E}$ 的给定基）尽可能地小。（为证唯一性，注意若 $\mathbf{A}$ 含于 $\mathbf{B}_f$ 和 $\mathbf{B}_g$，则它含于 $\mathbf{B}_{(f + g)/2}$，且我们有 $v_{\mathbf{a}}((f + g)/2) \leqslant \frac{1}{2}(v_{\mathbf{a}}(f) + v_{\mathbf{a}}(g))$ 对每个基 $\mathbf{a}$（$\mathbf{E}$ 的、同时对 $f$ 与 $g$ 正交的基）成立。）

**c)** 设 A 是 E 中的对称紧凸集，以 0 为内点，并设 $f$ 是满足 $\mathbf{A} \subset \mathbf{B}_f$ 且使 $\mathbf{B}_f$ 关于 E 的给定基有最小体积的正的非退化对称双线性型。证明：存在 E 中的点 $x_1, \ldots, x_n, u_1, \ldots, u_n$，它们具有下列性质：

α) 对每个 k，我们有 $x_{k} \in A$ 与 $f(x_{k}, x_{k}) = 1$。

β) 序列 $(u_{1},\dots,u_{n})$ 是 E 关于 $f$ 的标准正交基。

$\gamma)$ 若置 $x_{k} = \sum_{j=1}^{n} a_{kj} u_{j}$（其中 $1 \leqslant k \leqslant n$），则我们有 $a_{kj} = 0$（对 $k < j$）以及 $a_{kk}^{2} \geqslant (n - k + 1)/n$。（对 $k$ 用归纳法论证。设 $x_{1}, \ldots, x_{k}, u_{1}, \ldots, u_{k}$ 均已构造，设 $P_{k}$ 是（关于 $f$）从 E 到由 $u_{1}, \ldots, u_{k}$ 生成的子空间上的正交投影算子；对每个 $\varepsilon > 0$，考虑由下式定义的双线性型 $f_{\varepsilon}$

$$
f _ {\varepsilon} (x, y) = (1 + \varepsilon) ^ {k - n} f \left(P _ {k} x, P _ {k} y\right) + (1 + \varepsilon) ^ {k} f \left(x - P _ {k} x, y - P _ {k} y\right)
$$

并证明 $\mathbf{A} \not\subset \mathbf{B}_{f_{\varepsilon}}$（利用 $b$ )）。对每个整数 $p \geqslant 1$，选取一点 $y_{p}$（在 $\mathbf{A}$ 中、不属于 $\mathbf{B}_{f_{1/p}}$）；取 $x_{k+1}$ 为序列 $(y_{p})$ 的一个极限点，使得

$$
k _ {f} \left(x _ {k + 1} - P _ {k} x _ {k + 1}, x _ {k + 1} - P _ {k} x _ {k + 1}\right) \geqslant (n - k) f \left(P _ {k} x _ {k + 1}, P _ {k} x _ {k + 1}\right);
$$

然后选取 $u_{k+1}$。

$d$ ) 证明 $b$ ) 与 $c$ ) 关于满足 $\mathbf{B}_f\subset \mathbf{A}$ 且使 $\mathbf{B}_f$ 的体积（关于 E 的给定基）尽可能大的正的非退化对称双线性型的类似命题。

## 解答

基变换若矩阵为 $P$，则 Gram 行列式乘 $|\det P|^2$；据题给楔积关系得到体积变换律。

**a)** 用 $f$ 的内积把 $g$ 表成正自伴算子，选正交特征基。$g\le f$ 时各特征值至多 $1$，故 $\det g\le\det f$，由体积公式结论成立。

**b)** 固定一个 Euclid 内积。因 $A$ 含以零为心的一只球，所有满足 $f(x,x)\le1$（$x\in A$）的半正定矩阵构成有界闭集，因而紧。又 $A$ 有界，存在一个充分小的正定矩阵可行。行列式最大值于是由正定矩阵达到。唯一性来自 $\log\det$ 的严格凹性：在两个正定内积同时正交的基中，逐对正特征值用算术–几何平均，若两内积不同至少一项严格。于是两个不同最大者的平均会更优。

**c)** 设已选 $k<n$ 个方向，正交投影为 $P_k$。当 $0<k<n$，题给 $f_\varepsilon$ 行列式与 $f$ 相同（两重数的指数和为零），但二者不同。由唯一性，存在 $y_\varepsilon\in A$ 使 $f_\varepsilon(y_\varepsilon,y_\varepsilon)>1$。沿 $\varepsilon\downarrow0$ 取收敛子列至 $x_{k+1}$；由 $f(y_\varepsilon,y_\varepsilon)\le1$ 及 $f_\varepsilon\to f$，得到 $f(x_{k+1},x_{k+1})=1$。将 $[f_\varepsilon(y_\varepsilon,y_\varepsilon)-f(y_\varepsilon,y_\varepsilon)]/\varepsilon>0$ 取极限，得
$$
k f(x_{k+1}-P_kx_{k+1},x_{k+1}-P_kx_{k+1})
\ge (n-k)f(P_kx_{k+1},P_kx_{k+1}).
$$
因两平方和为 $1$，垂直分量的平方至少 $(n-k)/n$。令 $u_{k+1}$ 为该分量的单位化，就得到所需三角关系。起步 $k=0$ 时由最优性必有某个接触点，否则可整体略放大 $f$，取该点为 $u_1$ 即可。

**d)** 对称紧凸体与椭球取极体会反转包含。选一个辅助 Euclid 内积识别对偶，则 $B_f^\circ$ 的矩阵是 $f^{-1}$，两体积成固定反比。故把 b) 用于 $A^\circ$，取得唯一最大内接椭球。再用该内接椭球自身的内积识别对偶，它的极体为同一球，而 $A^\circ$ 包在其中。c) 产生的极体接触点都在该球面上，因球包含于 $A$，这些也都是 $A$ 的接触点，且保留所需三角坐标。

---
