## 题面

设 $f_{1}, f_{2}, \ldots, f_{n}$ 与 $g_{1}, g_{2}, \ldots, g_{n}$ 是 $2n$ 个在区间 I 上 $n - 1$ 次可导的实函数。设 $(x_{i})_{1 \leqslant i \leqslant n}$ 是 I 中点的严格递增序列。证明两个行列式

$$
\left| \begin{array}{c c c c} f _ {1} (x _ {1}) & f _ {1} (x _ {2}) & \dots & f _ {1} (x _ {n}) \\ f _ {2} (x _ {1}) & f _ {2} (x _ {2}) & \dots & f _ {2} (x _ {n}) \\ \dots & \dots & \dots & \dots \\ f _ {n} (x _ {1}) & f _ {n} (x _ {2}) & \dots & f _ {n} (x _ {n}) \end{array} \right| \vdots \left| \begin{array}{c c c c} g _ {1} (x _ {1}) & g _ {1} (x _ {2}) & \dots & g _ {1} (x _ {n}) \\ g _ {2} (x _ {1}) & g _ {2} (x _ {2}) & \dots & g _ {2} (x _ {n}) \\ \dots & \dots & \dots & \dots \\ g _ {n} (x _ {1}) & g _ {n} (x _ {2}) & \dots & g _ {n} (x _ {n}) \end{array} \right|
$$

之比等于两个行列式

$$
\left| \begin{array}{c c c c} f _ {1} (\xi_ {1}) & f _ {1} ^ {\prime} (\xi_ {2}) & \dots & f _ {1} ^ {(n - 1)} (\xi_ {n}) \\ f _ {2} (\xi_ {1}) & f _ {2} ^ {\prime} (\xi_ {2}) & \dots & f _ {2} ^ {(n - 1)} (\xi_ {n}) \\ \dots & \dots & \dots & \dots \\ f _ {n} (\xi_ {1}) & f _ {n} ^ {\prime} (\xi_ {2}) & \dots & f _ {n} ^ {(n - 1)} (\xi_ {n}) \end{array} \right|: \left| \begin{array}{c c c c} g _ {1} (\xi_ {1}) & g _ {1} ^ {\prime} (\xi_ {2}) & \dots & g _ {1} ^ {(n - 1)} (\xi_ {n}) \\ g _ {2} (\xi_ {1}) & g _ {2} ^ {\prime} (\xi_ {2}) & \dots & g _ {2} ^ {(n - 1)} (\xi_ {n}) \\ \dots & \dots & \dots & \dots \\ g _ {n} (\xi_ {1}) & g _ {n} ^ {\prime} (\xi_ {2}) & \dots & g _ {n} ^ {(n - 1)} (\xi_ {n}) \end{array} \right|
$$

之比，其中

$$
\xi_ {1} = x _ {1}, \quad \xi_ {1} <   \xi_ {2} <   x _ {2}, \quad \xi_ {2} <   \xi_ {3} <   x _ {3}, \quad \dots , \quad \xi_ {n - 1} <   \xi_ {n} <   x _ {n}
$$

（应用 I, p.~38 的习题 9）。

$g_{1}(x)=1$、$g_{2}(x)=x,\ldots,g_{n}(x)=x^{n-1}$ 的特殊情形。

## 解答

若左边分母 $D_g\ne0$，可无条件得到的是交叉乘积恒等式 $D_f\widetilde D_g=D_g\widetilde D_f$；要把右边也写作比值，须选到 $\widetilde D_g\ne0$，一般不可能。反例取 $n=2,x_1=0,x_2=1,f_1=g_1=1$，$g_2(t)=(t-1/2)^3$，$f_2(t)=g_2(t)+(t-1/2)^2$。左比为一且分母非零；导数两分子相等只在 $\xi_2=1/2$，此时导数分母为零。

下面证明交叉乘积结论。记 $F(t)=(f_i(t))_i$、$G(t)=(g_i(t))_i$、$H(t)=(F(t),G(t))$。在 $n$ 个这样的配对列上取交替多线性型 $\mathcal A$，定义为 $D_g$ 乘第一组列的行列式减 $D_f$ 乘第二组列的行列式。其在 $H(x_1),\ldots,H(x_n)$ 上为零。

保留第一列，从右向左将第 $j$ 列（$j\ge2$）减去先前的第 $j-1$ 列，多线性型值不变。固定其他列，对第 $j$ 列使用标量中值定理：将 $H(x_j)-H(x_{j-1})$ 换成 $(x_j-x_{j-1})H'(t_j)$，其中 $x_{j-1}<t_j<x_j$，值保持不变。逐列进行，然后移去非零标量因子，得到仍为零且后 $n-1$ 列全为在递增节点上的 $H'$。固定第二列，再对其余列重复同一差分与中值步骤，升为 $H''$，如此逐级进行。每一级保留的首列节点成为 $\xi_j$，后面新节点位于前一级相邻节点之间。于是 $\xi_1=x_1$，$\xi_{j-1}<\xi_j<x_j$；最终 $\mathcal A$ 为零正是所述交叉恒等式。

若 $g_i(t)=t^{i-1}$，则 $D_g=\prod_{i<j}(x_j-x_i)$，而 $\widetilde D_g$ 为下三角行列式，等于 $\prod_{i=1}^n(i-1)!$，始终非零。因而在此情形比值成立，并给出
$$
D_f=\frac{\prod_{i<j}(x_j-x_i)}{\prod_{i=1}^n(i-1)!}\,\widetilde D_f.
$$

---
