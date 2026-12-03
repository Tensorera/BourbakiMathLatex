## 题面

设 G 是一个序群。对 G 的每个子集 A，令 $m(A)$ （相应地，M(A)）表示 A 在 G 中的下界（相应地，上界）所成的集合；则 $m(A) = -M(-A)$ 。a) 关系 $A \subset B$ 蕴含 $m(B) \subset m(A)$ 与 $\mathbf{M}(m(A)) \subset \mathbf{M}(m(B))$ 。

b) 我们有 $\mathbf{A} \subset \mathbf{M}(m(\mathbf{A}))$ 与 $\mathbf{M}(m(\mathbf{M}(\mathbf{A}))) = \mathbf{M}(\mathbf{A})$ 。

c) 如果 $(\mathbf{A}_{\iota})$ 是 $G$ 的任意子集族，则 $m\left(\bigcup_{\iota} \mathbf{A}_{\iota}\right) = \bigcap_{\iota} m(\mathbf{A}_{\iota})$ 。

d) 每个集合 M(B)，其中 B 是 G 中有上界的非空子集，称为 G 中的主集。对 G 中任意有下界的非空子集 A，集合 M(m(A)) 是包含 A 的最小主集；将其记为 $\langle A\rangle$ ；若 $A\subset B$ ，则 $\langle A\rangle\subset\langle B\rangle$ ；若 A 在 G 中有下确界 a，则 $\langle A\rangle=M(a)$ ，我们也把它写作 $\langle a\rangle$ 。

e) 若 A 与 B 是 G 中两个有下界的非空子集，则 $\langle A + B \rangle = \langle \langle A \rangle + B \rangle$ 。由此推出，在 G 的主集所成的集合 $\mathfrak{M}(G)$ 中，映射 $(A, B) \mapsto \langle A + B \rangle$ 是一个结合且交换的合成律，对此律 $\langle 0 \rangle = P$ 是单位元，序关系 $A \supset B$ 与该律相容，且若 G 是滤过的，则 $\mathfrak{M}(G)$ 在此结构下是完全半格序幺半群（习题 29）。此外，映射 $x \mapsto \langle x \rangle$ 从 G 到 $\mathfrak{M}(G)$ 是从序群 G 到幺半群 $\mathfrak{M}(G)$ 的一个子群上的同构。

f) 如果 $\mathfrak{M}(G)$ 的一个元素 A 在此幺半群的合成律下可逆，则其逆元为 $\mathbf{M}(-\mathbf{A}) = -m(\mathbf{A})$ （注意，若 B 是 A 的逆元，则关系 $\mathbf{B} \subset \mathbf{M}(-\mathbf{A})$ 与 $\mathbf{A} + \mathbf{M}(-\mathbf{A}) \subset \langle 0 \rangle$ 成立，由此得 $\langle \mathbf{A} + \mathbf{B} \rangle = \langle \mathbf{A} + \mathbf{M}(-\mathbf{A}) \rangle$ ）。

g) 要使 $\mathfrak{M}(G)$ 的一个元素 A 可逆，必要且充分条件是 $x + A \subset A$ 蕴含 $x \geqslant 0$ （写出 $0 \in \langle A + M(-A) \rangle$ 的一个表达式）。

## 解答

**a)–c)** $m(A)=-M(-A)$ 由取负反转顺序得到。取下界或上界都反转集合包含，所以 $A\subset B$ 给出 $m(B)\subset m(A)$，再得 $M(m(A))\subset M(m(B))$。每个 $a\in A$ 都支配所有 $m(A)$ 的元素，故 $A\subset M(m(A))$。对 $C=M(A)$ 用此包含，又因 $A\subset m(C)$ 给出 $M(m(C))\subset M(A)=C$，从而 $M(m(M(A)))=M(A)$。同时是所有 $A_\iota$ 的下界，恰好是它们并集的下界，故 $m(\bigcup_\iota A_\iota)=\bigcap_\iota m(A_\iota)$。

**d)** 若 $A$ 非空且有下界，则 $m(A)$ 非空且被任何 $a\in A$ 从上方约束，故 $M(m(A))$ 是主集。上面的包含和幂等性表明，它是包含 $A$ 的最小主集，且随 $A$ 单调。若 $a=\inf A$，则 $m(A)=\{u:u\le a\}$，所以 $M(m(A))=M(a)$。

**e)** $m(\langle A\rangle)=m(A)$，因为 $\langle A\rangle$ 中的元素按定义支配 $m(A)$。对 $B$ 的每个 $b$，$x$ 是 $A+B$ 的下界当且仅当 $x-b\in m(A)$，故 $m(A+B)=m(\langle A\rangle+B)$，从而两主集相等。记主集的运算为 $A\oplus B=\langle A+B\rangle$。上式允许删除运算内层的主集括号，故 $\oplus$ 结合、交换；主集都是向上闭的，$A+P=A$，故 $P=\langle0\rangle$ 为单位元；单调性给出它与反包含序相容。

若 $\{A_i\}$ 是非空且有共同下界的主集族，则所有 $A_i$ 包含在一个有下界的主集中，故 $\bigwedge_i A_i=\langle\bigcup_i A_i\rangle$。当 $G$ 滤过时，可给两个主集各选一个下界，再取这两个下界在 $G$ 中的共同下界，由此任何两个主集都能取下确界。对两族应用上面的并集公式，注意 Minkowski 和与并集交换，且在取所生成主集前可删除各内层括号，便得到习题 29 所需的任意有下界族的加法公式。最后，$\langle x\rangle=x+P$，所以 $\langle x\rangle\oplus\langle y\rangle=\langle x+y\rangle$，且 $\langle x\rangle\supseteq\langle y\rangle$ 当且仅当 $x\le y$。这给出所述序群同构。

**f)** 若 $A\oplus B=P$，则 $A+B\subset P$，所以 $B\subset M(-A)=-m(A)$。另一方面 $A+M(-A)\subset P$。对这些包含取主集，得 $P\subset\langle A+M(-A)\rangle\subset P$，故 $M(-A)$ 本身是逆元，由唯一性等于 $B$。

**g)** 由于 $A+M(-A)\subset P$，它生成 $P$ 恰当且仅当所生成主集含 $0$。一个元素 $t$ 是 $A+M(-A)$ 的下界，当且仅当 $t+m(A)\subset m(A)$，也就是 $-t+A\subset M(m(A))=A$。因此 $0\in\langle A+M(-A)\rangle$ 当且仅当 $-t+A\subset A$ 蕴含 $t\le0$。令 $x=-t$ 即得结论。

---
