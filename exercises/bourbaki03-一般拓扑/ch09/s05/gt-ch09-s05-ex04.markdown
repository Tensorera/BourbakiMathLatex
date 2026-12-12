## 题面

设 $\mathbf{X}$、$\mathbf{Y}$ 是两个拓扑空间，$\mathbf{A}$（相应地，B）是 $\mathbf{X}$（相应地，Y）的子集。

a) $\mathbf{A} \times \mathbf{B}$ 在 $\mathbf{X} \times \mathbf{Y}$ 中无处稠密（相应地，完备）当且仅当两集 $\mathbf{A}, \mathbf{B}$ 之一无处稠密（相应地，$\mathbf{A}$ 与 $\mathbf{B}$ 均为闭集且其中之一完备）。

b) $\mathbf{A} \times \mathbf{B}$ 在 $\mathbf{X} \times \mathbf{Y}$ 中是瘦集当且仅当 $\mathbf{A}$ 与 $\mathbf{B}$ 都是瘦集。

## 解答

**a)** 由 $\overline{A\times B}=\bar A\times\bar B$，且乘积的内部是两内部的乘积，得到关于无处稠密的等价。若 $A,B$ 都非空，$A\times B$ 闭当且仅当两者都闭（取非空截面即可得必要性）；其中一点 $(a,b)$ 孤立当且仅当 $a,b$ 分别在 $A,B$ 中孤立。因此闭乘积没有孤立点，当且仅当其中一个因子没有孤立点。若一因子为空，乘积本身为空，从而也是完备集，不能据此要求另一因子闭。

**b)** 设 $A,B$ 非空。若 $A$ 不是瘦集，取 $X$ 中完备集 $P$，使 $A\cap P$ 在 $P$ 的某非空开部分稠密；再取 $b\in B$，令 $Q=\overline{\{b\}}\subset Y$。$P\times Q$ 完备，而 $(A\times B)\cap(P\times Q)$ 的闭包含有该开部分与 $Q$ 的乘积，所以 $A\times B$ 不瘦。若 $B$ 不瘦同理。

反之，设 $A,B$ 都瘦而 $A\times B$ 不瘦。则有完备集 $P$ 和非空相对开 $O\subset P$，使 $A\times B$ 的迹稠密于 $O$。令 $P'=\overline O^{\,P}$，它闭且无孤立点，且 $(A\times B)\cap P'$ 稠密于 $P'$。令 $C=\overline{\pi_X(P')}$。$A\cap C$ 在 $C$ 中稠密，故由 $A$ 瘦，$C$ 必有孤立点 $x$，且 $x$ 必属于 $\pi_X(P')$。于是 $P'$ 中的 $x$-截面是非空相对开集，无孤立点。该截面对应于 $Y$ 中的一个闭集（由 $y\mapsto(x,y)$ 连续），因此对应一个完备集。由于它在 $P'$ 中开，$B$ 在该完备集中的迹稠密，与 $B$ 瘦矛盾。若有空因子，空乘积总为瘦集；题面的必要性须限于非空因子。

---
