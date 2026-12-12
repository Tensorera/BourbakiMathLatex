## 题面

设 $\Phi(t, u, v)$ 是在 $0 \leqslant t \leqslant 1$、$u \geqslant 0$、$v \geqslant 0$ 上有限且连续的数值函数。对每个数值函数 $f \geqslant 0$（定义在 I = [0,1] 上、关于 Lebesgue 测度可测），用 $f^*$ 表示 $f$ 的递减重排（习题 29）。为使对每对函数 $f \geqslant 0$、$g \geqslant 0$（在 I 上（关于 Lebesgue 测度）可测且有界），都有

$$
\int_ {0} ^ {1} \Phi (t, f (t), g (t)) d t \leqslant \int_ {0} ^ {1} \Phi (t, f ^ {*} (t), g ^ {*} (t)) d t,\tag{1}
$$

必要且充分的是函数 $\Phi$ 满足以下三个条件：

$$
\Phi (t, u + h, v + h) - \Phi (t, u + h, v) - \Phi (t, u, v + h) + \Phi (t, u, v) \geqslant 0\tag{2}
$$

对一切 $t \in I, u \geqslant 0, v \geqslant 0$ 以及 $h \geqslant 0$ ；

$$
\begin{array}{r l} \int_ {0} ^ {\delta} & (\Phi (a + \delta + t, u, v) - \Phi (a + \delta + t, u + h, v) \\ & + \Phi (a + t, u + h, v) - \Phi (a + t, u, v)) d t \geqslant 0 \end{array}\tag{3}
$$

以及

$$
\begin{array}{l} \int_ {0} ^ {\delta} \big (\Phi (a + \delta + t, u, v) - \Phi (a + \delta + t, u, v + h) \\ \qquad \qquad \qquad + \Phi (a + t, u, v + h) - \Phi (a + t, u, v) \big) d t \geqslant 0 \end{array}\tag{4}
$$

对一切 $a, h, \delta$（满足 $0 \leqslant a \leqslant 1 - 2\delta$）以及 $h \geqslant 0$。

（为证 (3) 与 (4) 是必要的，取适当的阶梯函数作为 $f$ 与 $g$；再由 (3) 与 (4) 推出 (2)。为证这些条件是充分的，首先利用 $\Phi$ 的连续性由 (2) 推出

$$
\Phi (t, u + h, v + k) - \Phi (t, u + h, v) - \Phi (t, u, v + k) + \Phi (t, u, v) \geqslant 0\tag{5}
$$

对一切 $t \in \mathrm{I}$、$u \geqslant 0$、$v \geqslant 0$、$h \geqslant 0$、$k \geqslant 0$。然后利用 (3) 与 (4)，对 $f$ 与 $g$ 为间断点（在 $\mathrm{I}$ 中）形如 $r / n$（$0 \leqslant r \leqslant n$）的阶梯函数证明 (1)，方法是依次比较下列积分

$$
\int_ {0} ^ {1} \Phi (t, f _ {i} (t), g _ {i} (t)) d t
$$

以及

$$
\int_ {0} ^ {1} \Phi (t, f _ {j} (t), g _ {j} (t)) d t,
$$

其中 $f_{i}$ 与 $g_{i}$ 同 $f_{j}$ 与 $g_{j}$ 只在两个相邻区间 $[(r - 1) / n, r / n]$ 与 $[r / n, (r + 1) / n]$ 上不同。最后，以适当的方式取极限，以便在一般情形证明 (1)。）

若 $\Phi$ 二次连续可微，则条件 (2)、(3) 与 (4) 分别等价于

$$
\frac {\partial^ {2} \Phi}{\partial u \partial v} \geqslant 0, \quad \frac {\partial^ {2} \Phi}{\partial t \partial u} \leqslant 0, \quad \frac {\partial^ {2} \Phi}{\partial t \partial v} \leqslant 0.
$$

把上述结果推广到任意多个变量的函数 $\Phi(t, u_1, \ldots, u_m)$。

## 解答

