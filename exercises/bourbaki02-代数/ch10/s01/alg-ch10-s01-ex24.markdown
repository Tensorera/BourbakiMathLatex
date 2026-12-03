## 题面

设 $i: \mathbf{A} \to \mathbf{I}$ 为 A-模 $\mathbf{A}_{s}$ 的一个内射包络。我们设 $\mathbf{E} = \operatorname{End}_{\mathbf{A}}(\mathbf{I})$ 与 $\mathbf{B} = \operatorname{End}_{\mathbf{E}}(\mathbf{I})$ ，使得 $\mathbf{B}$ 是 A-模 I 的双交换子（VIII，§ 3，定义 1）。我们把 $\mathbf{A}$ 视为 $\mathbf{B}$ 的一个子环。用 $j: \mathbf{B} \to \mathbf{I}$ 与 $p: \mathbf{E} \to \mathbf{I}$ 表示由 $j(b) = b(i(1))$ 与 $p(u) = u(i(1))$ （对 $b \in \mathbf{B}$ , $u \in \mathbf{E}$ ）定义的映射。

a) 证明 $p$ 是满射且 $j$ 是单射。

b) 证明以下条件是等价的：

α) 映射 p 是双射的。

β) 映射 j 是双射。

γ) A-模 B 是内射的。

若这些条件得到满足，则映射 $j^{-1} \circ p$ 是从环 E 到 B 的相反环上的一个同构。

c) 设 $\mathfrak{F}$ 为左理想 $a$ （ $A$ 中）组成的集合，满足 $a \cap b \neq (0)$ 对每个非零左理想 $b$ 都成立。用 $s(A)$ 表示满足如下条件的元素 $a$ （ $A$ 中）组成的集合：存在 $a \in \mathfrak{F}$ 使得 $aa = 0$ 。证明 $s(A)$ 是 $A$ 的一个双边理想。

d) 证明以下条件是等价的：

α) $s(\mathbf{A}) = 0.$

β) 环 E 是半本原的。

γ) 环 B 是绝对平坦的。

若这些条件满足，则 $b$ ) 的等价性质成立。

（设 $s(I)$ 为元素 $x$ （I 中）组成的集合，其中存在 $\mathfrak{a} \in \mathfrak{F}$ 使得 $\mathfrak{a} x = 0$ 。利用习题 23，证明 $p^{-1}(s(I))$ 等于 E 的根 $r$ ，由此得到蕴含关系 $\beta) \Rightarrow \alpha$ 。然后证明 $\alpha$ 蕴含 $r = \text{Ker } (p) = 0$ ，它蕴含 $\beta$ 与 $\gamma$ （根据习题 23），也蕴含条件 $\alpha$ （ $b$ ) 的）。最后证明 $\gamma$ 蕴含 $\alpha$ 。）

e) 若 A 是左诺特的，则理想 s(A) 是幂零的（首先证明 s(A) 的每个元素 a 都是幂零的，考虑 $a^{n}$ 的左零化子；然后利用 VIII，§ 9，习题 8 b））。

## 解答

记 $e=i(1)$，把 $i(A)$ 识别成 $A$。

a) 任给 $x\in I$，$A\to I,\ a\mapsto ax$ 可由内射性延拓到 $I$ 上的 $A$-自同态，因此 $p$ 满射。若 $b(e)=0$，对每个 $x=u(e)$ 有 $b(x)=u(b(e))=0$，故 $j$ 单射。

b) 若 $p$ 双射，对每个 $x=p(t)$ 定义 $b_x(p(u))=p(ut)$。它与 $E$ 作用交换，且 $b_x(e)=x$，故 $j$ 满射。又 $b_{p(t)}b_{p(s)}(p(u))=p(ust)$，故 $j^{-1}p$ 反转乘法。若 $j$ 双射，它也是 $A$-模同构（对左乘 $a$ 比较求值），所以 $B$ 内射。若 $B$ 内射，$j(B)$ 在 $I$ 中有补，而它含本质子模 $A$，故 $j(B)=I$。从 $j$ 双射也可推出 $p$ 单射：若 $u(e)=0$，则 $u(j(b))=b(u(e))=0$ 覆盖全 $I$，故 $u=0$。

c) 对任意左模 $V$，被某本质左理想消去的元素组成子模：加法用本质理想的交，作用 $a$ 后用 $\{r:ra\in L\}$，它是本质的，因为任一非零左理想右乘 $a$ 后若为零就已全落其中，否则与 $L$ 非零相交并拉回。取 $V=A$ 得左理想，再由 $L(xa)=(Lx)a=0$ 得它也是右理想。

d) 由定义 $\operatorname{Ann}_A(p(u))=\ker u\cap A$。因为 $A\subset I$ 本质，这个交在 $A$ 本质恰当 $\ker u$ 在 $I$ 本质，故 $p^{-1}(s(I))=J(E)$（习题 23）。$J(E)=0$ 及 $p$ 满射推出 $s(I)=0$，故 $s(A)=0$。反向，$s(I)$ 是子模且 $A$ 本质，非零就会和 $A$ 非零相交；所以 $s(A)=0$ 蕴含 $s(I)=0$，从而 $J(E)=0$、$\ker p=0$。习题 23 给 $E$ 正则，b) 将 $B$ 识别为其反环，所以亦正则，且 b) 的条件成立。

若 $B$ 正则而某 $0\ne a\in s(A)$，取 $a=aba$，置 $f=ab$（非零幂等元）。对 $x\in Bf$，$xa=0$ 蕴含 $x=xf=xab=0$。但 $Bf$ 在 $j$ 的嵌入下作为非零 $A$-子模和 $A$ 非零相交（$j$ 在 $A$ 上为 $i$）。而 $\operatorname{Ann}_A(a)$ 本质，必再与 $A\cap Bf$ 非零相交，矛盾。故 $s(A)=0$。

e) 对 $a\in s(A)$，左零化子 $\operatorname{Ann}_l(a^n)$ 的上升链终将稳定。若在稳定处 $a^n\ne0$，则 $Aa^n$ 与 $\operatorname{Ann}_l(a)$ 非零相交，故有 $x a^n\ne0$、$x a^{n+1}=0$，矛盾。因此 $a$ 幂零。由 Levitzki 定理（题给 VIII §9 相关习题），左诺特环的诣零双边理想幂零，应用于 $s(A)$。

---
