## 题面

设 B 是交换域 K 上一个次数为 n 的有限代数。对 B 的任一元素 b，用 $\mathrm{Pm}_{\mathrm{B}/\mathrm{K}}(b;\mathrm{X})$ 表示 b 在 K 上的最小多项式（V, §3, No. 1, 第 16 页）。我们有 $\mathrm{Pm}_{\mathrm{B}/\mathrm{K}}(b;\mathrm{X})=\mathrm{Pm}_{\mathrm{B}^{\circ}/\mathrm{K}}(b;\mathrm{X})$。

a) 证明 $\mathrm{Pm}_{\mathrm{B / K}}(b;\mathrm{X})$ 整除 $\mathrm{Pc}_{\mathrm{B / K}}(b;\mathrm{X})$，而后者整除 $(\mathrm{Pm}_{\mathrm{B / K}}(b;\mathrm{X}))^n$。

b) 对 K 的每个扩张 L，我们有 $\mathrm{Pm}_{\mathrm{B}_{(\mathrm{L})}/\mathrm{L}}(1 \otimes b; \mathrm{X}) = \mathrm{Pm}_{\mathrm{B}/\mathrm{K}}(b; \mathrm{X})$。

c) 设 $(e_i)_{i\in \mathrm{I}}$ 是 B 在 K 上的一组基，$\mathbf{Y} = (\mathrm{Y}_i)_{i\in \mathrm{I}}$ 是一族变量。代数 B 关于基 $(e_i)$ 的主多项式（记作 $\mathrm{P}((e_i);\mathrm{X};\mathbf{Y})$，或简记为 $\mathrm{P}(\mathrm{X};\mathbf{Y})$）是 $\mathrm{K}(\mathbf{Y})$ 上元素 $\sum_{i\in \mathrm{I}}\mathrm{Y}_i e_i$（属于 $\mathrm{B}_{(\mathrm{K}(\mathbf{Y}))}$）的最小多项式。\*证明它属于 $\mathrm{K}[\mathrm{X};\mathbf{Y}]$（参看 AC, VII, §3, n° 5, 第 230 页，引理 1 与定理 2）。

d) 设 $(e_{i}^{\prime})$ 是 B 在 K 上的另一组基，$(\lambda_{ij})$ 是以 K 为元素的矩阵，使得 $e_{i} = \sum_{j} \lambda_{ij} e_{j}^{\prime}$（对 $i \in I$）；若令 $Y_{i}^{\prime} = \sum_{j} \lambda_{ji} Y_{j}$，则 $\mathrm{P}((e_{i}); \mathrm{X}; \mathbf{Y}) = \mathrm{P}((e_{i}^{\prime}); \mathrm{X}; \mathbf{Y}^{\prime})$。设 $b = \sum_{i} \beta_{i} e_{i}$ 是 B 的一个元素；多项式 $\mathrm{P}((e_{i}); \mathrm{X}; \beta_{1}, \ldots, \beta_{n})$ 与基 $(e_{i})$ 的选取无关；我们把它称为 b 在 K 上的主多项式。它整除 $\mathrm{Pc}_{\mathrm{B/K}}(b; \mathrm{X})$，且是 $\mathrm{Pm}_{\mathrm{B/K}}(b; \mathrm{X}).*$ 的倍式。

e) 设 $B'$ 是另一个有限次数的 K-代数；对适当的基，计算代数 $B \times B'$ 的主多项式。

## 解答

a) 乘法算子 $L_b$ 与元素 $b$ 有同一最小多项式，因为 $q(L_b)=L_{q(b)}$，在 $1$ 处求值可检测是否为零。右乘亦同。Cayley–Hamilton 给第一个整除。在分裂域中，特征多项式的每个根也是最小多项式的根，且其重数至多 $n$，所以特征多项式整除最小多项式的 $n$ 次幂。首一除法确保整除下沉到 $K$。

b) 最小次数由 $1,b,b^2,\ldots$ 的第一个线性相关位置决定，而域扩张保持线性无关及该首一关系，故不变。

c) 令 $R=K[Y_i]$，泛型左乘矩阵在 $R$ 上。它的特征多项式首一，自 $\operatorname{Frac}(R)[X]$ 中的最小多项式整除它。由于 $R$ 是 UFD，Gauss 引理表明首一因子和首一商都在 $R[X]$（也可由各系数积分及整闭性）。故主多项式属于所称多项式环。

d) 换基只是对独立坐标作可逆线性变量替换，两套变量表示同一泛型元素，故最小多项式对应。特化因子分解给主多项式整除 $b$ 的特征多项式；同时泛型的零化恒等式在 $R$ 中成立，特化后零化 $b$，故为其最小多项式的倍式。

e) 取两组基的并，由两个独立变量组分别生成泛型元素。积代数中最小多项式是各最小多项式的最小公倍数，且这两个泛型多项式互素：把第一元素特化为 $0$、第二特化为 $1$，两首一多项式分别特化为 $X^{d}$ 和 $(X-1)^{d'}$（由 d) 或特征多项式整除）。因此它们的结式不是零。主多项式为两主多项式的乘积。

---
