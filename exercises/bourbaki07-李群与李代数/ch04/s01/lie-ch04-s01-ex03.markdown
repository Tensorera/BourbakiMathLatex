## 题面

**第 3 题**

设 $(\mathbf{W},\mathbf{S})$ 为 Coxeter 系统，$\mathbf{X},\mathbf{Y}$ 为 $\mathbf{S}$ 的两个子集。令 $a\in W$。证明存在唯一的最短元素 $w\in W_X a W_Y$，并且每个元素

$$
w ^ {\prime} \in W _ {X} a W _ {Y}
$$

可以写成 $w' = xwy$ 的形式，其中 $x \in W_X, y \in W_Y$，且 $l(w') = l(x) + l(w) + l(y)$（取 $W_X aW_Y$ 中的最短元素并使用习题 1）。称元素 $w \in W$ 为 $(X,Y)$-约化的，如果它是双陪集 $W_X aW_Y$ 中的最短元素。

证明：若 $w$ 是 $(X, \emptyset)$-约化的，则有 $l(xw) = l(x) + l(w)$ 对所有 $x \in W_X$ 成立，并且 $W$ 的每个元素都能唯一地写成 $xw$ 的形式，其中 $x \in W_{X}$，而 w 是 $(X, \varnothing)$-约化的。证明元素 $w \in W$ 是 $(X, \varnothing)$-约化的，当且仅当 $l(xw) > l(w)$ 对所有 $x \in X$ 成立（将 w 写成 $yw'$ 的形式，其中 $y \in W_{X}$，而 $w'$ 是 $(X, \varnothing)$-约化的）。

证明 $w \in W$ 是 $(X, Y)$-约化的，当且仅当 w 同时是 $(X, \varnothing)$-约化的和 $(\varnothing, Y)$-约化的。

## 解答

---
