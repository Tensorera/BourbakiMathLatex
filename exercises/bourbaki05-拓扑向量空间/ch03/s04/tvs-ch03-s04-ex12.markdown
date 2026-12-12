## 题面

**a)** 设 E 是一个局部凸空间，$(A_n)$ 是 E 中凸均衡集的递增序列，使得 $A = \bigcup_{n} A_n$ 是吸收的。设 $(W_n)$ 是凸均衡的

0 的邻域组成的递减序列；那么诸 $\mathrm{W}_n\cap \mathrm{A}_n$ 的均衡凸包 V 是吸收的；若 E 是桶型的，则 $\overline{\mathbf{V}}$ 是 0 的一个邻域。

**b)** 设 $\mathfrak{F}$ 是 E 上的一个滤子；假设对每个 $n$ ，存在一个集 $\mathrm{M}_n \in \mathfrak{F}$ ，使得 $(\mathrm{M}_n + \mathrm{W}_n) \cap \mathrm{A}_{2n} = \emptyset$ 。设 $\mathrm{V}_n$ 是诸 $\mathrm{W}_k \cap \mathrm{A}_k$ （$k \leqslant n - 1$ ）与 $\mathrm{W}_n$ 的均衡凸包，使得 $\mathrm{V}_n$ 是 0 的一个邻域，且有 $\frac{1}{2}\overline{\mathrm{V}} \subset \mathrm{V}_n$ （对一切 $n$）。证明 $(\mathrm{M}_n + \mathrm{V}_n) \cap \mathrm{A}_n = \emptyset$ （对一切 $n$ ）。

**c)** 由 a) 与 b) 推出：若 E 是桶型的且 $\mathfrak{F}$ 是 E 上的一个 Cauchy 滤子，则存在整数 N，使得对一切 $\mathbf{M} \in \mathfrak{F}$ 以及 E 中 0 的每个邻域 W，$\mathbf{M} + \mathbf{W}$ 都与 $\mathrm{A}_{\mathbf{N}}$ 相交。（用反证法；采用 b) 的记号，考虑一个集合 $\mathbf{M} \in \mathfrak{F}$ （具有小阶 $\frac{1}{2}\overline{\mathrm{V}}$）。）

## 解答

**a)** 给定 $x\in E$，因 $\bigcup_n A_n$ 吸收 $x$，某个 $A_n$ 含 $x$ 的一个非零小倍数。再由均衡性和 $W_n$ 是零邻域，可缩小该倍数使其落在 $A_n\cap W_n$。故 $V$ 吸收。其闭包为桶，在桶型空间中是邻域。

**b)** 题文中的 $A_{2n}$ 应改为 $2A_n$。证明如下。$V_n$ 包含 $W_n$，故为零邻域。它包含 $V$，因为 $k\ge n$ 时 $W_k\subset W_n$。由于 $V_n$ 凸且是零邻域，$\frac12\overline{V_n}\subset V_n$，从而也有 $\frac12\overline V\subset V_n$。另一方面，$k<n$ 时 $W_k\cap A_k\subset A_n$，故 $V_n\subset A_n+W_n$。若 $m+a+w\in A_n$，其中 $m\in M_n,\ a\in A_n,\ w\in W_n$，便有 $m+w\in A_n-A_n\subset2A_n$，与修正后的假设矛盾。

按原来的下标，反例取 $E=\mathbf R$，所有 $A_n=[-1,1]$，$W_1=[-1,1]$，而 $W_n=[-1/10,1/10]$ 对 $n\ge2$。取以 $3$ 为基的主滤子，令 $M_2=\{3,3/2\}$，其余 $M_n=\{3\}$。则原假设对每个 $n$ 都满足，但 $V_2=[-1,1]$，$M_2+V_2$ 遇到 $A_2$。

**c)** 当前假设只要求 $\bigcup_n A_n$ 吸收，原结论也不成立。例如所有 $A_n=[-1,1]$ 而滤子收敛于 $2$。若补充 $\bigcup_n A_n=E$，则 c) 成立。更一般地，若 $\mathfrak F$ 包含一个子集 $D\subset\bigcup_n A_n$，则存在 $N$，使任意 $M\in\mathfrak F$ 与零邻域 $W$ 的 $M+W$ 遇到 $2A_N$。反设此结论不成立，对每个 $n$ 可选 $M_n\in\mathfrak F$ 和递减凸均衡零邻域 $W_n$，使 $(M_n+W_n)\cap2A_n=\varnothing$。应用 a)、b)，令 $M\in\mathfrak F$ 满足 $M-M\subset\frac12\overline V$，这可由 Cauchy 性得到。选 $x\in M\cap D$，再取 $n$ 使 $x\in A_n$，并选 $y\in M\cap M_n$。则 $x=y+(x-y)\in M_n+V_n$，矛盾。若 $\bigcup_n A_n=E$，将这一结论应用到序列 $(A_n/2)$ 便得到原 c) 所需与某个 $A_N$ 相交的结论。

---
