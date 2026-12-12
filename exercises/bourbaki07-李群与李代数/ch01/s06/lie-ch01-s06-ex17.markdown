## 题面

**第 17 题**

第 6 节的约定除非另有说明均有效。

证明由实单李代数通过将基域从 $\mathbf{R}$ 扩张到 $\mathbf{C}$ 而得到的代数并不总是单的。（设 $\mathfrak{g}$ 为实单李代数。若 $\mathfrak{g}' = \mathfrak{g}_{(\mathbf{C})}$ 单，设 $\mathfrak{h}$ 为由 $\mathfrak{g}'$ 通过把标量域限制到 $\mathbf{R}$ 而得到的实李代数。我们知道 $\mathfrak{h}$ 是单的。于是由第 1 节练习 4，$\mathfrak{h}_{(\mathbf{C})}$ 是两个同构于 $\mathfrak{g}'$ 的代数的乘积。另参见练习 26 (b)。

## 解答

取 $S=\mathfrak{sl}_2(\mathbb C)$，把它限制标量得到实李代数 $S_{\mathbb R}$。任一非零实理想 $I$ 中的 $[S,I]$ 非零，因为 $S$ 的中心为零；且它在乘 $i$ 后保持在自身，因为 $i[x,y]=[ix,y]$。由 Jacobi 恒等式，它是 $S$ 的复理想，于是等于 $S$，故 $I=S_{\mathbb R}$。这证明实单性。

这时 $S$ 是 $\mathfrak{sl}_2(\mathbb R)$ 的复化，由 §1 第 4 题，$S_{\mathbb R}$ 的复化同构于 $S\times S$，有两个非零真理想，因而不是单代数。

---
