## 题面

**第 3 题**

第 5 节的约定除非另有说明均有效。

设 $\mathfrak{g}$ 为可解李代数，使得条件 $x\in \mathfrak{g},y\in \mathfrak{g}$、$[[x,y],y] = 0$ 蕴含 $[x,y] = 0$。证明 $\mathfrak{g}$ 是交换的。（设 $k$ 为使 $\mathcal{D}^{k - 1}\mathfrak{g}\neq \{0\}$、$\mathcal{D}^k\mathfrak{g} = \{0\}$ 的最大整数。假设 $k\geqslant 2$，先证明 $[\mathcal{D}^{k - 2}\mathfrak{g},\mathcal{D}^{k - 1}\mathfrak{g}] = \{0\}$，再证明 $[\mathcal{D}^{k - 2}\mathfrak{g},\mathcal{D}^{k - 2}\mathfrak{g}] = \{0\}$，从而得出矛盾。）

## 解答

若 $\mathfrak g$ 不交换，取导出列末尾非零的交换理想 $\mathfrak a=\mathcal D^{k-1}\mathfrak g$，其中 $k\ge2$，并置 $\mathfrak b=\mathcal D^{k-2}\mathfrak g$。对 $x\in\mathfrak b,\ y\in\mathfrak a$，因 $[x,y]\in\mathfrak a$ 且 $\mathfrak a$ 交换，$[[x,y],y]=0$，所以 $[x,y]=0$。于是 $\mathfrak a=[\mathfrak b,\mathfrak b]$ 中心化 $\mathfrak b$。再对任意 $x,y\in\mathfrak b$ 应用同一假设，可得 $[x,y]=0$，违反 $[\mathfrak b,\mathfrak b]=\mathfrak a\ne0$。

---
