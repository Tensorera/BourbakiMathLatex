## 题面

**第 21 题**

设 A 是一个交换环，$\mathcal{F}$ 是 A 的理想的一个拓扑化且幂等的集合。

**(a)** 这时环 $\mathbf{A}_{\mathcal{F}}$ 是交换的（注意，若 $\mathfrak{m} \in \mathcal{F}$ 且

$$
u \in \operatorname{Hom} _ {\mathbf {A}} (\mathfrak {m}, \mathbf {A}),
$$

则 $u(\mathfrak{m}^2) \subset \mathfrak{m}$ ；若 $v$ 是 $\operatorname{Hom}_{\mathbf{A}}(\mathfrak{m}, \mathbf{A})$ 的另一个元素，证明

$$
v (u (x y)) = u (v (x y))
$$

对 $x \in \mathfrak{m}, y \in \mathfrak{m}$ 成立）。

**(b)** 设 $\mathcal{F}'$ 是理想 $l'$ （ $\mathbf{A}_{\mathcal{F}}$ 的，满足 $\mathbf{A}_{\mathcal{F}} / l'$ 是 $\mathcal{F}$ -可忽略的）组成的族（习题 19 (h)）。证明映射 $\mathfrak{p} \mapsto \mathfrak{p}_{\mathcal{F}}$ 是理想 $\mathfrak{p}$ （ $\mathbf{A}$ 的、不属于 $\mathcal{F}$ 的）全体到 $\mathbf{A}_{\mathcal{F}}$ 的不属于 $\mathcal{F}'$ 的素理想全体上的一个双射。（先证明若 $\mathbf{A}$ 是整环，则 $\Lambda_{\mathcal{F}}$ 也是整环，作与 (a) 中相同的注记；然后利用习题 19 (d) 的正合列证明 $\mathfrak{p}_{\mathcal{F}}$ 是素的。若 $\mathfrak{p}'$ 是 $A_{\mathcal{F}}$ 的一个不属于 $\mathcal{F}'$ 的素理想且 $\mathfrak{p} = j_{\mathrm{A}}^{-1}(\mathfrak{p}')$ ，则回忆 $\mathfrak{p}' = \mathfrak{p}_{\mathcal{F}}$ 。

**(c)** 设 B 是一个 A-代数，G 是 B 的满足 $B_{s}/!$ 是 F-可忽略的左理想 l 组成的集合。证明 G 是 B 的包含一个形如 B.m 的理想（其中 $m \in F$ ）的左理想组成的集合；由此推出 G 是拓扑化的且幂等的，并且对每个 B-模 N，有 FN = GN 且 $N_{F}$ 典范地等同于 $N_{G}$ 。

**(d)** 设 S 是 A 的一个乘性子集，F 是 A 的与 S 相交的理想组成的集合。证明 F 是拓扑化的且幂等的，并且对每个 A-模 M，$M_{(F)}$ 与 $M_{F}$ 都典范地等同于 $S^{-1}M$ （注意 F 的每个理想都包含一个主理想 As，其中 $s \in S$ ）。

## 解答

**(a)** 若 $u,v:\mathfrak m\to A$，对 $x,y\in\mathfrak m$ 有 $u(xy)=yu(x)$、$v(xy)=xv(y)$，都在 $\mathfrak m$ 中，且 $v(u(xy))=u(x)v(y)=u(v(xy))$。因此 $A_{(\mathcal F)}$ 的乘法在限制至 $\mathfrak m^2\in\mathcal F$ 后交换。对 $Q=A_{\mathcal F}$ 也可直接证明。若 $q\in Q$，存在 $\mathfrak m\in\mathcal F$ 使 $j_A(\mathfrak m)q\subseteq j_A(A)$。对 $a\in A,b\in\mathfrak m$，$j_A(b)(j_A(a)q-qj_A(a))=0$，因 $A$ 交换，且 $j_A(b)q$ 已属于其交换的像。由 $Q$ 无可忽略元素，$j_A(A)$ 在 $Q$ 中是中央的。若又有 $q'$，选一个类似的 $\mathfrak n$，则所有 $j_A(bc)$（$b\in\mathfrak m,c\in\mathfrak n$）都湮灭 $qq'-q'q$，因 $(j_A(b)q)$ 与 $(j_A(c)q')$ 已在 $j_A(A)$ 中且交换。$\mathfrak m\mathfrak n\in\mathcal F$，故 $qq'=q'q$。

