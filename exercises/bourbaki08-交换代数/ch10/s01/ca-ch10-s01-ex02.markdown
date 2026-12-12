## 题面

**第 2 题**

设 A 为一个高为 1 的赋值环，且不是 Noether 的，m 为其极大理想，n 为 A 的一个主理想，异于 (0) 且异于 A。证明我们有 $\operatorname{prof}_{\mathrm{A}}(\mathfrak{n};\mathrm{A})=1$ 以及 $\operatorname{prof}_{\mathrm{A}}(\mathfrak{m};\mathrm{A})\geqslant2$ ，尽管 $\mathrm{V}(\mathfrak{m})=\mathrm{V}(\mathfrak{n})$ （注意 $\operatorname{Ext}_{\mathrm{A}}^{1}(\mathrm{A}/\mathfrak{m},\mathrm{A}/\mathfrak{n})$ 同构于 $\operatorname{Hom}_{\mathrm{A}}(\mathrm{A}/\mathfrak{m},\mathrm{A})$ 。）

## 解答

写 $\mathfrak n=(a)$。$a$ 非零且非单位，所以 $\operatorname{Hom}(A/\mathfrak n,A)=0$，而自由分解 $0\to A\xrightarrow a A\to A/\mathfrak n\to0$ 给 $\operatorname{Ext}^1(A/\mathfrak n,A)=A/\mathfrak n\ne0$。故深度为一。

对 $\mathfrak m$，每个 $A$-线性 $\mathfrak m\to A$ 都是某个分式 $q$ 的乘法：选非零 $b\in\mathfrak m$，恒等式 $b f(c)=c f(b)$ 给 $q=f(b)/b$。高度一赋值的值群是秩一有序群，非 Noether 性意味着它无最小正元（有最小正元则秩一使它由该元生成）。若 $v(q)<0$，取 $b\in\mathfrak m$ 使 $0<v(b)<-v(q)$，这与 $q\mathfrak m\subset A$ 矛盾。所以 $q\in A$，自然映射 $A\to\operatorname{Hom}(\mathfrak m,A)$ 为同构。由习题 1 深度至少二。高度一且为域的非平凡赋值环只有 $(0),\mathfrak m$ 两个素理想，故两个闭集相同。

---
