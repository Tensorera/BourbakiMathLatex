## 题面

设 $\mathbf{K}$ 是可度量化紧空间，$f$ 是 $\mathbf{K}$ 到 Hausdorff 拓扑空间 $\mathbf{E}$ 中的连续映射，$k$ 是任意整数 $> 1$ 。用 $\mathrm{B}_k$ 表示 $\mathbf{E}$ 中由这样的 $y$ 组成的子集：$\stackrel{-1}{f(y)}$ 至少含 $k$ 个不同的点；证明 $\mathrm{A}_k = \stackrel{-1}{f(\mathrm{B}_k)}$ 是 $\mathbf{K}$ 中的 Borel 集（对每个整数 $n > 0$ ，用 $\mathrm{B}_{kn}$ 表示 $\mathbf{E}$ 中由这样的 $y$ 组成的子集：$\stackrel{-1}{f(y)}$ 至少含 $k$ 个彼此距离均为 $\geqslant 1/n$ 的点；证明 $\mathrm{B}_{kn}$ 是闭集）。

## 解答

将题面的 $A_k$ 读作 $f^{-1}(B_k)$，因为 $B_k\subset E$。在 $K^k$ 中，满足 $f(x_1)=\cdots=f(x_k)$ 且所有 $d(x_i,x_j)\ge1/n$ 的点组构成紧集：相等条件由 $E$ Hausdorff 给出闭性，距离条件也闭。其经 $(x_i)\mapsto f(x_1)$ 的像 $B_{kn}$ 在 $E$ 紧、因而闭。任何 $k$ 个不同的点有正的最小成对距离，所以 $B_k=\bigcup_{n\ge1}B_{kn}$，从而 $f^{-1}(B_k)$ 为 Borel 集。

---
