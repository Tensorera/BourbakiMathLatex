## 题面

a) 设 $t \mapsto A(t)$ 是一个由区间 $J \subset R$ 到 $\mathcal{L}(E)$ 中的映射，使得对每个 $x \in E$ ，映射 $t \mapsto A(t).x$ （由 J 到 E 中）连续。证明 $t \mapsto \|A(t)\|$ 在每个紧区间 $K \subset J$ 上有界（用 Gen.~Top., IX, p.~194, th. 2）。在这些条件下证明：对每一点 $(t_{0}, \mathbf{x}_{0}) \in \mathbf{J} \times \mathbf{E}$ ，方程 $d\mathbf{x}/dt = A(t).\mathbf{x} + \mathbf{b}(t)$ 有一个且仅有一个解，它定义在 J 上且等于 $x_{0}$ 于点 $t_{0}$ 。进一步，若以 $\mathbf{u}(t, t_{0}, \mathbf{x}_{0})$ 表示这个解，则映射 $\mathbf{x}_{0} \mapsto \mathbf{u}(t, t_{0}, \mathbf{x}_{0})$ 是 E 到其自身上的一个双射双连续线性映射 $C(t, t_{0})$ ，它满足关系式 (6) (IV, p.~179) 与 (7) (IV, p.~181)；进一步，映射 $(s, t) \mapsto C(s, t)$ 是由 $J \times J$ 到 $\mathcal{L}(E)$ 中的连续映射。

b) 取 E 为实数序列 $\mathbf{x}=(x_{n})_{n\in\mathbf{N}}$ （满足 $\lim_{n\to\infty}x_{n}=0$ ）所成的空间，赋以范数 $\|x\|=\sup_{n}|x_{n}|$ ，E 在其下是完备的。对每个 $t\in J=[0,1]$ ，设 $A(t)$ 是 E 到其自身的、使得

$$
A (t). \mathbf {x} = \left(\frac {1}{1 + n t} x _ {n}\right) _ {n \in \mathbf {N}}.
$$

证明 $A(t)$ 满足 a) 的条件，但映射 $t \mapsto A(t)$ （由 J 到 $\mathcal{L}(\mathrm{E})$ 中）在点 t = 0 处不连续，并且预解 $C(t, t_0)$ ——方程 $d\mathbf{x}/dt = A(t)$ . x 的预解——使得映射 $t \mapsto C(t, t_0)$ （由 J 到 $\mathcal{L}(\mathrm{E})$ 中）在点 t = 0 处不可导。

## 解答

**a)** 对紧区间 $K$，每个 $x$ 的轨迹 $A(t)x$ 有界，一致有界原理给出 $M_K=\sup_{t\in K}\|A(t)\|<\infty$。若 $u$ 连续，则 $A(t)u(t)$ 连续，因为
$$
\|A(t)u(t)-A(s)u(s)\|\le M_K\|u(t)-u(s)\|+\|(A(t)-A(s))u(s)\|.
$$
若 $b$ 为本节规定的规则函数，连续函数空间上的积分算子
$$
u\longmapsto x_0+\int_{t_0}^t(A(s)u(s)+b(s))\,ds
$$
在 $M_K$ 乘时间长度小于一的区间上压缩。拼接紧区间给出全 $J$ 上唯一积分。

一般 $b$ 下初值映射为仿射，线性预解 $C(t,s)$ 属于齐次方程。更明确地，$u(t)=C(t,t_0)x_0+\int_{t_0}^tC(t,s)b(s)\,ds$。齐次解线性依赖初值，唯一性给 $C(t,s)C(s,r)=C(t,r)$、$C(s,t)=C(t,s)^{-1}$。又由积分方程与 Grönwall，
$$
\|C(t,s)\|\le e^{M_K|t-s|},\qquad
\|C(t,s)-1\|\le e^{M_K|t-s|}-1.
$$
结合复合恒等式便得 $C$ 在 $J\times J$ 上范数连续。例如 $C(t',s')=C(t',t)C(t,s)C(s,s')$，两个侧因子趋于 $1$。因此初值映射是双连续仿射映射，$b=0$ 时为双连续线性映射。

**b)** 对每个 $x\in c_0$，有限头部逐坐标连续，尾部的变化由 $2\sup_{n>N}|x_n|$ 控制。另一方面 $t>0$ 时 $\|A(t)-A(0)\|=\sup_n nt/(1+nt)=1$。取初始时刻为 $0$，预解的第 $n$ 个对角元为
$$
c_n(t)=\exp\left(\int_0^t\frac{ds}{1+ns}\right).
$$
对每个固定 $n$，差商 $(c_n(t)-1)/t$ 趋于 $1$；若有算子范数导数，它必为恒等算子。可是对每个固定 $t>0$，$c_n(t)=\exp(\log(1+nt)/n)\to1$，故差商距恒等算子的范数至少为 $1$。任意其他初始时刻通过右乘固定的可逆算子 $C(0,t_0)$ 化到同一论证。

---
