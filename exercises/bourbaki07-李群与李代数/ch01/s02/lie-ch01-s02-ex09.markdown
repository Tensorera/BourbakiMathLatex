## 题面

**第 9 题**

令$k$为含两个元素的域，$\mathbf{V}$为向量空间$k^3$，$(x_1, x_2, x_3)$为其规范基，且$\mathbf{K}$为$\mathbf{V}$的外代数；它是一个定义在$k$上的 8 维交换代数。令$\mathfrak{g}$为具有基$(e_1, e_2, e_3, e_{12}, e_{13}, e_{23})$的李 K-代数，使得

$$
\left[ e _ {1}, e _ {2} \right] = \left[ e _ {2}, e _ {1} \right] = e _ {1 2} \quad \left[ e _ {1}, e _ {3} \right] = \left[ e _ {3}, e _ {1} \right] = e _ {1 3}, \quad \left[ e _ {2}, e _ {3} \right] = \left[ e _ {3}, e _ {2} \right] = e _ {2 3}
$$

且其他括号均为零。令 $\mathfrak{h}$ 为 $\mathfrak{g}$ 的理想，由 $u = x_{1}e_{1} + x_{2}e_{2} + x_{3}e_{3}$ 生成。作为模，$\mathfrak{h}$ 由 $u$、$[u, e_1] = x_2e_{12} + x_3e_{13}$ , $[u, e_2] = x_1e_{12} + x_3e_{23}$ , $[u, e_3] = x_1e_{13} + x_2e_{23}$。令

$$
v = x _ {1} x _ {2} e _ {1 2} + x _ {1} x _ {3} e _ {1 3} + x _ {2} x _ {3} e _ {2 3}.
$$

$$
\phi \left(e _ {1}\right) = \phi \left(e _ {2}\right) = \phi \left(e _ {3}\right) = 0, \phi \left(e _ {1 2}\right) = x _ {3}, \phi \left(e _ {1 3}\right) = x _ {2}, \phi \left(e _ {2 3}\right) = x _ {1}.
$$

**(b)** 设 $f$ 为从 $\mathfrak{g}$ 到结合 K-代数的线性映射，满足 $f([x,y]) = f(x)f(y) - f(y)f(x)$ 对所有 $x, y$ 中的 $\mathfrak{g}$。证明 $f(v) = f(u)^2$。

**(c)** 由 (a) 和 (b) 推出，李代数 $\mathfrak{g} / \mathfrak{h}$ 到其包络代数的典范映射不是单射。

## 解答

---
