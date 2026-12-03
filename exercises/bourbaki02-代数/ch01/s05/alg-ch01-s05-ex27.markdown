## 题面

设 Y 是集合 X 的一个子集，并设 A 是 X 的置换群 $S_{X}$ 中 Y 的固定子。设 M 为 $S_{X}$ 的由满足 $sAs^{-1} \subset A$ 的元素 s 组成的子幺半群。证明 M 是 $S_{X}$ 的子群当且仅当集合 Y 与 X = Y 中有一个是有限的。

## 解答

记 $Z=X\setminus Y$，即题中的补集。$A$ 是在 $Z$ 上任意置换、在 $Y$ 上逐点固定的群，故 $sAs^{-1}$ 是在 $sZ$ 上任意置换、在其补集上逐点固定的群。若 $|Z|\leqslant1$，$A$ 平凡，于是 $M=\mathfrak S_X$。若 $|Z|\geqslant2$，$Z$ 是 $A$ 中元素的支集之并，$sZ$ 则是 $sAs^{-1}$ 中元素的支集之并，故

$$
sAs^{-1}\subseteq A\quad\Longleftrightarrow\quad sZ\subseteq Z.
$$

若 $Z$ 有限，$sZ\subseteq Z$ 蕴含等号。若 $Y$ 有限，取补集得到 $Y\subseteq sY$，同样由有限性得到等号，也就是 $sZ=Z$。所以当两者之一有限时，$M$ 是把 $Z$ 映到自身的置换所成的群。

若 $Y,Z$ 都无限，分别取互不相同的点 $y_0,y_1,\ldots$ 与 $z_0,z_1,\ldots$。令 $s$ 把 $z_i$ 送到 $z_{i+1}$，把 $y_0$ 送到 $z_0$，把 $y_{i+1}$ 送到 $y_i$，并逐点固定其余点。此映射是双射，且 $sZ=Z\setminus\{z_0\}$。因此 $s\in M$，而 $s^{-1}Z=Z\cup\{y_0\}$，故 $s^{-1}\notin M$。这证明 $M$ 不是子群。

---
