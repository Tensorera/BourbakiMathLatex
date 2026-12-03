## 题面

**第 20 题**

沿用第 2 项的记号，并假设 k 可交换。考虑以下情形：

$(B_{l})\ n=2l+1\ (with\ l\geqslant1),\ k\ is\ of\ characteristic\neq2\ and\ k^{n}\ is\ equipped$ 配备二次型 $Q=x_{1}x_{n}+\cdots+x_{l}x_{l+2}+x_{l+1}^{2};$

$(C_{l}) \ n = 2l \ (\text{其中 } l \geqslant 1) \ \text{且} \ k^{n} \ \text{配备交错型 } \Phi \ \text{使得 } \Phi(e_{i}, e_{j}) = 0 \ \text{对} \ 1 \leqslant i \leqslant n, \ 1 \leqslant j \leqslant n \ \text{且} \ i \leqslant j, \ \text{除非} \ i \leqslant l, \ j = n + 1 - i, \ \text{此时} \Phi(e_{i}, e_{j}) = 1;$

$(D_{l})\ n = 2l \text{ (其中 } l \geqslant 2), k \text{ 的特征 } \neq 2 \text{ 且 } k^{n} \text{ 配备二次型 } Q = x_{1}x_{n} + \cdots + x_{l}x_{l+1}.$

以 $G_{1}$ 表示特殊正交群 $\mathbf{SO}(Q)$（情形 $(B_{l})$ 和 $(D_{l})$），并表示辛群 $\mathbf{Sp}(\varPhi)$（情形 $(C_{l})$）。置

$$
\mathrm{B} _ {1} = \mathrm{G} _ {1} \cap \mathrm{B}, \quad \mathrm{N} _ {1} = \mathrm{G} _ {1} \cap \mathrm{N} \text {and} \mathrm{T} _ {1} = \mathrm{G} _ {1} \cap \mathrm{T} = \mathrm{B} _ {1} \cap \mathrm{N} _ {1}.
$$

**a)** 证明 $N_{1}$ 在直线 $ke_{i}$ 集合上的作用定义了一个同态：其定义域为 $N_{1}$，核为 $T_{1}$，且满射到 $W_{1}$（它是 $S_{n}$ 的子群），从而可将 $W_{1}$ 认作 $N_{1}/T_{1}$。证明 $W_{1}$ 是由下列元素生成的 $S_{n}$ 的子群：

$\sigma_{j} = s_{j}s_{n - j}$（$1\leqslant j <   l$）以及 $\sigma_l = s_{l - 1}s_ls_{l - 1}$，情形 $(\mathrm{B}_l)$；

$\sigma_{j} = s_{j}s_{n - j}$（$1\leqslant j <   l$）以及 $\sigma_l = s_l$，情形 $(C_l)$；

$$
\text { the } \sigma_ {j} = s _ {j} s _ {n - j} \text { for } 1 \leqslant j <   l \text { and by } \sigma_ {l} = s _ {l - 1} s _ {l} s _ {l - 1} s _ {l} s _ {l + 1} s _ {l} \text { in case } (D _ {l}).
$$

**b)** 令 $S_{1}$ 为由 $\sigma_{j}$（其中 $1 \leqslant j \leqslant l$）组成的集合。证明 $(\mathrm{G}_{1}, \mathrm{B}_{1}, \mathrm{N}_{1}, \mathrm{S}_{1})$ 是一个 Tits 系统（要证明 $G_{1}$ 的由 $B_{1}$ 和 $N_{1}$ 生成的子群 H 等于整个 $G_{1}$，按《代数》第 II 章 §10 第 13 项论证），注意到 H 包含 $G_{1}$ 的下三角子群，并且对于任意 $\xi_{i} \in k$（$2 \leqslant i \leqslant n$），存在矩阵 $b = (b_{ij}) \in B_{1}$，满足 $b_{11} = 1$、$b_{1i} = \xi_{i}$（$2 \leqslant i \leqslant n - 1$），且 $b_{1n} = \xi_{n}$（情形 $(\mathrm{C}_{l})$），而 $b_{1n} = 0$（情形 $(\mathrm{B}_{l})$ 和 $(\mathrm{D}_{l})$）。然后仿照第 2 项，引入子群 $G_{1,j} = G_{1} \cap (G_{j}, G_{n-j})$（$1 \leqslant j < l$）以及子群 $G_{1,l}$，其元素固定 $G_{1}$

$e_i$（$i \neq l, l + 1, l + 2$）以及由 $e_l, e_{l+1}$ 和 $e_{l+2}$ 生成的子空间，情形 $(B_l)$；

$e_{i}$（$i \neq l, l + 1$）以及由 $e_{l}$ 和 $e_{l+1}$ 生成的平面，情形 $(\mathrm{C}_{l})$；$e_{i}$（对于 i < l - 1 或 $i > l + 2$）以及由 $e_{l-1}$ 和 $e_{l+1}$、$e_{l}$ 和 $e_{l+2}$ 生成的两个平面，情形 $(\mathrm{D}_{l})$。

证明 $G_{1,j}$ 分别可以认作 $\mathbf{GL}(2,k)$、$\mathbf{SL}(2,k)$ 或习题 19 中的特殊正交群。

$^{*}c)$ 证明群 $W_{1}$ 的 Coxeter 图在上述三种情形中分别为 $(B_{l})$、$(C_{l})$ 或 $(D_{l})$ 型（第 VI 章，§4，第 1 项）。

$d$）证明：对 $\mathbf{S}_1$ 的任意子集 X，子群 $\mathbf{G}_{1\mathbf{X}}$ 由满足 $g\in \mathbf{G}_1$ 且 $g(\mathrm{V}_i) = \mathrm{V}_i$ 对所有 $i$（其中 $\sigma_{i}\notin \mathbf{X}$）的元素组成；但在情形 $(\mathrm{D}_l)$ 中，若 $\mathrm{V}_{r - 1}$ 表示由 $e_1,\dots ,e_{r - 1}$ 和 $e_{r + 1}$ 生成的子空间，则同一断言成立。仿照习题 18 b)，推出存在一个双射 $j$，从与 $(\mathrm{G}_1,B_1)$ 相关的建筑到满足 $\neq 0$ 的全各向同性子空间集合（情形 $(\mathrm{B}_l)$ 和 $(\mathrm{C}_l)$），以及维数满足 $\neq 0$ 且 $\neq r - 1$ 的全各向同性子空间集合（情形 $(\mathrm{D}_l)$）。证明 I 的点 $a_1,\ldots ,a_k$ 属于同一个面，当且仅当 $\{j(a_1),\dots ,j(a_k)\}$ 是一个旗。

## 解答

---
