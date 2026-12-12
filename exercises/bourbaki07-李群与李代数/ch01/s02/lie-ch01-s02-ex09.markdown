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

**(a)** 题面漏去的要求是证明 $v\notin\mathfrak h$。括号值都属中心，所以题列四个向量确实张成 $u$ 生成的理想。按题给的 $K$-线性形式 $\phi$，$\phi(u)=0$，而 $\phi([u,e_i])$ 是两个相等的二次单项式之和，故三个值都为零。但是
$$
\phi(v)=3x_1x_2x_3=x_1x_2x_3\ne0
$$
在特征二的外代数中成立。因此 $v\notin\mathfrak h$。

**(b)** 展开 $f(u)^2$，平方项因 $x_i^2=0$ 消失。对每个 $i<j$，交叉项的和是 $x_ix_j(f(e_i)f(e_j)+f(e_j)f(e_i))=x_ix_j f(e_{ij})$，因为特征二时加号就是减号。相加得 $f(u)^2=f(v)$。

**(c)** 把（b）用于从 $\mathfrak g$ 经商映至 $U(\mathfrak g/\mathfrak h)$ 的典范李同态。$u$ 的像为零，故 $v$ 的像也为零，但（a）表明 $v+\mathfrak h\ne0$。

---
