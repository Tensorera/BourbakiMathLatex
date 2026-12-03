## 题面

假设 $\mathbf{A} = \mathbf{K}$ 或 $\mathbf{A} = \mathbf{K}(i)$。设 $X$ 是一个 $n$ 阶埃尔米特方阵，元素在 $\mathbf{A}$ 中，使得对每个非空子集 $\mathbf{H}$ ⊂ $[1, n]$，有 $X_{\mathbf{H},\mathbf{H}} \geqslant 0$（第 1 小节命题 3 的记号）。

a) 设 $\lambda$ 是 K 中一个 $>0$ 的元素；证明矩阵 $X + \lambda I$ 是正且非退化的（利用第 1 小节命题 3，对 $n$ 作归纳论证）。

b) 由此推出埃尔米特矩阵 X 是正的。

## 解答

**a)** 对任意非空指标集 $H$，行列式按选取 $\lambda$ 的对角位置展开为
$$
\det(X_H+\lambda I)=\sum_{J\subset H}\lambda^{|H|-|J|}\det X_J,
$$
其中空主式为 $1$。各项非负，空项严格正，故全部主子式严格正，特别是各连续主子式。逐次用这些主子式之比作正交消元，得到对角全正的合同矩阵。因此 $X+\lambda I$ 正且非退化。

**b)** 若某个 $x\ne0$ 的 $x^*Xx<0$，可选 $0<\lambda< -x^*Xx/(x^*x)$。此时 $x^*(X+\lambda I)x<0$，与 a) 矛盾。故 $X$ 为正型。

---
