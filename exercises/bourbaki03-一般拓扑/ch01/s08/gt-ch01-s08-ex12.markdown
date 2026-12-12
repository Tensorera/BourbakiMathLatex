## 题面

设 X 是至少有两点的拓扑空间。

a) 证明拓扑 $\mathfrak{C}_{\Omega}$ 和 $\mathfrak{C}_{\Phi}$（在 $\mathfrak{P}_0(\mathbf{X})$ 上；§ 2，习题 7）都不是可达空间的拓扑。

b) 设 $\mathcal{G}_{\Theta}$ 表示拓扑 $\mathcal{G}_{\Omega}$ 与 $\mathcal{G}_{\Phi}$ 的上确界。证明集 $\mathfrak{F}(\mathbf{X})$（$\mathbf{X}$ 的非空闭子集所成之集）赋以由 $\mathcal{G}_{\Theta}$ 诱导的拓扑后是 Kolmogoroff 空间；且若 $\mathbf{X}$ 可达，则 $\mathfrak{F}(\mathbf{X})$ 也可达。

c) 在 X 可达的假设下，证明空间 $\mathfrak{F}(\mathbf{X})$（赋以由 $C_{\Theta}$ 诱导的拓扑）是豪斯多夫的当且仅当 X 正则。

## 解答

记 $\Box U,\Diamond U$ 如 §2 习题 7。

**(a)** 取真包含的两个非空子集 $A\subsetneq B$。$\Omega$ 开集为下集，所以含 $B$ 必含 $A$；$\Phi$ 开集为上集，所以含 $A$ 必含 $B$。两者均不满足 $T_1$。

**(b)** 若闭集 $A$ 中有 $x\notin B$，则 $\Diamond(X\setminus B)$ 含 $A$ 而不含 $B$，给 $T_0$。若 $X$ 为 $T_1$，$\Box(X\setminus\{x\})$ 含 $B$ 而不含 $A$，给 $T_1$。

**(c)** 若 $X$ 正则，设 $x\in A\setminus B$，用不交开集 $U,V$ 分别包住 $x,B$。于是 $\Diamond U,\Box V$ 分别含 $A,B$ 而不交，给 Hausdorff。

反过来，给定非空闭集 $B$ 与 $x\notin B$，在超空间里分离 $B$ 和 $B\cup\{x\}$（后者由 $T_1$ 闭）。两邻域可分别缩为 $\Box U\cap\bigcap_i\Diamond U_i$ 和 $\Box V\cap\bigcap_j\Diamond V_j$。有 $B\subset U\cap V$ 且 $x\in V$。令 $W$ 为 $V$ 与所有不遇 $B$ 的 $V_j$ 之交；它是 $x$ 的开邻域。若 $z\in W\cap U$，闭集 $B\cup\{z\}$ 满足两个基本邻域的全部条件，矛盾。因此 $W\cap U=\varnothing$，分离了 $x$ 和 $B$。空闭集无需分离，故 $X$ 正则。

---
