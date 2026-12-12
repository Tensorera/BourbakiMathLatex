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

**a)** 取 $u'=au$、$v'=-va$，二者初值均为 $e$。则 $(vu)'=0$，$(uv)'=a(uv)-(uv)a$。后一个线性方程的初值 $e$ 有常值解，唯一性给 $uv=vu=e$。直接求导得 $u(t)x_0$ 是初值 $x_0$ 的解。

**b)** 对 $u(t)x_0v(t)$ 用乘积法则，得到 $a(ux_0v)+(ux_0v)b$，且初值为 $x_0$，故由唯一性成立。

**c)** 由 $(v^{-1})'=-v^{-1}v'v^{-1}$，
$$
(uv^{-1})'=a(uv^{-1})+b-(uv^{-1})d-(uv^{-1})c(uv^{-1}).
$$
反向若 $w$ 满足此 Riccati 方程，令 $v$ 解 $v'=(cw+d)v$、$v(t_0)=e$，由 a) 可逆，设 $u=wv$；代入可核对原两式。原系统的预解由四个连续算子块 $A,B,C,D$ 组成。系统在初值同时右乘任意 $y$ 下保持不变，唯一性给每个算子块 $U(xy)=(Ux)y$。取初值 $(x_0,e)$，$w$ 即为题给的线性分式。

**d)** 记 $h=w-w_1$、$P=d+cw_1$、$Q=a-w_1c$。有 $h'=Qh-hP-hch$，于是 $k=h^{-1}$ 满足 $k'=Pk-kQ+c$。取
$$
U'=PU,\quad V'=-VQ,\quad U(t_0)=V(t_0)=e.
$$
它们可逆，变易常数得
$$
h(t)=\left[U(t)\left(h(t_0)^{-1}
+\int_{t_0}^t U(s)^{-1}c(s)V(s)^{-1}\,ds\right)V(t)\right]^{-1}.
$$
也可直接使用 $U^{-1},V^{-1}$，它们分别满足 $X'=-XP$ 和 $X'=QX$。这给出题意所求的两条辅方程和表达式。印本的逆因子辅方程把 $P,Q$ 的左右位置印反，在非交换代数中须按这里的次序。

---
