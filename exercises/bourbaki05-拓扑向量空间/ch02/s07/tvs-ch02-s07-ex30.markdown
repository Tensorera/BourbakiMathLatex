## 题面

设 $\mathbf{E}$ 是 Hausdorff 局部凸空间，$\mathbf{A}$ 是 $\mathbf{C}$ （$\mathbf{E}$ 中一个闭凸集）的一个帽。证明：如果 $a \in \mathbf{A}$ 是 $\mathbf{A}$ 的一个极点，那么刻面 $\mathbf{F}$ （$a$ 在 $\mathbf{C}$ 中的刻面）（II, 第 87 页, 习题 3）的维数 $\leqslant 1$ （利用 II, 第 91 页, 习题 26）。由此推出 $\mathbf{F} \cap \mathbf{A}$ 是 $\mathbf{C}$ 的一个帽。

## 解答

反设 $\dim F\ge2$。由于 $a$ 是 $F$ 的相对代数内点，取两条独立方向，可在它们张成的仿射平面 $L$ 内选一个以 $a$ 为中心的闭小方形 $Q\subset F$。它的内点包含 $a$。$P=A\cap Q$ 是 $Q$ 的紧凸子集，其在 $Q$ 中的补集凸。如果补集空，$a$ 显然不是 $P$ 的极点。否则在平面 $L$ 中弱分离 $P$ 和 $Q\setminus P$，使 $P$ 在 $u\ge r$ 一侧，补集在 $u\le r$ 一侧。这里 $u$ 非恒定。因为 $a\in P\cap\operatorname{int}_L Q$，$Q$ 内有 $u>r$ 的点。$P$ 包含这些点，并由闭性包含 $Q\cap\{u=r\}$，从而 $P=Q\cap\{u\ge r\}$。无论 $u(a)=r$ 还是 $u(a)>r$，$a$ 都位于 $P$ 中一条非平凡线段的相对内部，矛盾。因此 $\dim F\le1$。

由练习 3 c)，$F=C\cap\operatorname{aff}F$，此仿射空间有限维故闭，因此 $F\cap A$ 紧。它在 $C$ 内的补集凸。两个端点若至少一个不在 $F$，则开线段不进入 $F$，因为 $F$ 是面。若两个端点都在 $F\setminus A$，其线段仍在 $C\setminus A$，因为 $A$ 是帽。$F\cap A$ 包含 $a$，故它是 $C$ 的帽。

---
