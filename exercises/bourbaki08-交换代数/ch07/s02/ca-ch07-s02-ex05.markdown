## 题面

**第 5 题**

**(a)** 设 k 为域，K 为有理函数域 $k(\mathbf{X}, \mathbf{Y})$，即 k 上两个不定元的有理函数域；A 为一个不定元上的多项式环 K[Z]，它是主理想整环。令 L 为 $k(\mathbf{Z}, \mathbf{X} + \mathbf{Y}\mathbf{Z})$ 的子域 $k(\mathbf{X}, \mathbf{Y}, \mathbf{Z})$；证明 $A \cap L$ 不是 Dedekind 整环（证明这个环中存在非零且不是极大理想的素理想 $\neq 0$）。

**(b)** 设 A 为非主理想整环的 Dedekind 整环，且其理想类群 C(A) 是有限的 *（有限代数扩张 Q 的整数环具有此性质）。* 令 $(\mathfrak{a}_{j})_{1 \leqslant j \leqslant r}$ 为 A 的分式理想群 I(A) 模去 $\neq 0$ 的分式主理想子群的代表系，该代表系由 A 的整理想组成；令 $p_{i} (1 \leqslant i \leqslant s)$ 为至少整除某个 $a_{j}$ 的素理想。令 S（分别为 T）

表示由 $x \in \mathbf{A}$ 满足 $v_{\mathfrak{p}_i}(x) = 0$ 对所有 $i$ 组成的乘性集（分别地，由 1 以及满足 $x \in \mathbf{A}$ 且 $v_{\mathfrak{q}}(x) = 0$ 的、其中 $\mathfrak{q}$ 异于 $\mathfrak{p}_i$ 的所有素理想，并且满足 $v_{\mathfrak{p}_i}(x) \geqslant 1$ 对所有 $i$ 的元素组成；假设蕴含 $\mathbf{T}$ 不退化为 1）。证明 $S^{-1}\mathbf{A}$ 和 $T^{-1}\mathbf{A}$ 是主理想整环，且 $A = (S^{-1}A) \cap (T^{-1}A)$。

## 解答

**(a)** 按题意 $L=k(Z,X+YZ)\subset k(X,Y,Z)$。置 $W=X+YZ$，则 $k[X,Y,Z]=k[Z,W,Y]$。令 $R=k[Z,W]$，显然 $R\subset A\cap L$。对 $f/g\in\operatorname{Frac}R$ 取既约表示；由于加一个独立变量不改变互素性，$f,g$ 在 $k[X,Y,Z]$ 中也互素。若 $f/g\in A=k(X,Y)[Z]$，则 $g$ 的每个不可约因子都整除某个 $k[X,Y]$ 的非零元，因而在换回 $W=X+YZ$ 后其 $Z$ 次数必须为零。

可是 $R$ 中的非恒定多项式 $h(Z,W)$ 代入后一定含正次数的 $Z$：再令 $X=0$，不同单项式 $Z^iW^j$ 给出不同的 $Y^jZ^{i+j}$，无法消去非恒定项。因此 $g$ 无不可约因子，即为单位，$A\cap L=R=k[Z,W]$。其中 $(Z)$ 是非零素理想而商为 $k[W]$ 非域，所以不是 Dedekind 环。

**(b)** 对不在列表中的任一素理想 $\mathfrak q$，近似命题给一个在它上取值 $1$、在所有 $\mathfrak p_i$ 上取值零且其余取非负值的 $s\in S$。故 $S^{-1}A$ 恰保留 $\mathfrak p_i$。它是半局部 Dedekind 环，因而是主理想整环：对留下的有限个素理想的任意指数，可用近似同时给出一个元素，其主理想实现这些指数。$T$ 恰遇到全部 $\mathfrak p_i$，不遇其余素理想（且 $T$ 非平凡；也可由类群有限使每个 $\mathfrak p_i$ 的某个正幂为主，再把生成元相乘）。$T^{-1}A$ 的类群是 $C(A)$ 模去这些 $\mathfrak p_i$ 的类。该类族生成整个 $C(A)$，因为每个代表 $\mathfrak a_j$ 都由这些素理想分解，故 $T^{-1}A$ 也为主理想整环。两次局部化保留的本性赋值恰为互补两族，故由赋值交表示，
$A=S^{-1}A\cap T^{-1}A$。

---
