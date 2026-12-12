## 题面

**第 3 题**

设 A 是型为 $\Delta$ 的分次环（其中 $\Delta$ 无挠），M 是强 Lasker 有限生成分次 A-模（ $\S 2$ ，习题 28）。证明子模 $Q(\mathfrak{p}) = Q(\mathfrak{p}, e_{\mathfrak{p}}(\mathbf{M}))$ （其中 p 遍历 $\operatorname{Ass}_{f}(\mathbf{M})$ ）（ $\S 2$ 习题 4 中定义的）都是分次子模。

## 解答

由 §2 第 28 题 (e) 的典范分量公式，令 $n=e_\mathfrak p(M)$，则 $Q(\mathfrak p)$ 正是 $\mathfrak p^n M$ 关于 $\mathfrak p$ 的饱和。第 1 题给 $\mathfrak p$ 为分次理想。令 $S_{\mathrm h}$ 为 $\mathfrak p$ 外的齐次元素组成的乘性集，令 $N$ 为 $\mathfrak p^nM$ 的 $S_{\mathrm h}$-饱和。由齐次乘法，若所给和式属于 $N$，同一齐次分母会把各分量分别送进分次子模 $\mathfrak p^nM$，故 $N$ 分次。

在 $M/N$ 上，每个 $\mathfrak p$ 外的齐次元都乘法单射，且该商分次。由第 1 题其所有弱伴随素都分次，故不含任何这样的齐次元，由倍乘判据可知都包含于 $\mathfrak p$。又 $\mathfrak p^n$ 消去 $M/N$，这些素也都包含 $\mathfrak p$。因此若商非零，弱伴随素只有 $\mathfrak p$，一切 $\mathfrak p$ 外的元素（无需齐次）在商上乘法单射。商若为零时同样已饱和。这说明 $N$ 等于全体 $A\setminus\mathfrak p$ 的饱和，即 $Q(\mathfrak p)$，所以该典范分量分次。

---
