## 题面

**第 3 题**

设 G 是一个群，B 是 G 的一个子群，$(\mathrm{C}(w))_{w\in\mathbb{W}}$ 是 G 关于 B 的双陪集族。若存在 W 的一个子集 S，使以下条件得到满足，则称 B 为 G 的 Tits 子群：

**(1)** $C(s)$（其中 $s \in S$）的并集生成 $G$；

**(2)** 对所有 $s \in S$，集合 $B \cup C(s)$ 是 $G$ 的子群，且 $B$ 在 $B \cup C(s)$ 中的指数为 $\geqslant 3$；

**(3)** 对所有 $s \in S$ 和所有 $w \in W$，存在元素 $w' \in W$，使得 $C(s).C(w) \subset C(w) \cup C(w')$。

从现在起，假设 B 是 G 的 Tits 子群，并给定 W 的一个满足条件 (1)、(2) 和 (3) 的子集 S。

**a)** 证明 $C(s)^{-1} = C(s)$ 以及 $C(s).C(s) = B \cup C(s)$ 对所有 $s \in S$ 成立。证明对所有 $s \in S$ 和所有 $w \in W$，存在元素 $w'' \in W$，使得 $C(w).C(s) \subset C(w) \cup C(w'')$。

**b)** 若 $w \in \mathbf{W}$，则 $w$ 的长度（记为 $l(w)$）是最小的整数 $n \geqslant 0$，使得存在 $s_1, \ldots, s_n \in \mathbf{S}$ 满足 $\mathrm{C}(w) \subset \mathrm{C}(s_1) \ldots \mathrm{C}(s_n)$。证明 $l(w)$ 对所有 $w \in \mathbf{W}$ 都是有限的。

设 $u, v \in W$ 满足 $l(u) < l(v)$，并令 $s \in S$。证明：若 $C(v) \subset C(u).C(s)$（分别，$C(v) \subset C(s).C(u)$），则 $C(v) = C(u).C(s)$（分别，$C(v) = C(s).C(u)$）（按 $u$ 的长度作归纳。若 $C(v) \neq C(u).C(s)$，则 $C(u).C(s) = C(u) \cup C(v)$。利用归纳假设，证明存在 $t \in S$ 和 $w \in W$，使得

$$
\mathrm{C} (u) = \mathrm{C} (t). \mathrm{C} (w) \quad \text { with } \quad l (w) = l (u) - 1.
$$

由关系 $\mathrm{C}(v) \subset \mathrm{C}(u).\mathrm{C}(s) = \mathrm{C}(t).\mathrm{C}(w).\mathrm{C}(s)$ 以及 $\mathrm{C}(t).\mathrm{C}(w) = \mathrm{C}(u) \neq \mathrm{C}(v)$，推出存在元素 $w' \neq w$，使得

$C(w') \subset C(w).C(s)$ 且 $C(v) \subset C(t).C(w')$，从而 $l(w') \geqslant l(v) - 1 > l(u) - 1 = l(w)$。归纳假设现在推出

$$
\mathrm{C} (w ^ {\prime}) = \mathrm{C} (w). \mathrm{C} (s).
$$

此外，

$$
\begin{array}{c} \mathrm{C} (t). \mathrm{C} (u). \mathrm{C} (s) = \mathrm{C} (t). \mathrm{C} (t). \mathrm{C} (w). \mathrm{C} (s) = \mathrm{C} (t). \mathrm{C} (w). \mathrm{C} (s) \cup \mathrm{C} (w). \mathrm{C} (s) \\ = \mathrm{C} (u). \mathrm{C} (s) \cup \mathrm{C} (w ^ {\prime}) = \mathrm{C} (u) \cup \mathrm{C} (v) \cup \mathrm{C} (w ^ {\prime}) \end{array}
$$

又有

$$
\mathrm{C} (t). \mathrm{C} (u). \mathrm{C} (s) = \mathrm{C} (t). (\mathrm{C} (u) \cup \mathrm{C} (v)) \supset \mathrm{C} (t). \mathrm{C} (t). \mathrm{C} (w) \supset \mathrm{C} (w),
$$

由于 $w \neq u, v, w'$，这就矛盾了。

**c)** 证明：对所有 $w \in \mathbf{W}$ 和所有 $s \in S$，存在唯一元素，记为 $s.w$（分别为 $w * s$），异于 $w$，并满足

