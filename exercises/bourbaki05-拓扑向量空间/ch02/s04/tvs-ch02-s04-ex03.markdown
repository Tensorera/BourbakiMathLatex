## 题面

设 I 是 R 的紧区间 [0, 1]，F 是定义在 I 中的连续实值函数所成的向量空间 $\mathcal{C}(\mathrm{I},\mathbf{R})$。设 E 是乘积空间 $\mathbf{R}^{\mathbf{F}}$；对一切 $a\in\mathrm{I}$，设 $\varepsilon_{a}$ 是 E 中使 $\varepsilon_{a}(f)=f(a)$（对一切 $f\in\mathrm{F}$）成立的元素。

**a)** 证明：当 $x$ 在 I 中变化时，集 $\mathbf{K}$（由诸 $\varepsilon_x$ 组成的）在 E 中是紧的。

**b)** 设 $\lambda$ 是 $E$ 中使 $\lambda(f) = \int_0^1 f(t)dt$（对一切 $f\in F$）成立的元素（Lebesgue 测度）。

证明：在 E 中，$\lambda$ 属于 K 的凸包的闭包，但不属于该凸包（参见 FVR, II, 第 7 页, prop. 5）。

## 解答

**a)** $x\mapsto\varepsilon_x$ 对每个 $f$ 的坐标是连续函数 $f(x)$，故对积拓扑连续，$K$ 是紧区间的连续像。

**b)** Riemann 和 $\lambda_n=n^{-1}\sum_{j=1}^n\varepsilon_{j/n}$ 在每个坐标趋向 $\lambda(f)$，故 $\lambda$ 在凸包的闭包中。若 $\lambda$ 是有限凸组合 $\sum_i a_i\varepsilon_{x_i}$，取连续函数 $f(t)=\prod_i(t-x_i)^2$；组合在其上取值为零，但 $f$ 非负且在有限集之外严格正，故其积分严格正，矛盾。

---
