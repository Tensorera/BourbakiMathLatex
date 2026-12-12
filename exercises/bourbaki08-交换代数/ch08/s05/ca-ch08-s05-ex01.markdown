## 题面

**第 1 题**

设 A 为一个环，S 为 A 的一个乘法子集。证明有 $\mathrm{dh}(\mathrm{S}^{-1}\mathrm{A}) \leqslant \mathrm{dh}(\mathrm{A})$（A, X, p.138, 定义 2）。（取 $S^{-1}A$-模的投射 A-模解并将其局部化。）

## 解答

令 $B=S^{-1}A$。任何 $B$-模 $M$ 也可视为 $A$-模，并有 $S^{-1}M=M$。取 $M$ 的一个投射 $A$-模分解。局部化正合，且投射模是自由模的直和因子，局部化后仍投射，所以得到同长度的 $B$-投射分解。故 $\operatorname{pd}_B M\le\operatorname{pd}_A M$，对 $M$ 取上确界得到 $\operatorname{dh}(B)\le\operatorname{dh}(A)$。

---
