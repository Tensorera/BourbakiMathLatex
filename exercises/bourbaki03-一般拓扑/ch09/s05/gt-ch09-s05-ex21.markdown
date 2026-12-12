## 题面

¶ a) 设 $(f_n)$ 是拓扑空间 X 到完备正规空间 Y（§ 4，习题 8）的连续映射序列，使得对每个 $x \in \mathbf{X}$，序列 $(f_n(x))$ 在 Y 中有极限 $f(x)$。试证对 Y 的每个闭子集 S，$A = \overline{f}(S)$ 是开集的可数交。[存在 Y 中开集的递减序列 $(U_n)$，使 $S = \bigcap_{n} \overline{U}_n$；注意 $f(x) \in S$ 当且仅当对每个整数 $n > 0$，存在整数 $k \geqslant 0$ 使 $f_{n+k}(x) \in U_n$。]由此推出 $\overline{A} - A$ 在 X 中是贫集。

b) 由 a) 推出：若再假设 Y 是可数型的可度量化空间，则使 f 在其处不连续的所有 $x \in X$ 组成的集是贫集。[若 $(\mathbf{V}_{n})$ 是 Y 的拓扑的基，且 $S_{n} = Y - V_{n}$，$\mathbf{A}_{n} = f^{-1}(\mathbf{S}_{n})$，试证 x 必属于诸集 $\overline{\mathbf{A}}_{n} - \mathbf{A}_{n}$ 之一。]

## 解答

**a)** 完备正规性给出连续 $h:Y\to[0,1]$，其零集为 $S$。取 $U_n=\{h<1/n\}$，则 $U_n$ 递减且 $\bigcap_n\bar U_n=S$。若 $f(x)\in S$，对每个 $n$ 最终有 $f_j(x)\in U_n$。若 $f(x)\notin S$，选 $n_0$ 使 $f(x)\notin\bar U_{n_0}$，则足够大的 $j$ 满足 $f_j(x)\notin U_{n_0}$。取 $n\ge n_0$ 还足够大，对所有 $j\ge n$ 都有 $f_j(x)\notin U_n$。故
\[
A=f^{-1}(S)=\bigcap_{n\ge1}\bigcup_{k\ge0} f_{n+k}^{-1}(U_n).
\]
各内并开，所以 $A$ 为 $G_\delta$。若 $A=\bigcap_n O_n$，$\bar A\setminus A$ 是相对闭集 $\bar A\setminus O_n$ 的可数并，每一项因 $A$ 稠密于 $\bar A$ 而在其中无处稠密。由习题 7 b) 的环境传递性，它在 $X$ 中贫。

**b)** 可数型度量空间有可数开基 $(V_n)$。令 $A_n=f^{-1}(Y\setminus V_n)$。若 $f$ 在 $x$ 处不连续，存在含 $f(x)$ 的开邻域，其逆像不是 $x$ 的邻域。取其中包含 $f(x)$ 的某 $V_n$，则 $x\notin A_n$ 而 $x\in\bar A_n$。因此不连续点集包含于 $\bigcup_n(\bar A_n\setminus A_n)$，由 a) 为贫集。

---
