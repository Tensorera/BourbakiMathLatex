## 题面

设 M 为维数 n > 1 的自由 A-模。证明：每个同构 $\psi$ （从 $\bigwedge^{p}(M)$ 到 $\bigwedge^{n-p}(M^{*})$ 上），使得 $\bigwedge^{n-p}(\check{u}) \circ \psi = \psi \circ \bigwedge^{p}(u)$ 对 M 的每个行列式等于 1 的自同构 u 成立，都是第 11 号命题 12 中定义的同构 $\phi_{p}$ 之一（按 § 7 习题 4 的方法进行）。

## 解答

固定一个顶次基元 $e$，记第 11 号的对应同构为 $\phi_p$。由公式 (80)，当 $\det u=1$ 时，$\bigwedge^{n-p}(\check u)\phi_p=\phi_p\bigwedge^p(u)$，其中 $\check u=(u^{-1})^{\mathrm t}$。故 $T=\phi_p^{-1}\psi$ 是与所有这些 $\bigwedge^p(u)$ 交换的自同构。下面证明 $T$ 只能是乘以一个单位。

取基 $e_1,\ldots,e_n$，以 $e_J$ 表示由 $p$ 元子集 $J$ 的递增序列作出的外积。若 $p=0,n$，空间秩为一，结论直接成立。否则，对 $i\ne j$，将 $e_j$ 送到 $e_j+e_i$ 而固定其他基元的初等变换行列式为一。其外幂减恒等所得映射 $D_{ij}$，在 $j\in J,i\notin J$ 时把 $e_J$ 送到带符号的 $e_{(J\setminus\{j\})\cup\{i\}}$，其他时候送到零。$i,j$ 固定时，非零像对应于不同的基元。

若 $K\ne J$，选 $j\in K\setminus J$ 和 $i\in J\setminus K$。由于 $D_{ij}e_J=0$，有 $D_{ij}T(e_J)=0$，而 $D_{ij}$ 把 $e_K$ 送到一个不会与同一列的其他非零像重复的基元，故 $T(e_J)$ 的 $e_K$ 系数为零。因此 $T(e_J)=a_J e_J$。对任意一次可作的换元 $J\mapsto (J\setminus\{j\})\cup\{i\}$，与 $D_{ij}$ 交换迫使两系数相等。所有 $p$ 元子集可由这类换元彼此连通，所以 $T=a\,1$。由 $T$ 可逆知 $a\in A^\times$。

当把顶次基元 $e$ 改成 $a^{-1}e$ 时，与之关联的顶次对偶基元乘 $a$，所以相应的 $\phi_p$ 正好乘 $a$。故 $\psi=\phi_p T$ 正是对应于该新顶次基元的命题 12 的同构。

---
