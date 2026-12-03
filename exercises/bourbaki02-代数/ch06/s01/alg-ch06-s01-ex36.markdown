## 题面

设 $\mathbf{G}$ 是一个以 $\mathbf{P}$ 为正元素之集的滤过群。则 $\mathbf{G}$ 同构于形如 $\mathbf{Z}^{(I)}$ 的群，当且仅当存在映射 $x \mapsto d(x)$ （从 $\mathbf{P}$ 到 $\mathbf{N}$ ），使得对所有 $b$ ，或者 $b \geqslant a$ ，或者存在一个元素 $c$ ，它属于主集 $\langle a, b \rangle$ ，使得 $d(c) < d(a)$ 。（证明该条件在 $\mathbf{Z}^{(I)}$ 中成立）由映射 $d(x_{i}) = \sum_{i} x_{i}$ （当 $x_{i} \geqslant 0$ 对所有 $i$ 成立时）满足。

反之，若该条件满足，证明每个主集 $\mathbf{A} \subset \mathbf{P}$ 具有形式 $\langle a \rangle$ ，办法是取一个元素 $a$ 属于 $\mathbf{A}$ ，使得 $d(a) \leqslant d(x)$ 对所有 $x \in \mathbf{A}$ 成立。应用 VI 第 18 页定理 2。）

## 解答

按 $d$ 的定义域及题后的提示，此处 $a,b$ 取于 $P$。若把“所有 $b$”读成 $G$ 中任意元素，即使 $\mathbb Z$ 也不可能满足条件：对任意 $d:P\to\mathbb N$，取使 $d(a)$ 在 $P$ 中最小的 $a$，再取 $b=-1$，则 $b\ngeq a$ 而不存在 $d(c)<d(a)$ 的 $c\in P$。

在 $\mathbb Z^{(I)}$ 的坐标序中取 $d(a)=\sum_i a_i$。若 $b\ngeq a$，则 $c=a\wedge b\ge0$，它属于 $\langle a,b\rangle=\langle c\rangle$，且至少一个坐标严格低于 $a$、其他坐标都不高于它，因此 $d(c)<d(a)$。

反过来，令 $A$ 为包含于 $P$ 的任一主集，取使 $d(a)$ 最小的 $a\in A$。若 $b\in A$ 且 $b\ngeq a$，条件给出 $c\in\langle a,b\rangle\subset A$，$d(c)<d(a)$，矛盾。因此 $a$ 是 $A$ 的最小元，$A=\langle a\rangle$。一般主集有下界，把它按一个下界平移到 $P$ 后应用此结论可知，它也由单个元素生成。由于 $G$ 滤过，任意两元素有共同下界，其生成的主集因此给出二者的下确界。对偶地也有上确界，所以 $G$ 格序。

为验证定理 2 的 (MIN)，定义
$$
d_*(x)=\min\{d(y):y\in P,\ y\ge x\},\qquad x\in P.
$$
若 $b<a$，取 $a'\ge a$ 使 $d(a')=d_*(a)$。因 $b<a'$，存在 $c\in\langle a',b\rangle=\langle b\rangle$ 使 $d(c)<d(a')$，故 $d_*(b)\le d(c)<d_*(a)$。因此任意非空正元子集中取一个使 $d_*$ 最小的元素，即为极小元。由 VI 第 18 页定理 2，$G$ 序同构于某个 $\mathbb Z^{(I)}$。

---
