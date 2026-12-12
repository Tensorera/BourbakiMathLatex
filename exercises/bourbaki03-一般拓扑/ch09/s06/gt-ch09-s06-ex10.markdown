## 题面

¶ a) 设 X 是可度量化空间，S 是 X 的苏斯林子空间。试证 S 在 X 中是几乎开集（§ 5，习题 6）。[设 P 是波兰空间，g 是 P 到 S 上的连续映射，(Cn, pn, φn) 是 P 的一个筛分，f 是 L(C) 到 P 上的相应连续映射（用第 5 号的记号）；令 h = g∘f，对每个 c ∈ Cn，用 qn(c) 表示由满足 cn = c 的序列 (ck) 组成的 L(C) 的子空间。对每个 c ∈ Cn，令 Fn(c) = h(qn(c))，并令 Un(c) = g(φn(c)) ∃ Fn(c)；用 Wn(c) 表示 D(Un(c))（§ 5，习题 3）与 X 中一个贫集之并，使 Fn(c) ⊂ Wn(c) ⊂ U̅n(c)，从而 Wn(c) 在 X 中是几乎开集。证明

$$
\mathrm{V} _ {n} (c) = \mathrm{W} _ {n} (c) \cap \mathbb {C} \left(\bigcup_ {p _ {n} \left(c ^ {\prime}\right) = c} \mathrm{W} _ {n + 1} \left(c ^ {\prime}\right)\right)
$$

在 X 中是贫集，注意 $\mathbf{F}_n(c) = \bigcup_{p_n(c') = c}\mathbf{F}_{n + 1}(c')$；再证明集 $\mathrm{W}_{n}(c)-\mathrm{F}_{n}(c)$ 包含在诸集 $\mathrm{V}_{m}(d)$ 之并中，其中 $m\geqslant n$，且对每个 m，d 取遍 $C_{m}$ 中满足 $p_{nm}(d)=c$ 的元素。由此证明 $\mathrm{F}_{n}(c)$ 是几乎开集。]

b) 给出连续映射 $f$（从 [0, 1] 到自身）与几乎开集 $\mathbf{B} \subset \mathbf{I}$ 的一个例子，使 $f(\mathbf{B})$ 不是几乎开集。[利用第 IV 章 § 8 习题 16 b)，并证明可取 $\mathbf{B}$ 为康托尔集 $\mathbf{K}$ 的这样的子集，使 $f(\mathbf{B}) = \mathbf{Z}$ 具有 § 5 习题 18 d) 中描述的性质。]

## 解答

**a)** 若苏斯林集 $S$ 非空，由习题 6 a) 选连续满射 $h:\mathbf J\to S\subset X$。对每个有限序列 $s$，令 $F_s=h([s])$，其中 $[s]$ 为 $\mathbf J$ 中以 $s$ 开头的柱集。$F_s=\bigcup_iF_{s^\frown i}$。置
\[
W_s=D(F_s)\cup F_s.
\]
由 §5 习题 3 c)，$F_s\setminus D(F_s)$ 贫，$D(F_s)$ 闭，故 $W_s$ 几乎开，并且 $F_s\subset W_s\subset\bar F_s$。令 $V_s=W_s\setminus\bigcup_iW_{s^\frown i}$。它几乎开且与 $F_s$ 不交，所以 $V_s\subset D(F_s)$。若开集 $O$ 满足 $V_s\triangle O$ 贫，则 $F_s\cap O$ 贫（包含于 $O\setminus V_s$），故 $O$ 不遇到 $D(F_s)$。于是 $V_s$ 不遇到 $O$，从而因其对称差贫而本身贫。

若 $x\in W_\varnothing$ 且不在任何 $V_s$ 内，可递归选一条分枝 $z\in\mathbf J$，使 $x\in W_{z|n}\subset\overline{h([z|n])}$ 对每个 $n$ 成立。由 $h$ 在 $z$ 连续，对 $h(z)$ 的任一小球，足够深的柱集整个映入该球，所以 $x=h(z)$。故 $W_\varnothing\setminus S$ 包含于可数个贫集 $V_s$ 的并；又 $S\subset W_\varnothing$。因此 $S$ 几乎开。空集情形显然。

**b)** 取康托尔函数 $f:[0,1]\to[0,1]$，其对康托尔三分集 $K$ 的限制仍为满射。由 §5 习题 18 d) 取不几乎开的集 $Z\subset[0,1]$，令 $B=K\cap f^{-1}(Z)$。$K$ 无处稠密，故 $B$ 贫，从而几乎开，而 $f(B)=Z$。

---
