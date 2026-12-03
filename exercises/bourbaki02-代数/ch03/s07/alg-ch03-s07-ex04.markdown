## 题面

设 E 是维数为 $n \geqslant 3$ 的自由 A-模。证明：若 $l \leqslant p \leqslant n - 1$ ，则 A-模 $\bigwedge^{p}E$ 与 $\bigwedge^{n-p}E$ 同构；但若 $2p \neq n$ ，则不存在同构 $\phi$ （从 $\bigwedge^{p}E$ 到 $\bigwedge^{n-p}E$ 上），使得对 E 的每个自同构 u 都有 $\phi \circ \left(\bigwedge^{p}u\right) = \left(\bigwedge^{n-p}u\right) \circ \phi$ （若 $(e_{i})$ 是 E 的一组基，考虑满足 $u(e_{i}) = e_{i} + e_{j}, y(e_{k}) = e_{k}$ （对 $k \neq i$ ）的自同构 u，并让 i 和 j 取遍所有可能的值）。

## 解答

在通常的非零基环假设下，选定基 $e_1,\ldots,e_n$ 后，$\bigwedge^qE$ 有基 $e_S=e_{i_1}\wedge\cdots\wedge e_{i_q}$，其中 $S=\{i_1<\cdots<i_q\}$。取补集把 $p$ 元子集和 $(n-p)$ 元子集一一对应，因此两个外幂作为 $A$-模同构。

为检验自然性，对 $i\ne j$ 令 $u_{ji}$ 把 $e_i$ 送到 $e_i+e_j$，且固定其余基向量。记 $D_{ji}^{(q)}=\bigwedge^q u_{ji}-1$。若 $i\notin S$ 或 $j\in S$，则 $D_{ji}^{(q)}(e_S)=0$。若 $i\in S$、$j\notin S$，则它把 $e_S$ 送到 $\pm e_{(S\setminus\{i\})\cup\{j\}}$。再用 $D_{ij}^{(q)}$ 把 $j$ 换回 $i$，整理外积的符号恰好抵消。因此 $D_{ij}^{(q)}D_{ji}^{(q)}$ 是投影，选出满足 $i\in S$ 且 $j\notin S$ 的那些基向量。

若 $\phi$ 满足题中的交换条件，它也交织这些投影。固定一个 $p$ 元集合 $S$，则对每对 $i\in S,j\notin S$，$\phi(e_S)$ 都必须在相应投影的像中。所以它的每个非零基系数所对应的指标集 $T$ 必须包含所有 $i\in S$，排除所有 $j\notin S$。也就是 $T=S$。若 $2p\ne n$，这在次数 $n-p$ 中不可能，故 $\phi(e_S)=0$ 对所有 $S$ 成立，且 $\phi$ 不可能是同构。若允许零环，则两模都为零，关于不存在同构的断言在该退化情形须除外。

---
