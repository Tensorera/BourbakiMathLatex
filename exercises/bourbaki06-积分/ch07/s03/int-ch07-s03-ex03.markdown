## 题面

设 X 为局部紧空间，局部紧群 H 通过 $(x,\xi)\mapsto x\xi$ 在其中连续且适当地右作用（$x\in X$，$\xi\in H$）。令 $\pi$ 为典范映射 $X\to X/H$。令 $\rho$ 为 H 在 $\mathbf{GL}(n,\mathbf{C})$ 中的连续表示。证明对每个 $b\in X/H$，都存在 X/H 中 b 的一个邻域 U 以及从 $\overline{\pi}(\mathrm{U})$ 到 $\mathbf{GL}(n,\mathbf{C})$ 的连续映射 r，使得 $r(x\xi)=r(x)\rho(\xi)$ 对所有 $x\in\overline{\pi}(\mathrm{U})$ 和 $\xi\in H$ 成立。（可以假设 X/H 是紧的。令 f 为 X 上满足 $\geqslant0$、在任何轨道上都不恒为零且具有紧支集的连续函数。置

$$
r (x) = \int_ {\mathbf {H}} f (x \xi) \rho (\xi) ^ {- 1} d \beta (\xi) \in \mathbf {M} _ {n} (\mathbf {C}),
$$

其中 $\beta$ 表示 H 上的左 Haar 测度。证明适当选取 $f$ 和 U 后，$r(x) \in \mathbf{GL}(n, \mathbf{C})$ 对每个 $x \in \overline{\pi}^1(\mathrm{U})$ 成立。

## 解答

原题需在所考察的轨道上要求 $\rho$ 在稳定子上平凡。事实上若 $\xi$ 固定 $x$，由 $r(x)=r(x)\rho(\xi)$ 且 $r(x)$ 可逆，即知 $\rho(\xi)=I$。例如让二阶群 $H$ 作用于单点，取其非平凡符号表示。这个作用适当，却不可能在单点取得所求 $r$。若作用自由，所缺的条件自动满足。

更一般，设 $x_0\in\pi^{-1}(b)$ 满足 $\rho(H_{x_0})=\{I\}$。在 $H_{x_0}$ 外围取开集 $W$，使 $\|\rho(\xi)^{-1}-I\|<1/2$ 对 $\xi\in W$ 成立。因轨道映射 $\xi\mapsto x_0\xi$ 真，$H\setminus W$ 的像闭且不含 $x_0$。取 $f\in C_c(X)$、$f\ge0$、$f(x_0)>0$，使支集避开该闭像。令
\[
r(x)=\int_H f(x\xi)\rho(\xi)^{-1}\,d\beta(\xi).
\]
由适当性，在 $x$ 的任意紧邻域上，被积函数在 $\xi$ 方向有共同紧支集，因为支集必须由该邻域平移到固定的 $\operatorname{supp}f$。故 $r$ 连续。以 $\eta\xi$ 替代 $\xi$ 并用 $\beta$ 左不变，得 $r(x\eta)=r(x)\rho(\eta)$。

在 $x_0$ 处设 $c=\int f(x_0\xi)\,d\beta(\xi)>0$（被积函数在单位元附近正）。由支集选择有 $\|c^{-1}r(x_0)-I\|\le1/2$，故 $r(x_0)$ 可逆。可逆点集开且因等变性饱和，其商像 $U$ 是 $b$ 的开邻域。限制至 $\pi^{-1}(U)$ 即得到解。

---
