## 题面

设 X 和 Y 是拓扑空间。同伦 $\sigma\colon\mathrm{X}\times\mathbf{I}\to\mathrm{Y}$ 若存在实数 $\delta>0$，使得 $\sigma(x,t)=\sigma(x,0)$ 对所有 $x\in\mathrm{X}$ 和每个 $t\in[0,\delta]$ 都成立，则称其为平稳的。设 A 是 X 的闭子空间；记 $j$ 为 A 到 X 的典范嵌入。如果对于每个拓扑空间 Y、每个连续映射 $f\colon\mathrm{X}\to\mathrm{Y}$ 以及每个平稳同伦 $\sigma\colon\mathrm{A}\times\mathbf{I}\to\mathrm{Y}$（其起点等于 $f\mid\mathrm{A}$），都存在同伦 $\widetilde{\sigma}\colon\mathrm{X}\times\mathbf{I}\to\mathrm{Y}$，其起点为 $f$，并延拓 $\sigma$，则称对 (X,A) 的平稳同伦同伦扩张性质成立。

**a)** 证明下列性质等价：

**(i)** 对 (X, A) 平稳同伦扩张性质成立。

**(ii)** (X, A) 与 $(\mathrm{Cyl}(j), \alpha_{j}(\mathrm{A} \times \{0\}))$ 同伦等价；

**(iii)** 存在连续映射 $\varphi\colon X\to\mathbf{I}$，使得 $\varphi(a)=0$ 对所有 $a\in A$ 成立；并且存在同伦 $\sigma\colon X\times\mathbf{I}\to X$，使得 $\sigma(x,0)=x$ 对 $x\in X$ 成立，$\sigma(a,t)=a$ 对 $(a,t)\in A\times\mathbf{I}$ 成立，并且 $\sigma(x,1)\in A$（若 $\varphi(x)<1$）。

**(iv)** 存在连续映射 $\varphi\colon\mathrm{X}\to\mathbf{I}$、X 的子空间 V 以及同伦 $\sigma\colon\mathrm{V}\times\mathbf{I}\to\mathrm{X}$，使得 $\varphi(x)=1$（若 $x\notin\mathrm{V}$），$\varphi(a)=0$（对 $a\in\mathrm{A}$），$\sigma(x,0)=x$（对 $x\in\mathrm{V}$），$\sigma(a,t)=a$（对 $(a,t)\in\mathrm{A}\times\mathbf{I}$），并且 $\sigma(x,1)\in\mathrm{A}$（若 $\varphi(x)<1$）。

**b)** 假设对 (X, A) 平稳同伦延拓性质成立，并且存在连续函数 $u \colon X \to I$，使得 $u^{-1}(0) = A$。证明对 (X, A) 同伦扩张性质成立。

## 解答

---
