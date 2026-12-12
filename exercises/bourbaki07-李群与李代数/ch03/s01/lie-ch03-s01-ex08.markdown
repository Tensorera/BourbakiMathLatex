## 题面

**第 8 题**

令 $\mathbf{T}$ 带有归一化 Haar 测度，并在 $\mathcal{L}(\mathrm{L}^2 (\mathbf{T}))$ 上赋予范数拓扑。证明 $\mathbf{T}$ 在 $\mathrm{L}^2 (\mathbf{T})$ 上的正则表示不连续。（对所有 $g\in \mathbf{T}$（其不同于 $\epsilon$），构造 $f\in \mathrm{L}^2 (\mathbf{T})$，使得 $\| f\| = 1$，$\| \gamma (g)f - f\| = \sqrt{2}$。）

## 解答

对 $g\ne\epsilon$，在圆群中取很小的开弧 $A$，使 $A$ 与 $gA$ 不交；其 Haar 测度 $\mu(A)>0$。令 $f=\mathbf1_A/\sqrt{\mu(A)}$。则 $\|f\|_2=1$，且正则平移 $\gamma(g)f$ 支撑在 $gA$ 上，与 $f$ 正交，范数也为 $1$（若采用逆平移约定，相应改用 $g^{-1}A$）。故 $\|\gamma(g)f-f\|_2=\sqrt2$，从而 $\|\gamma(g)-1\|_{\mathrm{op}}\ge\sqrt2$ 对所有 $g\ne\epsilon$ 成立。非单位元可趋于单位，故算子范数拓扑下不连续。

---
