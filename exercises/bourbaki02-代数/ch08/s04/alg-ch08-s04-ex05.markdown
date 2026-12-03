## 题面

设 M 是一个有限长度的模，$M = \oplus_{i \in I} M_i$ 是 M 分解为不可分解子模直和的一个分解。设 $J \subset I$ 是 i 与 j 之间关系“模 $M_i$ 与 $M_j$ 同构”的一个等价类；令 $M_J = \oplus_{i \in J} M_i$。举一个例子表明 $M_J$ 不一定在 M 的每个自同构下稳定（取 M 为有限长度的 Z-模并利用习题 4）。

## 解答

取 $M=\mathbb Z/p\mathbb Z\oplus\mathbb Z/p^2\mathbb Z$，两个因子均不可分解且不同构。由 $a\mapsto pa$ 给出前一因子到后一因子的非零同态，所以按习题 4，前一因子组成的 $M_J$ 不在每个自同构下稳定。具体自同构为 $(a,b)\mapsto(a,b+pa)$，其逆将加号换为减号。

---