$$
\begin{array}{c} \mathrm{C} (s. w) \subset \mathrm{C} (s). \mathrm{C} (w) \subset \mathrm{C} (w) \cup \mathrm{C} (s. w) \\ (\text {resp.} \mathrm{C} (w * s) \subset \mathrm{C} (w). \mathrm{C} (s) \subset \mathrm{C} (w) \cup \mathrm{C} (w * s)). \end{array}
$$

（按 $l(w)$ 归纳证明 $C(s).C(w) \neq C(w)$。为此，写成

$$
\mathrm{C} (w) = \mathrm{C} (u). \mathrm{C} (t)
$$

其中 $t \in S$、$u \in W$，且 $l(w) = l(u) + 1$。若 $C(s).C(w) = C(w)$，则

$$
\mathrm{C} (s). \mathrm{C} (u). \mathrm{C} (t) = \mathrm{C} (u). \mathrm{C} (t)
$$

在右边乘以 $\mathrm{C}(t)$，得到 $\mathrm{C}(u) \cup \mathrm{C}(w) = \mathrm{C}(s).\mathrm{C}(u) \cup \mathrm{C}(w)$。由于归纳假设给出 $\mathrm{C}(u) \neq \mathrm{C}(s).\mathrm{C}(u)$，由 b) 得

$$
\mathrm{C} (s). \mathrm{C} (u) = \mathrm{C} (w),
$$

从而

$$
\mathrm{C} (u) \subset \mathrm{C} (s). \mathrm{C} (s). \mathrm{C} (u) = \mathrm{C} (s). \mathrm{C} (w) = \mathrm{C} (w),
$$

这是荒谬的）。

**d)** 设 $s \in S$。证明映射 $p_s: w \mapsto s.w$（分别为 $q_s: w \mapsto w * s$）是 $W$ 的一个置换，并且 $p_s^2 = \operatorname{Id}(\operatorname{resp.} q_s^2 = \operatorname{Id})$。证明 $p_s \circ q_t = q_t \circ p_s$ 对所有 $s, t \in S$ 成立（研究 $C(s).C(w).C(t)$（其中 $w \in W$）的乘积，并证明 $(s.w) * t \in \{w, s.w, w * t, s.(w * t)\}$；证明 $(s.w) * t \notin \{s.w, w * t\}$，并证明若 $(s.w) * t = w$，则 $s.w = w * t$ 且 $w = s.(w * t)$）。

**e)** 证明由 $p_{s}$（分别为 $q_{s}$）在 $s \in S$ 中生成的置换群 P（分别为 Q）在 W 上单纯传递地作用（为证明 P 是传递的，使用 (2) 并按第 1 项引理 1 的方法论证；为证明 P 是单纯传递的，使用 d)）。推出 W 有唯一的群结构，使得映射 $p \mapsto p(e)$

（其中 $e$ 表示 $W$ 中满足 $B = C(e)$ 的元素）是从 $P$ 到 $W$ 的同构。映射 $q \mapsto q(e)$ 于是也是同构；此外，$s.w = w * s = sw$ 对所有 $s \in S$ 和所有 $w \in W$ 成立，且 $C(w)^{-1} = C(w^{-1})$。

**f)** 证明对 $(W,S)$ 是一个 Coxeter 系统，并推广第 4 项的结果。

**g)** 设 X 是 S 的一个子集，$W_{X}$ 是由 X 生成的 W 的子群。证明并集 $G_{X}$，它由 $C(w)$（其中 $w \in W_{X}$）组成，是 G 的子群，并且第 5 项定理 3 仍然成立。证明 B 是 $G_{X}$ 的 Tits 子群。推广第 5 项命题 2 和 3，以及第 6 项定义 2、命题 4 和定理 4。证明 S 正是 $w \in W$ 中满足 $B \cup C(w)$ 是异于 B 的 G 的子群的那些元素的集合。因此，Coxeter 系统 (W, S) 和群 W（称为 (G, B) 的 Weyl 群）只依赖于 (G, B)。

**h)** 设 N 是 G 的一个子群，满足 $B \cap N$ 在 N 中正规，并且每个关于 B 的双陪集 $C(w)$ 与 N 的交是关于 $B \cap N$ 的一个双陪集。证明群 $N/(B \cap N)$ 可以认作 W，并且 $(G, B, N, S)$ 是一个 Tits 系统。

## 解答

---
