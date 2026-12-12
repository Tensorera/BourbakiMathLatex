## 题面

**第 1 题**

第 4 节的约定除非另有说明均有效。

令$\mathfrak{g}$为幂零李代数，$p$（分别地，$q$）是满足$\mathcal{C}^p\mathfrak{g} = \{0\}$（分别地$\mathcal{C}_q\mathfrak{g} = \mathfrak{g}$）的最小整数。证明$p = q + 1$，且$\mathcal{C}_i\mathfrak{g} \supset \mathcal{C}^{p - i}\mathfrak{g}$。（使用命题 1 的论证。）

## 解答

本节采用 $\mathcal C^1\mathfrak g=\mathfrak g,\ \mathcal C^{j+1}\mathfrak g=[\mathfrak g,\mathcal C^j\mathfrak g]$。由上中心列的定义，$x\in\mathcal C_i\mathfrak g$ 当且仅当以 $x$ 为起点逐次与任意 $i$ 个 $\mathfrak g$ 的元素取括号总为零。因此 $\mathcal C_i\mathfrak g=\mathfrak g$ 当且仅当 $\mathcal C^{i+1}\mathfrak g=0$，给出 $p=q+1$。若 $x\in\mathcal C^{p-i}\mathfrak g$，逐次括 $i$ 次后落在 $\mathcal C^p\mathfrak g=0$，于是 $x\in\mathcal C_i\mathfrak g$。这里对 $p-i\ge1$ 的指标已包含全部非平凡情形。

---
