## 题面

**第 8 题**

设 A 为一个环，a 为 A 的一个理想。置 $a^{i} = A$ 对 $i \leqslant 0$ 成立，并考虑 A-代数 $\mathcal{A}(\mathfrak{a}) = \sum_{i \in \mathbf{Z}} \mathfrak{a}^{-i} v^{i} \subset \mathrm{A}[v, v^{-1}]$ 及 A-代数 $\mathrm{P}(\mathfrak{a}) = \sum_{i \geqslant 0} \mathfrak{a}^{i} v^{i} \subset \mathrm{A}[v]$。这两个分次 A-代数具有相同的全分式环。证明对于元素 $a \in A$，下列条件等价：

**(i)** 元素 $av$ 属于 $\mathcal{A}(\mathfrak{a})$-代数 $\mathbf{A}[v, v^{-1}]$，且它在 $\mathcal{A}(\mathfrak{a})$ 上整。

**(ii)** P(a)-代数 A[v] 的元素 av 在 P(a) 上整。

**(iii)** 存在整依赖关系：

$$
a ^ {k} + b _ {1} a ^ {k - 1} + \dots + b _ {k} = 0 \quad \text { with } \quad b _ {j} \in \mathfrak {a} ^ {j}.
$$

称 $a$ 关于理想 $\mathfrak{a}$ 整。

## 解答

若有关于 $av$ 的首一整方程，取总 $v$ 次数等于其首项次数 $k$ 的齐次分量。第 $j$ 个系数只有其 $v^j$ 项能参与，该项在两种分次环中都为 $b_jv^j$，$b_j\in\mathfrak a^j$。比较系数即给 (iii)。反之将 (iii) 乘 $v^k$，得到在两种分次环上同时成立的首一方程，故三个条件等价。

「同一全分式环」需要额外条件，也不参与上述推导。若 $\mathfrak a=0$、$A$ 为域，则 $P(\mathfrak a)=A$ 而 $\mathcal A(\mathfrak a)=A[v]$，分式域不同。若 $\mathfrak a$ 含非零因子 $c$，则两者倒置 $c$ 后分别成为 $A_c[v]$ 和 $A_c[v,v^{-1}]$（在扩展环 $cv^{-1}$ 已在）；进一步取全分式环相同。倒置非零因子不改变全分式环，故此附加条件下原断言成立。

---
