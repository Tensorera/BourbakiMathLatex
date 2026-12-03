## 题面

**第 19 题**

第 4 节的约定除非另有说明均有效。

**(a)** 令$\mathfrak{g}$为李代数。令$\mathfrak{S}$为$\mathfrak{g}$的导子李代数。$\mathfrak{g}^{[k]}$的特征理想（在$\mathfrak{g}$中）按如下归纳方式定义：$\mathfrak{g}^{[0]} = \mathfrak{g}$，且$\mathfrak{g}^{[k+1]}$是由$\mathfrak{g}$中的 Dx 生成的子空间（$\mathrm{D} \in \mathfrak{S}, x \in \mathfrak{g}^{[k]}$）。以下条件等价：(1)$\mathfrak{g}$的每个导子都是幂零的；(2)当$\mathfrak{g}^{[k]} = \{0\}$在$k$充分大时成立；(3)$\mathfrak{g}$的全纯代数是幂零的。若这些条件成立，则$\mathfrak{g}$称为特征幂零。这样的代数是幂零的。

**(b)** 验证下述乘法表定义了一个 8 维李代数：

$$
\begin{array}{r} \left[ x _ {1}, x _ {2} \right] = x _ {3}, \quad \left[ x _ {1}, x _ {3} \right] = x _ {4}, \quad \left[ x _ {1}, x _ {4} \right] = x _ {5}, \quad \left[ x _ {1}, x _ {5} \right] = x _ {6} \\ \left[ x _ {1}, x _ {6} \right] = x _ {8}, \quad \left[ x _ {1}, x _ {7} \right] = x _ {6}, \quad \left[ x _ {2}, x _ {3} \right] = x _ {5}, \quad \left[ x _ {2}, x _ {4} \right] = x _ {6} \\ \left[ x _ {2}, x _ {5} \right] = x _ {7}, \quad \left[ x _ {2}, x _ {6} \right] = 2 x _ {8}, \quad \left[ x _ {3}, x _ {4} \right] = - x _ {7} + x _ {8}, \quad \left[ x _ {3}, x _ {5} \right] = - x _ {8} \end{array}
$$

且$[x_i, x_j] = 0$在$i + j > 8$时成立；证明

$$
\begin{array}{c c} \mathcal {C} ^ {2} \mathfrak {g} = \sum_ {i = 3} ^ {8} \mathrm{K} x _ {i}, & \mathcal {C} ^ {3} \mathfrak {g} = \sum_ {i = 4} ^ {8} \mathrm{K} x _ {i}, \\ & \mathcal {C} ^ {6} \mathfrak {g} = \mathrm{K} x _ {8}, \quad \mathcal {C} ^ {7} \mathfrak {g} = \{0 \}, \end{array} \quad \begin{array}{c c} \mathcal {C} ^ {4} \mathfrak {g} = \sum_ {i = 5} ^ {8} \mathrm{K} x _ {i}, & \mathcal {C} ^ {5} \mathfrak {g} = \sum_ {i = 6} ^ {8} \mathrm{K} x _ {i}, \\ & [ \mathcal {C} ^ {2} \mathfrak {g}, \mathcal {C} ^ {2} \mathfrak {g} ] = \mathrm{K} x _ {7} + \mathrm{K} x _ {8}, \end{array}
$$

并且$\mathcal{C}^2\mathfrak{g}$到$\mathcal{C}^4\mathfrak{g}$的输运子空间是$\sum_{i=2}^{\infty}\mathrm{Kx}_i$。推出每个$\mathfrak{g}$的导子$\mathrm{D}x_i = \sum_{j=1}^{8}u_{ij}x_j$均由公式定义。再证明：当 K 的特征不为 2 时，$u_{ii} = 0$对所有$i$均成立，从而$\mathfrak{g}$是特征幂零的。

**(c)** 若 K 的特征为$\neq2$，证明 (b) 中的李代数 g 不是任何李代数的导代数。（若 g = Dh，先证明 h 是幂零的。注意$\dim g/Dg = 2$；结合习题 7 (c) 得到矛盾。）

## 解答

---
