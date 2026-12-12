## 题面

**第 12 题**

设 g 为一个李代数。

**(a)** 导子 D 与 g 的所有内导子交换的充要条件是 D 将 g 映入其中心。

**(b)** 以下设 $\mathfrak{g}$ 的中心为零，于是将 $\mathfrak{g}$ 视为由 $\mathfrak{D}$ 的所有导子组成的李代数 $\mathfrak{g}$ 的一个理想。证明 $\mathfrak{g}$ 在 $\mathfrak{D}$ 中的中心化子为零（使用 (a)）。特别地，$\mathfrak{D}$ 的中心为零。

**(c)** 证明 $\Delta$ 的满足 $\mathfrak{D}$ 的导子 $\Delta(\mathfrak{g}) = \{0\}$ 为零。 $([\Delta(\mathfrak{D}),\mathfrak{g}]\subset \Delta([\mathfrak{D},\mathfrak{g}]) + [\mathfrak{D},\Delta(\mathfrak{g})]\subset \Delta(\mathfrak{g}) = \{0\}$ 因而由 (b) 得 $\Delta(\mathfrak{D}) = \{0\}$。)

**(d)** 进一步证明，若 $\mathfrak{g} = \mathcal{D}\mathfrak{g}$，则 $\Delta$ 的每个导子 $\mathfrak{D}$ 都是内导子（使用 (c) 和练习 11）。

## 解答

令 $\mathfrak D=\operatorname{Der}\mathfrak g$。

**(a)** 将两边作用于任意 $y\in\mathfrak g$，可得 $[D,\operatorname{ad}x]=\operatorname{ad}(Dx)$。故 $D$ 与所有内导子交换当且仅当 $\operatorname{ad}(Dx)=0$ 对所有 $x$ 成立。

**(b)** 当中心为零时，$\operatorname{ad}$ 是单射，上式又说明其像为理想。由（a），其中心化子由把 $\mathfrak g$ 映到零的导子组成。因 $\mathfrak D$ 的中心包含于此中心化子，它亦为零。

**(c)** 在上述嵌入下，若 $\Delta|_{\mathfrak g}=0$，则对 $D\in\mathfrak D,\ x\in\mathfrak g$ 有 $[\Delta D,x]=\Delta[D,x]-[D,\Delta x]=0$。由（b）得 $\Delta D=0$。

**(d)** 若 $\mathfrak g=[\mathfrak g,\mathfrak g]$，由第 11 题，$\Delta$ 保持 $\mathfrak g$。其限制 $D=\Delta|_{\mathfrak g}$ 是 $\mathfrak g$ 的导子。在嵌入下，$[D,\operatorname{ad}x]=\operatorname{ad}(Dx)$ 表明 $\operatorname{ad}_{\mathfrak D}D$ 在 $\mathfrak g$ 上的限制也是 $D$。将两者相减后应用（c）。

---
