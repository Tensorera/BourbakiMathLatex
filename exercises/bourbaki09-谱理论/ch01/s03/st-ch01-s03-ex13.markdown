## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为 Banach 代数 $\ell^{2}(\mathbf{N})$（习题 3）。设 $\mathrm{A}_{0}$ 为由具有限支撑的序列组成的子代数。设 B 为 $\mathrm{A}_{0}$ 与 $\mathbf{C}$ 的直和，赋以乘法 $(f,\alpha)(g,\beta)=(fg,0)$（对 $f,g\in\mathrm{A}_{0},\alpha,\beta\in\mathbf{C}$）以及范数

$$
\left\| (f, \alpha) \right\| = \sup \left(\left\| f \right\|, \left| \alpha - \sum_ {n} f (n) \right|\right).
$$

**a)** 完备化代数 $\widehat{\mathbf{B}}$ 是一个交换 Banach 代数，其根 R 为 $\mathbf{C} \cdot (0,1)$，且 $\widehat{\mathbf{B}}/\mathbf{R}$ 等距同构于 A。

**b)** 设 $\pi\colon\widehat{\mathrm{B}}\to\widehat{\mathrm{B}}/\mathrm{R}$ 为典范态射。不存在 $\mathrm{B}_{1}$（$\widehat{\mathrm{B}}$ 的、与 R 互补的子代数）使 $\pi|\mathrm{B}_{1}\colon\mathrm{B}_{1}\to\widehat{\mathrm{B}}/\mathrm{R}=\mathrm{A}$ 是同胚。（设 $\mathrm{B}_{1}$ 是这样一个子代数。设 $u_{n}\in\mathrm{A}$ 满足 $u_{n}(n)=1$、$u_{n}(m)=0$（当 $m\neq n$）。设 $e_{n}\in\mathrm{B}_{1}$ 满足 $\pi(e_{n})=u_{n}$。证明 $e_{n}\in\mathrm{A}_{0}$，且 $\sum_{n=1}^{\infty}\frac{1}{n}u_{n}$ 在 A 中收敛，而 $\sum_{n=1}^{\infty}\frac{1}{n}e_{n}$ 在 $\widehat{\mathrm{B}}$ 中不收敛。）

## 解答

a) 以 $(f,\alpha)\mapsto(f,\alpha-\sum f)$ 作等距坐标变换，完备化底层即 $\ell^2\times\mathbb C$ 的最大范数直积。在新坐标中乘积为 $(fg,-\sum fg)$，Cauchy–Schwarz 给其绝对界及连续性。第二坐标轴是平方零理想，第一坐标投影的商为半单的 $\ell^2$，故根恰好该轴。商范数直接等于 $\|f\|_2$。

b) 任一代数补中的 $u_n$ 提升必须幂等，因为投影限制为代数同构，而其唯一幂等提升在新坐标为 $(u_n,-1)$（旧坐标为 $(u_n,0)$），由平方公式可见。$\sum n^{-1}u_n$ 在 $\ell^2$ 中收敛；而提升的部分和第二坐标为 $-\sum_{n\le N}1/n$，不收敛，排除了连续逆。

---
