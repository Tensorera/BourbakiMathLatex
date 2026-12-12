## 题面

设 S 是含于一个 Hausdorff 局部凸空间 E 中的一个紧单纯形（II, 第 71 页, 习题 41），$f$ 是一个有下界的上半连续凸函数。设 $g$ 是一个下半连续的凹函数，满足 $g \geqslant f$ 。

**a)** 如果记 $u = \tilde{f}$ ，$v = -(-g)\tilde{f}$ ，那么 $u$ 与 $v$ 是满足 $u \leqslant v$ 的仿射函数（利用习题 39, b) 与习题 40）。

**b)** 证明：存在一个仿射函数 $h$ ，它在 $\mathbf{X}$ 上连续且满足 $f \leqslant h \leqslant g$ （D. Edwards 定理）。（我们可以把 $f$ 换成 $u$ ，把 $g$ 换成 $v$ 。构造仿射函数的三个序列 $(u_m), (v_m), (h_m)$ ，使得在 $\mathbf{X}$ 上，函数 $u_m$ 上半连续，函数 $v_m$ 下半连续，函数 $h_m$ 连续，且

$$
u - \frac {1}{2 ^ {m}} \leqslant u _ {m} <   h _ {m} <   v _ {m} \leqslant v + \frac {1}{2 ^ {m}} \text { and } \| h _ {n + 1} - h _ {n} \| \leqslant \frac {1}{2 ^ {n + 1}}.
$$

为此利用 II, 第 81 页, 习题 29。）

## 解答

设 $u=\tilde f$、$v=-\widetilde{(-g)}$。

**a)** $g$ 有全局下界，因为 $g\ge f$。它也有上界。若无上界，选 $x_j\in S$ 使 $g(x_j)\ge m+2^{2j}$，其中 $m$ 是下界、$j\ge1$。以权重 $\lambda_j=2^{-j}$ 求和，在末尾添加剩余权重到某个固定点。所得部分组合在紧集 $S$ 中形成 Cauchy 网，因为尾部至多为一个趋零倍数的有界集 $S-S$。其极限 $x\in S$ 可对每个 $j$ 写成 $x=\lambda_j x_j+(1-\lambda_j)y_j$，其中 $y_j\in S$，用其他点的归一化组合取极限即可。故 $g(x)\ge m+2^j$ 对所有 $j$ 成立，矛盾。

由练习 39 b) 应用于 $f$ 与 $-g$，$u,v$ 仿射，分别上半连续、下半连续，并有 $f\le u$、$v\le g$。由练习 40，$g\ge u$。函数 $-u$ 是下半连续凹函数且 $-u\ge-g$，再次用练习 40（$-g$ 有下界已经证明），得 $-u\ge\widetilde{(-g)}$，故 $u\le v$。

**b)** 定 $\varepsilon_n=2^{-n-2}$。用 II.81 页习题 29 的严格仿射夹逼定理选连续仿射 $h_0$，使 $u-\varepsilon_0<h_0<v+\varepsilon_0$。已选 $h_n$ 后，定义
$$
L_n=\max(u-\varepsilon_{n+1},h_n-2\varepsilon_n),\quad
U_n=\min(v+\varepsilon_{n+1},h_n+2\varepsilon_n).
$$
$L_n$ 是上半连续凸函数，$U_n$ 是下半连续凹函数。由 $u\le v$ 及 $u-\varepsilon_n<h_n<v+\varepsilon_n$，可逐个比较最大值中的两项与最小值中的两项，得到 $L_n<U_n$。再次用严格夹逼定理，得到连续仿射 $h_{n+1}$，使 $L_n<h_{n+1}<U_n$。于是
$$
u-\varepsilon_{n+1}<h_{n+1}<v+\varepsilon_{n+1},
\qquad \|h_{n+1}-h_n\|_\infty\le2\varepsilon_n.
$$
增量可和，故 $h_n$ 一致收敛于连续仿射函数 $h$。取极限得 $f\le u\le h\le v\le g$。

---
