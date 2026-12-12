## 题面

**第 1 题**

**a)** 设 (W, S) 为 Coxeter 系统，并设 $s_{1}, \ldots, s_{r}$ 是 S 的元素。置 $w = s_{1} \ldots s_{r}$。证明：若 $l_{\mathbb{S}}(w) < r$，则存在两个整数 p、q，满足 $1 \leqslant p < q \leqslant r$，使得 $w = s_{1} \ldots s_{p-1}s_{p+1} \ldots s_{q-1}s_{q+1} \ldots s_{r}$。证明存在严格递增的整数序列 $j(1), \ldots, j(k)$，其各项介于 1 与 r 之间，使得 $(s_{j(1)}, \ldots, s_{j(k)})$ 是 w 的一个约化分解。

**b)** 设 $(\mathbf{W},\mathbf{S})$ 为 Coxeter 系统，且 $X,Y,Z$ 为 $S$ 的三个子集。证明

$$
W _ {X} \cap (W _ {Y}. W _ {Z}) = (W _ {X} \cap W _ {Y}). (W _ {X} \cap W _ {Z})
$$

（证明每个元素 $w \in W_{Y}.W_{Z}$ 都有一个约化分解

$$
(s _ {1}, \ldots , s _ {h}, t _ {1}, \ldots , t _ {k})
$$

其中 $s_i \in Y$、$t_j \in Z$，并使用第 8 项命题 7 的推论 1）。

证明

$$
W _ {X}. \left(W _ {Y} \cap W _ {Z}\right) = \left(W _ {X}. W _ {Y}\right) \cap \left(W _ {X}. W _ {Z}\right).
$$

## 解答

**a)** 取第一个非约化前缀 $s_1\cdots s_q$，其前一前缀约化。乘以 $s_q$ 使长度减一，右交换条件从前一前缀删去一个 $s_p$ 即得 $s_1\cdots s_q$ 的较短表示。再接原后缀，即从整个词删去第 $p,q$ 项。反复删除，终于得到原词的一个约化子词。

**b)** 从 $W_YW_Z$ 的一个拼接词出发，按 a) 删去非约化项，所得约化词仍先用 $Y$ 再用 $Z$。若元素还在 $W_X$，约化词的所有字母均属于 $X$（抛物子群的支集性质）。这给出第一个等式的非平凡包含，反向显然。第二个等式中，设 $w=xy=x'z$，其中 $x,x'\in W_X,\ y\in W_Y,\ z\in W_Z$。则 $y=x^{-1}x'z\in W_Y\cap W_XW_Z$，由已证公式写成 $y=x_1 t$，其中 $x_1\in W_X\cap W_Y,\ t\in W_Y\cap W_Z$。于是 $w=xx_1t$。另一包含直接成立。

---
