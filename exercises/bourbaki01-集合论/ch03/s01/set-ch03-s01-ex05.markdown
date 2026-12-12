## 题面

设E是一个有序集。称E的子集X是自由的，如果X中没有两个不同的元素是可比较的。设 $\Im$ 为 E 的自由子集的集合。证明在 $\Im$ 上，关系“对任意 $x \in X$ , 存在 $y \in Y$ 使得 $x \leqslant y$ ”是X与Y之间的序关系，记作 $X \leqslant Y$ 。映射 $x \to \{x\}$ 是E到有序集 $\mathfrak{J}$ 的一个子集上的同构。如果 $X \subset Y$ ，其中 $X \in \mathfrak{J}$ 并且 $Y \in \mathfrak{J}$ ，证明 $X \leqslant Y$ 。有序集 $\mathfrak{J}$ 是全序的当且仅当 $E$ 是全序的，并且此时 $\mathfrak{J}$ 典范同构于 $E$ 。

## 解答

记自由子集为反链。题定关系自反且传递，因为可以逐次选择大于等于给定元素的见证。若 $X\le Y\le X$，对 $x\in X$ 可选 $y\in Y,x'\in X$ 使 $x\le y\le x'$。$X$ 为反链，故 $x=x'$，由反对称性 $x=y$，所以 $X\subseteq Y$；交换两者得相等。故确为偏序。

对单点集，$\{x\}\le\{y\}$ 当且仅当 $x\le y$，给出序嵌入。若 $X\subseteq Y$，为每个 $x$ 取见证 $y=x$，所以 $X\le Y$。因单点集的嵌入，$\mathfrak J$ 全序必使 $E$ 全序；若 $E$ 全序，每个非空反链为单点，$\varnothing$ 在所有反链之下，所以 $\mathfrak J$ 也全序。

最后，照题中“子集”的通常含义，$\varnothing$ 也属于 $\mathfrak J$，故典范映射的像是非空反链全体，整个 $\mathfrak J$ 是给 $E$ 添一个新最小元所得的全序集。题称两者典范同构须把 $\mathfrak J$ 限为非空反链。$E$ 为单点时，$\mathfrak J$ 有两元，直接反驳未作此限制的结论。

---
