## 题面

设 $\mathbf{f}$ 是定义在 $\mathrm{I} \times \mathrm{H}$ 上、满足 IV, p.~165 的引理 1 的条件的函数，并且对常数 $k$ （ $0 < k < 1$ ）与点 $t_0 \in \mathrm{I}$ ，对所有的 $t \in \mathrm{I}$ 与 $\mathbf{x}_1$ 、$\mathbf{x}_2 \in \mathrm{H}$ 有

$$
\left\| \mathbf {f} (t, \mathbf {x} _ {1}) - \mathbf {f} (t, \mathbf {x} _ {2}) \right\| \leqslant \frac {k}{\left| t - t _ {0} \right|} \left\| \mathbf {x} _ {1} - \mathbf {x} _ {2} \right\|.
$$

证明：若 $\mathbf{u}$ 与 $\mathbf{v}$ 是方程 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的两个近似解，精度分别为 $\varepsilon_1$ 与 $\varepsilon_2$ ，都定义在 I 上，取值于 H，并且在点 $t_0$ 处取相同的值，则对每个 $t \in I$ 有

$$
\left\| \mathbf {u} (t) - \mathbf {v} (t) \right\| \leqslant \frac {\varepsilon_ {1} - \varepsilon_ {2}}{1 - k} | t - t _ {0} |.
$$

由此推出，在所指出的条件下，定理 1 (IV, p.~171) 与定理 2 (IV, p.~172) 对方程 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 仍然成立。

## 解答

分子应为 $\varepsilon_1+\varepsilon_2$。例如 $f=0$、$\varepsilon_1=\varepsilon_2>0$ 时，两条可选不同斜率的近似解已否定题面所印的减号。

只考察右侧并平移到 $t_0=0$。固定一个共同定义的紧区间 $[0,b]$。两个近似积分的图像紧，由引理 1 和导数误差知二者在该段 Lipschitz，因此
$$
B=\sup_{0<t\le b}\frac{\|u(t)-v(t)\|}{t}<\infty .
$$
在可数多个例外点之外，差的导数范数至多 $\varepsilon_1+\varepsilon_2+kB$。均值不等式给出 $B\le \varepsilon_1+\varepsilon_2+kB$。时间反向即得另一侧。

为得到定理 1，在足够小的时空柱中取 Proposition 3 的近似积分，让精度趋于零。估计使它们在每个题定紧区间上一致 Cauchy，速度界确保其极限在开球内。近似积分方程的余项范数至多 $\varepsilon |t-t_0|$，由引理 1 可对积分项取极限。令两项精度为零给出初值唯一性。离开 $t_0$ 后，$k/|t-t_0|$ 局部有界，通常的局部 Lipschitz 定理适用；利用重叠区间唯一性拼接就得到最大积分。若最大区间的一个有限端点属于 $I$，端点附近积分回到 $H$ 中某紧集的任一聚点都会给出统一的局部延拓时间，故积分最终离开每个这样的紧集。若速度有界，端点存在范数极限，此极限因不可延拓性必在 $H$ 的边界。

---
