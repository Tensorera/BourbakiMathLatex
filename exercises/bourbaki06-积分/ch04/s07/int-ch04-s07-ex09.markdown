## 题面

设 Y 是这样一个拓扑空间，其底集为乘积 $I \times \{-1,0,1\}$ （在 $R^{2}$ 中），其中 $I = [0,1]$ ；对每个 $a \in I$ 及每个 $\varepsilon > 0$ ，令 $U_{a,\varepsilon}$ 为由 $(x,y) \in Y$ （满足 $|x - a| \leqslant \varepsilon$ 且 $(x,y)$ 异于 $(a,1)$ 与 $(a,-1)$ ）组成的集；诸集 $\{(x,y)\}$ （$y \neq 0$ 且 $x \in I$ ）与诸集 $U_{a,\varepsilon}$ 一起构成 Y 上一个拓扑的基，对此拓扑 Y 是一个不可度量化的紧空间（参看 GT, IX, §2 习题 13 d)）。用 X 表示 Y 与一个化为单点 $\omega$ 的集的拓扑和空间。设 $\mathcal{H}$ 为 X 上满足下式的连续有限数值函数 $h$ 所成之集：

$$
h (x, 0) = \frac {1}{2} \bigl (h (x, 1) + h (x, - 1) \bigr)
$$

对一切 $x \in I$ 成立，且 $h(\omega) = \int_0^1 h(x, 0) dx$ 。试证 $\operatorname{Ch}_{\mathcal{H}}(X)$ 由点 $(x, y)$ （满足 $y \neq 0$ 且 $x \in I$ ）组成，但不存在 X 上质量为 1 的正测度 $\mu$ 使 $h(\omega) = \mu(h)$ 对一切 $h \in \mathcal{H}$ 成立且 $\mu(X - \operatorname{Ch}_{\mathcal{H}}(X)) = 0$ 。

## 解答

---
