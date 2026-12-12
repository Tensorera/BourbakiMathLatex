## 题面

**第 5 题**

设 $\mathfrak{g}$ 是自由李代数，$\mathfrak{r}$ 是 $\mathfrak{g}$ 的理想。假设 $\mathfrak{r} = [\mathfrak{g},\mathfrak{r}]$。证明 $\mathfrak{r} = \{0\}$（利用 $\bigcap_{n\geqslant 0}\mathcal{C}^n\mathfrak{g} = \{0\}$ 这一事实）。

## 解答

由 $\mathfrak r=[\mathfrak g,\mathfrak r]$，若 $\mathfrak r\subset\mathcal C^n\mathfrak g$，则 $\mathfrak r\subset[\mathfrak g,\mathcal C^n\mathfrak g]=\mathcal C^{n+1}\mathfrak g$。从 $n=0$ 归纳得 $\mathfrak r$ 包含于这些项的交。自由李代数按括号长度正分次，$\mathcal C^n\mathfrak g$ 只含长度至少 $n+1$ 的分量；任一元素只涉及有限个分量，故该交为零。

---
