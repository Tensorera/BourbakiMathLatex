## 题面

¶ 设 X 是连通且局部连通的完全非贫空间。试证 X 不能是非空互不相交闭集的无穷序列 (F $_{n}$ ) 的并。（设 H 是诸 F $_{n}$ 在 X 中的边界 H $_{n}$ 的并；证明 H 在 X 中闭，且每个 H $_{n}$ 在 H 中无处稠密；为证明后一点，考虑 $\mathbf{H}_n$ 的点的基本邻域系（由连通邻域组成），并用反证法，利用第 I 章 § 11 命题 3。）

## 解答

设 $X=\bigsqcup_{n\ge1}F_n$ 如题，令 $H_n=\partial_X F_n$、$H=\bigcup_n H_n$。因为每个 $F_n$ 闭且它们分割 $X$，有 $H=X\setminus\bigcup_n\operatorname{int}_X F_n$，故 $H$ 闭。它非空，否则 $F_n$ 都开，违背连通性。

若某 $H_n$ 在 $H$ 中不无处稠密，由其闭性可取开集 $O\subset X$ 使 $\varnothing\ne O\cap H\subset H_n$。选 $x\in O\cap H$ 与一个连通邻域 $C\subset O$（由局部连通性）。若 $m\ne n$，则 $C\cap F_m=C\cap\operatorname{int}_X F_m$，因为 $C$ 不遇到 $H_m$。故 $C\cap F_m$ 在 $C$ 中开闭，而它不包含 $x$；由连通性必为空。于是 $C\subset F_n$，使 $x$ 成为 $F_n$ 的内点，与 $x\in H_n$ 矛盾。故各 $H_n$ 在 $H$ 中无处稠密。这样 $H$ 是非空闭子空间却在自身中贫，与完全非贫性矛盾。

---
