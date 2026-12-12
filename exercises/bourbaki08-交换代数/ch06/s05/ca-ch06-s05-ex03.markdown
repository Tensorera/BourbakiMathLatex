## 题面

**第 3 题** ¶

设 A 为 Noether 整环，K 为其分式域，$\mathcal{T}_{u}$ 为拓扑 $\mathcal{T}_{u}(\mathrm{A})$，$\mathcal{T}_{\mathrm{K}}$ 为 K 上的相应拓扑（习题 1）。

**(a)** 若 A 是 Jacobson 根为 $\mathfrak{r} \neq 0$ 的 Zariski 环，且 A 关于 r-进拓扑完备，证明 A 关于拓扑 $\mathcal{T}_u$ 完备（一般拓扑，第三章 § 3，第 5 节，命题 9 的推论 2）。

**(b)** 假设  非离散且由 $\mathcal{T}_{\mathbf{K}}$ 上的赋值 $v$$\mathbf{K}$ 定义。证明 v 是离散赋值，且 $v$ 是 v 的环 $\mathbf{A}$ 的开子环；并证明逆命题。（利用蕴含 $\mathbf{V}$ 的假设以及 §4 第 1 节的命题 1，可设 $v$$\mathbf{A} \neq \mathbf{K}$。利用 $\mathbf{A} \subset \mathbf{V}$ 在 $\mathbf{A}$ 下是开的事实，证明 $\mathcal{T}_{\mathbf{K}}$ 是有限生成的 A-模，并使用 §3，第 5 节的命题 9 得出结论。对逆命题，注意 $\mathbf{V}$ 是局部环，其中极大理想 $\mathbf{A}$ 与 (0) 是唯一的素理想，因而其中每个理想 $m$ 都是 $a \neq 0$-准素理想。此时 $m$ 的整闭包为 $\mathbf{A}$。给出 $\mathbf{V}$ 的例子（令 $\mathbf{A} \neq \mathbf{V}$ 为形式幂级数环 $\mathbf{V}$，其中 k 为域）。$k[[T]]$$k$，其中 k 为域）。

**(c)** 推出一个非离散完备拓扑域的例子，其拓扑不是局部逆有界的（使用 (b) 和习题 2）。

## 解答

**(a)** 每个 $\mathfrak r^n$ 非零，故 $\mathcal T_u$ 比 $\mathfrak r$-进拓扑细。每个理想 $\mathfrak a$ 对后者闭，因为对有限生成 $A$-模 $A/\mathfrak a$ 的 Krull 交定理给出 $\bigcap_n(\mathfrak a+\mathfrak r^n)=\mathfrak a$。因此 $\mathcal T_u$-Cauchy 滤子在 $\mathfrak r$-进拓扑下的极限 $x$ 属于每个最终包含该滤子的陪集 $x_{\mathfrak a}+\mathfrak a$，从而也是 $\mathcal T_u$-极限。

**(b)** 正确的表述是：该拓扑可由一个离散赋值定义，且 $A$ 是相应赋值环的开子环。具体给出的 $v$ 可先作不改变拓扑的合成商。事实上，$A$ 有界，所以 $v(A\setminus\{0\})$ 有共同下界。由所有这么得到的负值生成的凸子群 $H$ 为真子群：有限个负值之和仍是 $A$ 中元素的值，因而受同一下界约束。商赋值 $w=v\bmod H$ 与 $v$ 的零邻域基互相共尾，且其赋值环 $V$ 包含 $A$。由 $A$ 开，存在非零 $d\in A$ 使 $dV\subset A$。因 $A$ Noether，子模 $dV$ 有限生成，故 $V$ 有限生成且整于 $A$，也为 Noether 环。一个非域的 Noether 赋值环是离散赋值环。因此 $V$ 也正是 $A$ 在 $K$ 中的整闭包。

反过来，若 $A$ 是离散赋值环 $V$ 的 Noether 开子环，同样由 $dV\subset A$ 得 $V$ 有限且整于 $A$。整扩张的上升与极大理想收缩定理说明 $A$ 是一维局部环；其非零真理想均以极大理想为根。只需验证零邻域基：对任意非零 $a\in A$，有 $adV\subset aA$；对 $V$ 的任一零邻域 $U$，可取 $0\ne b\in A\cap U$ 使 $bV\subset U$，此时 $bA\subset U$。故二拓扑相同。

例如取非平凡有限域扩张 $k/k_0$，$V=k[[T]]$，$A=k_0+Tk[[T]]$。$A$ 含 $TV$ 且严格小于 $V$，又是有限 $k_0[[T]]$-模，故 Noether。题面若要求原先给定的 $v$ 本身离散，则有反例：对 $k=k_0(U)$，在 $k((T))$ 上取 $(\operatorname{ord}_T x,\operatorname{ord}_U(\text{首系数}))$，按字典序排列。它有秩二，但对 $A=k[[T]]$ 定义相同的 $T$-进拓扑。

**(c)** 取正特征域 $k$，$A=k[[X,Y]]$，$K=\operatorname{Frac}(A)$。由 (a) 和第 1 题，$K$ 是非离散完备拓扑域。它的拓扑不能由赋值定义，否则 (b) 导致 $A$ 的维数为一。正特征域的任何绝对值都是非阿基米德的：二项展开中整数系数的绝对值一致有界，对 $(x+y)^n$ 应用三角不等式再开 $n$ 次根即得强三角不等式。故也不能由绝对值定义。第 2 题推出该拓扑非局部逆有界。

---