**必要性。** 在两个相邻的等长区间 $J=[a,a+\delta[$、$K=[a+\delta,a+2\delta[$ 上，令 $g=v$，并令 $f$ 在 $[0,a[$ 及 $K$ 上取 $u+h$、在其他点取 $u$。重排恰将高值从 $K$ 移到 $J$，故 (1) 给出 (3)。交换两变量得 (4)。为得 (2)，在 $[0,a[$ 上令 $(f,g)=(u+h,v+k)$，在 $J,K$ 上分别取 $(u+h,v)$、$(u,v+k)$，在剩余区间取 $(u,v)$。重排后 $J,K$ 分别取 $(u+h,v+k)$、$(u,v)$。将 (1) 两边之差除以 $\delta$，让这两个区间同时缩至给定的 $t$，由连续性得 (5)，特取 $k=h$ 即为 (2)。两端点用单侧区间即可。提示中从 (3)、(4) 单独推出 (2) 的说法不成立，例如与时间无关的 $\Phi=-uv$ 满足前两式。

**充分性。** 先把一个 $h$ 乘 $k$ 的矩形分成边长相等的小正方形。各正方形的混合差分由 (2) 非负，而其和是整个矩形的混合差分。因此当 $h,k$ 是同一正数的整数倍时有 (5)，由连续性可得任意 $h,k\ge0$ 的情形。

同时给出多变量的论证。此时要求每对变量满足 (5)，每单个变量满足相应于 (3) 的条件，其他坐标固定。必要性只需将上述试验函数的其余坐标固定。对有限等距网格上的阶梯函数，在相邻两段把左、右两向量 $x,y$ 改为逐坐标的较大值及较小值。令 $B=\{i:x_i<y_i\}$、$A=\{i:x_i\ge y_i\}$。把用 $B$ 坐标由 $x_B$ 增至 $y_B$ 所产生的增益记为
$$
G_z(t)=\Phi(t,z_A,y_B)-\Phi(t,z_A,x_B).
$$
由逐对的 (5)，$G_{x_A}(t)\ge G_{y_A}(t)$。具体地，将 $B$ 中的增量逐个加入，并对每次增量逐个提高其余的 $A$ 坐标。操作后的积分减操作前的积分就是 $\int_JG_{x_A}-\int_KG_{y_A}$。前一不等式和单坐标版的 (3) 逐次用于 $B$ 中的增量，给出
$$
\int_JG_{x_A}\ge\int_JG_{y_A}\ge\int_KG_{y_A}.
$$
所以该操作不减小积分。每个坐标分别统计其值列中左低右高的逆序对数。一处存在逆序的相邻操作使这些数之和至少减一，并保持各坐标的值及频率。有限次以后各坐标均递减，正是各自的递减重排。

对任意有界可测的各坐标函数，用各个二进网格区间上的平均逼近。平均算子在 $L^1$ 中是收缩，且作用于连续函数时一致趋向原函数，所以由连续函数的 $L^1$ 稠密性有 $L^1$ 收敛；各近似仍在同一个有界值域内。递减重排也是 $L^1$ 收缩。事实上由上水平集都是初始区间及等可测性，
$$
\int_0^1|f^*-g^*|\,ds
=\int_0^\infty |D_f(t)-D_g(t)|\,dt
\le \int_0^\infty m(\{f>t\}\mathbin\triangle\{g>t\})\,dt
=\int_0^1|f-g|\,ds .
$$
$\Phi$ 在相关紧盒上一致连续且有界。在坐标误差均小的集合用一致连续性，在其余集合用误差的 $L^1$ 范数估计该集合测度，即得不等式两边的积分分别趋于所需积分。因此 (1) 对原函数成立，且论证适用于任意有限多个坐标。

**二次连续可微的情形。** (2) 除以 $h^2$ 再令 $h\downarrow0$ 即得 $\partial_{uv}\Phi\ge0$，反向把混合偏导在矩形上积分。对于 (3)，令 $H(t)=\Phi(t,u+h,v)-\Phi(t,u,v)$。若 $\partial^2_{tu}\Phi\le0$，则 $H$ 递减，因而满足 (3)。反之，若某内点 $H'(t)>0$，两个落在其局部严格递增区间内的相邻等长小区间即违背 (3)。故 $H'(t)\le0$，除以 $h$ 后取 $h\downarrow0$ 得所求偏导符号；边界用连续性。(4) 同理。多变量时分别要求 $\partial_{u_i u_j}\Phi\ge0$（$i\ne j$）及 $\partial_{t u_i}\Phi\le0$。

---
