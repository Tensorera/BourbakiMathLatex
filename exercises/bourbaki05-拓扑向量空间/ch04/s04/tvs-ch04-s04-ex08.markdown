## 题面

对每个整数 $n > 0$ ，设 $a^{(n)}$ 是二重序列 $a^{(n)} = (a_{ij}^{(n)})_{i\geqslant 1,j\geqslant 1}$ ，其定义为：$a_{ij}^{(n)} = j^n$ 对每一对 $(i,j)$ （满足 $i < n$ ），而 $a_{ij}^{(n)} = i^n$ 对每一对 $(i,j)$ （满足 $i\geqslant n$ ）。设 $E$ 是由所有满足如下条件的实数二重序列 $x = (x_{ij})$ 组成的向量空间：对每个整数 $n > 0$ ，有 $p_n(x) = \sum_{i,j}a_{ij}^{(n)}|x_{ij}| < +\infty$ ；诸半范数 $p_n$ 在 E 上定义

一个 Fréchet 空间兼 Montel 空间的拓扑 (IV, 第 60 页, exerc. 11)；E 的对偶 E' 是一个 (DF) 空间兼 Montel 空间（从而是超有界型且自反的），它等同于由所有满足如下条件的序列 $x' = (x'_{ij})$ 组成的空间：至少对一个指标 n，有关系 $\sup |a_{ij}^{(n)}|^{-1} |x'_{ij}| < +\infty$ (IV, 第 47 页, exerc. 1, c))。

**a)** 对每个 $x = (x_{ij}) \in E$ ，令 $y_j = \sum_i x_{ij}$ （对所有 $j \geqslant 1$ ）。证明：$\sum_j |y_j| < +\infty$ ；设 $u(x)$ 表示序列 $(y_i) \in \ell^1(\mathbf{N})$ ；证明 u 是从 E 到 $F = \ell^1(\mathbf{N})$ 中的一个连续线性映射，并且对每个序列 $y' = (y'_j) \in F' = \ell^\infty(\mathbf{N})$ ，$^t u(y')$ 是序列 $(z'_{ij}) \in E'$ ，它由 $z'_{ij} = y'_j$ （对每个指标 i）确定。由此推出：$^t u$ 是从 $\ell^\infty(\mathbf{N})$ 到 $E'$ 的一个对于 $\sigma(E', E)$ 闭的子空间上的单射线性映射，从而 u 对于初始拓扑是从 E 到 $\ell^1(\mathbf{N})$ 上的一个严格态射，且 $^t u$ 是从 $F' = \ell^\infty(\mathbf{N})$ 到 $^t u(F')$ 上的一个同构（对于弱拓扑 $\sigma(F', F)$ 与 $\sigma(E', E)$ ）。

**b)** 设 $M = u^{-1}(0)$ ；则 $M^{\circ} = {}^{t}u(F')$ 。证明：在 ${}^{t}u$ 下，$M^{\circ}$ 上由 $E'$ 的强拓扑诱导的拓扑的原像，是 F 的紧子集上一致收敛的拓扑 (IV, 第 28 页, 定理 1 及第 54 页, exerc. 15)。由此推出：在 $M^{\circ}$ 上，由强拓扑 $\beta(E', E)$ 诱导的拓扑不是强拓扑 $\beta(M^{\circ}, E/M)$ ，并且对于由 $\beta(E', E)$ 诱导的拓扑，$M^{\circ}$ 不是次桶型空间，尽管它是一个超有界型 Montel 空间的闭子空间；另一方面，E/M（它是 Fréchet 空间兼 Montel 空间关于一个闭子空间的商）不是自反的。证明：E/M 中存在一些有界集，它们不是 E 的有界子集的典范像。

## 解答

---
