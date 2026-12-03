## 题面

\* 设 G 是域 R 上的一个有单位元 e 的完备赋范代数。

a) 设 $t \mapsto \mathbf{a}(t)$ 是区间 $J \subset R$ 上的一个取值于 G 的规则函数。证明线性方程 $d\mathbf{x}/dt = \mathbf{a}(t)\mathbf{x}$ 的取值 e 于一点 $t_0 \in J$ 的积分 u 在 J 上可逆，且其逆是方程 $d\mathbf{x}/dt = -\mathbf{x}\mathbf{a}(t)$ 的解（若 v 是后一方程的取值 e 于点 $t_0$ 的积分，考虑 uv 与 vu 所满足的线性方程）。由此推出：对每个 $x_0 \in G$ ，$d\mathbf{x}/dt = \mathbf{a}(t)\mathbf{x}$ 的取值 $x_0$ 于点 $t_0$ 的积分等于 $\mathbf{u}(t)\mathbf{x}_0$ 。

b) 设 $\mathbf{a}(t)$ 、$\mathbf{b}(t)$ 是 J 上的两个规则函数，u 与 v 分别是方程 $d\mathbf{x}/dt = \mathbf{a}(t)\mathbf{x}$ 与 $d\mathbf{x}/dt = \mathbf{x}\mathbf{b}(t)$ 的取值 e 于点 $t_{0}$ 的积分。证明方程 $d\mathbf{x}/dt = \mathbf{a}(t)\mathbf{x} + \mathbf{x}\mathbf{b}(t)$ 的取值 $x_{0}$ 于点 $t_{0}$ 的积分等于 $\mathbf{u}(t)\mathbf{x}_{0}\mathbf{v}(t)$ 。

c) 设 $\mathbf{a}(t)$ 、$\mathbf{b}(t)$ 、$\mathbf{c}(t)$ 、$\mathbf{d}(t)$ 是 $\mathbf{J}$ 上的四个规则函数，$(\mathbf{u}, \mathbf{v})$ 是由两个线性方程组成的方程组

$$
\frac {d \mathbf {x}}{d t} = \mathbf {a} (t) \mathbf {x} + \mathbf {b} (t) \mathbf {y}, \quad \frac {d \mathbf {y}}{d t} = \mathbf {c} (t) \mathbf {x} + \mathbf {d} (t) \mathbf {y}.
$$

证明：若 $\mathbf{v}$ 在 $J$ 上可逆，则 $\mathbf{w} = \mathbf{u}\mathbf{v}^{-1}$ 是方程 $d\mathbf{z}/dt = \mathbf{b}(t) + \mathbf{a}(t)\mathbf{z} - \mathbf{z}\mathbf{d}(t) - \mathbf{z}\mathbf{c}(t)\mathbf{z}$ （“里卡蒂方程”）的一个积分；反之亦然。由此推出：后一方程在 $J$ 上的每个取值 $\mathbf{x}_0$ 于点 $t_0$ 的积分都具有形式 $(A(t)\mathbf{x}_0 + B(t)\mathbf{e})(C(t)\mathbf{x}_0 + D(t)\mathbf{e})^{-1}$ ，其中 $A(t), B(t), C(t)$ 与 $D(t)$ 是由 $J$ 到 $\mathcal{L}(E)$ 中的连续映射，满足恒等式 $U.(xy) = (U.x)y$ 。

d) 设 $w_{1}$ 是 $d\mathbf{z}/dt = \mathbf{b}(t) + \mathbf{a}(t)\mathbf{z} - \mathbf{z}\mathbf{d}(t) - \mathbf{z}\mathbf{c}(t)\mathbf{z}$ 在 J 上的一个积分；证明：若 w 是这个方程的另一个积分，使得 $w - w_{1}$ 在 J 上可逆，则 $w - w_{1}$ 可以用方程 $d\mathbf{x}/dt = -(\mathbf{d} + \mathbf{c}\mathbf{w}_{1})\mathbf{x}$ 与 $d\mathbf{x}/dt = \mathbf{x}(\mathbf{a} - \mathbf{w}_{1}\mathbf{c})$ 的积分表出（考虑 $(\mathbf{w} - \mathbf{w}_{1})^{-1}$ 所满足的方程，并用 b)）。

## 解答

---
