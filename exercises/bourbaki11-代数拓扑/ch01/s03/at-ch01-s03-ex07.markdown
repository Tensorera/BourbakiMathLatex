## 题面

设 B 为正规拓扑空间。设 $(\mathrm{U}_{i})_{i\in\mathrm{I}}$ 为 B 的局部有限开覆盖。对 I 的元素的每对 $(i,j)$ 与每点 $b\in U_{i}\cap U_{j}$ ，设 $\mathrm{V}_{i,j}(b)$ 为 b 的含于 $U_{i}\cap U_{j}$ 中的邻域。证明存在满足下列性质的族 $(\mathrm{V}(b))_{b\in\mathrm{B}}$ ：

**(i)** 对每点 $b \in B$ ，集合 $V(b)$ 是 b 的开邻域；

**(ii)** 若 $b \in \mathrm{U}_i \cap \mathrm{U}_j$ ，则 $\mathrm{V}(b) \subset \mathrm{V}_{i,j}(b)$ ；

**(iii)** 若 $V(a)$ 与 $V(b)$ 有公共点，则存在 $i \in I$ 使得 $V(a)$ 与 $V(b)$ 都含于 $U_i$ 。

（引入 B 的开覆盖 $(\mathrm{U}_{i}^{\prime})_{i\in\mathrm{I}}$ ，使得对每个 i 有 $\overline{U}_{i}^{\prime}\subset U_{i}$ 。构造满足条件 (i) 与 (ii) 的族 $(\mathrm{V}(b))_{b\in\mathrm{B}}$ ，使得若 $\mathrm{V}(b)$ 与 $\overline{U}_{i}^{\prime}$ 相交，则 $b\in\overline{U}_{i}^{\prime}$ 。证明这时性质 (iii) 成立。）

## 解答

取原局部有限开覆盖的开收缩 $(U_i')$，满足 $\overline{U_i'}\subset U_i$，并仍覆盖 $B$（正规空间对局部有限开覆盖的收缩引理）。固定 $b$。只有有限多个 $U_i$ 包含 $b$；令 $V(b)$ 在所有相关 $V_{ij}(b)$ 以及所有 $\overline{U_i'}\ni b$ 对应的 $U_i$ 中选取。同时避开
$$
\bigcup_{i:\,b\notin\overline{U_i'}}\overline{U_i'} .
$$
此并由局部有限性为闭，且不含 $b$，故确能选到开邻域，得到 (i)、(ii)。若 $x\in V(a)\cap V(b)$，取 $x\in U_i'$。依避让条件 $a,b\in\overline{U_i'}$，所以两邻域都含于 $U_i$，即 (iii)。

---
