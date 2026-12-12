## 题面

设 A 与 B 是向量空间 E 中两个不相交的凸集。证明：存在 E 中两个不相交的凸集 C、D，使 $A \subset C$、$B \subset D$ 且 $C \cup D = E$。（对由满足 $A \subset M$ 与 $B \subset N$ 的不相交凸集对 (M, N) 所成的集，应用 S, III, § 2.4 的 th. 2，并用关系 $0 \notin M - N$ 表达 M 与 N 不相交这一事实。为证 $C \cup D = E$，假设 $x_{0} \notin C \cup D$ 而得出矛盾；若 $C'$（相应地 $D'$）是 $C \cup \{x_{0}\}$（相应地 $D \cup \{x_{0}\}$）的凸包，则证明 $C' \cap D \neq \varnothing$ 与 $C \cap D' \neq \varnothing$ 不可能同时成立。）

## 解答

以逐坐标包含关系排列所有包含 $(A,B)$ 的不交凸集对。不交性可写成 $0\notin M-N$，所以一条链中的两坐标分别取并，仍给出不交凸集对：若有一个共同点，两次出现它的指标可比较。由 Zorn 引理取极大对 $(C,D)$。

若 $x\notin C\cup D$，由极大性，添入 $x$ 后分别取凸包，两种添法都将破坏不交性。特别是 $C,D$ 都非空，因为某一坐标为空时可直接向其添入 $x$。故有 $c,c'\in C$、$d,d'\in D$ 及 $t,s\in(0,1)$，使
$$
d=(1-t)c+tx,\qquad c'=(1-s)d'+sx.
$$
消去 $x$ 得 $s(1-t)c+tc'=sd+t(1-s)d'$。两边同除以 $s+t-st>0$，即得 $C,D$ 的一个共同点，矛盾。

---
