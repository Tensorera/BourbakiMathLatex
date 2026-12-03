## 题面

证明 Z 的每个中心扩张都是平凡的。

## 解答

设 $F\xrightarrow{i}E\xrightarrow{p}\mathbf Z$ 为中心扩张。取 $x\in E$ 使 $p(x)=1$，则 $n\mapsto x^n$ 是截面。每个 $y\in E$ 唯一写为 $i(f)x^{p(y)}$，因为 $y x^{-p(y)}\in i(F)$ 且 $i$ 单射。由于 $i(F)$ 包含在 $E$ 的中心内，映射 $(f,n)\mapsto i(f)x^n$ 保持乘法。它是双射，且与核的嵌入、到 $\mathbf Z$ 的投影都相容，所以此扩张平凡。

---