**(b)** 题面左侧也应限定为**素**理想。若 $A$ 是整环且 $0\notin\mathcal F$，则 $A_{\mathcal F}$ 也是整环：它嵌入分式域，因为每个非零理想到 $A$ 的线性映射等于乘一个分式，限制保持这个分式，且非零理想上的乘子唯一。现取素理想 $\mathfrak p\notin\mathcal F$。$A/\mathfrak p$ 的非零元素零化子都等于 $\mathfrak p$，故它无可忽略元素。由 (c) 的基变换结论，可将 $(A/\mathfrak p)_{\mathcal F}$ 看作对整环 $A/\mathfrak p$ 的拓扑化族局部化，该族不含零，故它是整环。练习 19(d) 将 $Q/\mathfrak p_{\mathcal F}$ 嵌入这整环，且 $A/\mathfrak p$ 的典范映射单射。这里 $Q$ 到 $(A/\mathfrak p)_{\mathcal F}$ 的箭头是环同态，因为它由典范映射及作用的唯一延拓得到。因此 $\mathfrak p_{\mathcal F}$ 素，且收缩等于 $\mathfrak p$，故不属于 $\mathcal F'$。

反之，若 $\mathfrak p'$ 是 $Q$ 的素理想且不在 $\mathcal F'$ 中，收缩 $\mathfrak p=j_A^{-1}(\mathfrak p')$ 是素且不在 $\mathcal F$ 中。$Q/\mathfrak p'$ 作为 $A$-模没有非零可忽略元素，因为其任一非零元素的 $A$-零化子等于 $\mathfrak p$。于是 $\mathfrak p'$ 本身是局部的：若一个从 $\mathcal F$ 左理想到 $\mathfrak p'$ 的映射在 $Q$ 中延拓为乘某个 $q$，则 $q$ 模 $\mathfrak p'$ 被该左理想湮灭，所以 $q\in\mathfrak p'$。由练习 19(d) 应用于 $\mathfrak p'\subset Q$，得 $\mathfrak p'=\mathfrak p_{\mathcal F}$。

**(c)** 若 $B/\mathfrak l$ 可忽略，$1+\mathfrak l$ 的 $A$-零化子是某个 $\mathfrak m\in\mathcal F$，故 $B\mathfrak m\subseteq\mathfrak l$。反之若有此包含，$A$ 的像在 $B$ 中中央，故 $\mathfrak m$ 湮灭 $B/\mathfrak l$。对每个 $x\in N$，应用此判准于其 $B$-零化子，得 $\mathcal FN=\mathcal GN$。$\mathcal G$ 的可忽略模因而在 $B$-模范畴中对子模、商、有限和、扩张封闭，按练习 18 的循环模判准它拓扑化且幂等。每个 $b\in B$ 对 $N$ 的乘法是 $A$-线性，局部化后给 $N_{\mathcal F}$ 一个相容 $B$-作用。$N\to N_{\mathcal F}$ 仍有 $\mathcal G$-可忽略核及余核。练习 19(c) 的延拓性质在 $B$-模下仍成立：对 $B$-线性数据的 $A$-线性唯一延拓必与每个 $b$ 的作用交换，由唯一性验证。因此 $N_{\mathcal F}$ 也是 $N_{\mathcal G}$。

**(d)** $S$-可忽略模正是每个元素被某个 $s\in S$ 湮灭的模。成员含一个 $(s)$，所以 $\mathcal F$ 拓扑化；可忽略性对扩张封闭（先杀掉商中的类，再杀掉留在核的元素），故幂等。定义
$$
M_{(\mathcal F)}\longrightarrow S^{-1}M,\qquad [f]\longmapsto f(s)/s
$$
其中先限制至 $(s)$，$s\in S$。在相同代表上换取 $t$ 可比较 $f(st)=t f(s)=s f(t)$，所以良定义。若像为零，某个 $u\in S$ 消去 $f(s)$，限制到 $(us)$ 即为零，故此映射单射。对 $L=M/t(M)$，任意分式 $\ell/s$ 可由 $(s)\to L$、$as\mapsto a\ell$ 表示：$as=0$ 使 $a\ell$ 被 $s$ 湮灭，因 $L$ 无可忽略元素，它为零。故 $M_{\mathcal F}\simeq S^{-1}L\simeq S^{-1}M$。

题面的 $M_{(\mathcal F)}$ 一般只嵌入局部化。反例取 $A=\mathbb Z\oplus T$，$T=\bigoplus_{n\ge1}\mathbb Z/p^n\mathbb Z$ 为平方零理想，$M=A$，$S=\{p^n:n\ge0\}$。若 $f:(p^n)\to A$，则 $f(p^n)$ 被 $T[p^n]$ 湮灭，其整数分量须被 $p^n$ 整除（$T[p^n]$ 含一个阶 $p^n$ 的元）。因此在 $S^{-1}A=\mathbb Z[1/p]$ 中，$f(p^n)/p^n$ 总为整数，不能得到 $1/p$。

---
