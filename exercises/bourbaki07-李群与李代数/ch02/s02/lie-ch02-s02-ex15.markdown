## 题面

**第 15 题** ¶

设 $\mathrm{X} = \{x, y\}$ 是一个含两个元素的集合，且 $\sigma$ 是李代数 $\mathrm{L}(\mathrm{X})$ 的一个自同构。证明若 $\mathrm{K}$ 是域，则 $\sigma$ 保持 $\mathrm{L}(\mathrm{X})$ 的分次（将习题 14 应用于 $\sigma(x)$ 和 $\sigma(y)$ 的最高次数非零齐次分量）；从而推出 $\operatorname{Aut}(\mathrm{L}(\mathrm{X}))$ 同构于 $\mathbf{GL}(2, \mathrm{K})$。将这些结果推广到环 $\mathrm{K}$ 没有幂零元 $\neq 0$ 的情形。当 $\mathrm{K}$ 含有平方为零的元素 $\varepsilon \neq 0$ 时，证明 $x \mapsto x, y \mapsto y + \varepsilon[x, y]$ 可以延拓为 $\mathrm{L}(\mathrm{X})$ 的一个不保持 $\mathrm{L}(\mathrm{X})$ 的分次的自同构。

## 解答

先设 $K$ 为域，记 $f=\sigma(x)$、$g=\sigma(y)$。它们线性无关。必要时作可逆线性换元，把首齐次分量成比例的那个减去另一个的适当倍数，使两首分量独立。这样的消去不改变两个最高次数中的最大值。记调整后最高次数为 $p,q$。按第 14 题的最后一个权重论证，任何非零李多项式代入 $f,g$ 后的最高次数，恰为该李多项式按权重 $p,q$ 的最高次数，因为两首分量构成自由族。

因 $f,g$ 仍生成 $L(X)$，其权重至多一的李多项式的像必须包含整个二维的次数一分量。因此 $p=q=1$。最大次数在前述调整中未变，故原 $\sigma(x),\sigma(y)$ 也为一次。它们在交换化上给出可逆矩阵，反之任何可逆的线性变换由自由性质给出保持分次的自同构。于是 $\operatorname{Aut}L(X)\simeq\mathbf{GL}_2(K)$。

若 $K$ 无非零幂零元，对任一素理想 $\mathfrak p$，将 $\sigma$ 扩张到 $K/\mathfrak p$ 的分式域；仍为自同构，且自由李代数和 Hall 基随基环扩张保持。域的结论说明 $\sigma(x),\sigma(y)$ 的所有高次 Hall 系数都属于 $\mathfrak p$。交遍全部素理想得这些系数均在幂零根中，即皆为零。因此同一结论成立，交换化给出 $\mathbf{GL}_2(K)$。

最后若 $0\ne\varepsilon$ 且 $\varepsilon^2=0$，固定 $x$ 的两映射 $y\mapsto y\pm\varepsilon[x,y]$ 由自由性延拓为自同态。将它们复合，额外的二次迭代项带系数 $\varepsilon^2$，故各方向复合均恒等。第一个映射的 $\varepsilon[x,y]$ 是非零的二次项（$[x,y]$ 是对应的 Hall 基元，至多差一个符号），所以不保持分次。

---
