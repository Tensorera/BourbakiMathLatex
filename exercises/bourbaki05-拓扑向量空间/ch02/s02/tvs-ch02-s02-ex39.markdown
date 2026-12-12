## 题面

设 $\mathbf{E}$ 是一个有限维 Hausdorff 拓扑向量空间。

**a)** 设 $\mathfrak{F}(\mathrm{E})$ 是 E 的非空闭集所成的族，赋以由 E 的一致结构通过 GT, II, § 1, 习题 5, a) 的程序导出的一致结构。证明：E 的非空闭凸集所成之集 $\mathfrak{C}(\mathrm{E})$ 在空间 $\mathfrak{F}(\mathrm{E})$ 中是闭的。由此推出：若 K 是 E 中一个紧集，则 E 中含于 K 的非空闭凸集所成之集是 $\mathfrak{C}(\mathrm{E})$ 中的一个紧集（参见 GT, § 4, 习题 11）。

**b)** 设 $\mathfrak{R}_0(\mathrm{E})$ 是 $\mathrm{E}$ 中以 0 为内点的紧凸子集所成之集。对每个集 $\mathrm{A} \in \mathfrak{R}_0(\mathrm{E})$，设 $p_{\mathrm{A}}$ 是 $\mathrm{A}$ 的度规（II, 第 20 页）。证明：$\mathrm{A} \mapsto p_{\mathrm{A}}$ 是 $\mathfrak{R}_0(\mathrm{E})$（$\mathfrak{C}(\mathrm{E})$ 的一致子空间）到空间 $\mathcal{C}_{c}(\mathrm{E};\mathbf{R})$（$\mathrm{E}$ 上连续实值函数的空间，赋以紧收敛的一致结构，GT, X, § 1.6）的一个子空间上的同构。

## 解答

**a)** 取 $E$ 的欧氏范数，题中一致结构由可能取 $+\infty$ 的 Hausdorff 距离给出。若非空闭凸集 $A_i$ 趋于非空闭集 $A$，给 $x,y\in A$ 可从 $A_i$ 取 $x_i,y_i$ 分别任意逼近它们。则 $(1-t)x_i+ty_i\in A_i$ 也趋近 $A$，由 $A$ 闭得到 $(1-t)x+ty\in A$。故闭凸子空间闭。紧度量空间 $K$ 的非空闭子集的 Hausdorff 空间紧：有限 $\varepsilon$-网的非空子集形成有限近似族，给出全有界性；一个 Hausdorff Cauchy 列的极限是诸集合中点在 $K$ 内的所有子列极限组成的非空闭集，Cauchy 性保证两向距离趋零。取其闭凸子空间便得所需紧性。

**b)** $p_A$ 连续，且 $A=\{p_A\le1\}$，故映射单射。它是到其像的**拓扑同胚**。例如若 $A$ 含半径 $r>0$ 的零心球，且 $d_H(A,B)\le\delta<r$，则其支撑函数 $h_A(u)=\sup_{x\in A}\langle u,x\rangle$ 与 $h_B(u)$ 在单位球面上差至多 $\delta$，并有 $h_A(u)\ge r$。故由闭凸集的分离表示，
$$
(1-\delta/r)A\subset B\subset(1+\delta/r)A .
$$
对泛函取反向界，给出 $p_B\to p_A$ 在每个紧集上一致。反之，若 $p_B\to p_A$ 在单位球面上一致，则 $p_A$ 在球面有严格正的最小值（因为 $A$ 有界），故由正齐次性，$p_B/p_A$ 在非零向量上一致趋于 $1$。相应的次水平集被 $A$ 的两个比例趋于 $1$ 的膨胀和收缩夹住，所以 $B\to A$ 于 Hausdorff 距离。

若原文“同构”意指全局的一致同构，则断言不成立。在 $\mathbf R$ 上取 $A_r=[-r,r]$、$B_r=[-2r,2r]$，$r\downarrow0$。集合距离为 $r$，但两泛函在 $1$ 处之差为 $1/(2r)$，故正向映射不一致连续。取半径 $r,r+1$ 且 $r\to\infty$，集合距离恒为 $1$，而两泛函之差在每个紧集上一致趋于 $0$，故逆映射也不全局一致连续。

---
