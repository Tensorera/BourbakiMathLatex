## 题面

**第 24 题** ¶

设 A 是一个环，交换与否均可，F 是 A 的满足 $l \cap m \neq 0$ （对 A 的每个左理想 $m \neq 0$ ）的左理想 l 组成的集合。

为使 $l \in F$ ，充分必要条件是：对 A 的每个元素 $a \neq 0$ ，存在 $b \in A$ 使 $ba \neq 0$ 且 $ba \in l$ 。F 的每个理想 l 都包含 A 的左基座（《代数》第 VIII 章 §5 习题 9），而且若 A 是 Artin 环，则 F 由包含 A 的左基座的那些理想组成。

**(a)** 证明 $\mathcal{F}$ 是一个拓扑化集（习题 16）。由此推出，集合 $\mathfrak{a}$ ——由 $a \in \mathbf{A}$ 中满足 $\mathfrak{l}a = 0$ （对某个 $\mathfrak{l} \in \mathcal{F}$ ）的那些 a 组成（诸 $\mathfrak{l} \in \mathcal{F}$ 的右零化子的并）——是 $\mathbf{A}$ 的一个不含幂等元的双边理想。若 $\mathbf{A}$ 是左 Noether 环，证明 $\mathfrak{a}$ 是幂零的（先证明每个元素 $a \in \mathfrak{a}$ 都是幂零的，办法是考虑诸 $a^n$ 的左零化子；然后利用《代数》第 VIII 章 § 6 习题 26 (b)）。

设 K 是一个交换域，B 是系数在 K 中、未定元为 Y 与 $X_{i}$ ( $i \geqslant 1$ ) 的多项式环。设 b 是 B 的由诸 $X_{i}X_{j}$ ( $i \neq j$ ) 与诸 $Y^{i-1}X_{i}$ 生成的理想，令 A 为商环 B/b；证明在 A 中，上面定义的理想 a 包含 Y 的类，而 Y 的类不是幂零的。

**(b)** 证明对 A 的每个左理想 m，存在 A 的一个左理想 n 使 $m \cap n = 0$ 且 $m + n \in F$ 。（取 n 为在满足 $m \cap l = 0$ 的诸左理想 l 中为极大的一个理想。）

**(c)** 若 (a) 中定义的双边理想 a 化为 0，则称环 A 为（左）neat 环。若如此，则集合 F 是幂等的（设 l、m、n 是 A 的左理想，满足 $n \in F$ ，$l \subset n$ ，$n/l$ 是 F-可忽略的，且 $m \neq 0$ 。若 $x \neq 0$ 属于 $m \cap n$ ，则存在 $r \in F$ 使 $r.x \subset l \cap m$ ）。

## 解答

称与每个非零左理想相交非零的左理想为本质左理想。对 $a\ne0$，与 $Aa$ 相交非零正是存在题给 $b$，所以逐元素判准等价。若 $L$ 是极小非零左理想，与其相交非零即包含 $L$，故每个本质左理想包含左基座。左 Artin 环的每个非零左理想包含极小非零左理想，故反过来也成立。

**(a)** 包含本质左理想的左理想仍本质。若 $I,J$ 本质，任一非零左理想先与 $I$ 相交成非零左理想，再与 $J$ 相交，证明 $I\cap J$ 本质。对 $(I:a)=\{x:xa\in I\}$，若非零左理想 $L$ 满足 $La=0$，则 $L\subseteq(I:a)$；否则取 $x\in L$ 使 $xa\ne0$，再取 $y$ 使 $0\ne yxa\in I$，则 $yx$ 给出所需非零交。因此 $\mathcal F$ 拓扑化。题给 $\mathfrak a=t_{\mathcal F}(A_s)$，由练习 17(b) 是双边理想。若非零幂等元 $e$ 属于其中，则某个本质左理想湮灭 $e$，但它必与 $Ae$ 有非零交，而 $Ae$ 的元素满足 $xe=x$，矛盾。

若 $A$ 左 Noether，对 $a\in\mathfrak a$，$\operatorname{Ann}_l(a^n)$ 的升链稳定，取 $n$ 使 $\operatorname{Ann}_l(a^n)=\operatorname{Ann}_l(a^{n+1})$。若 $a^n\ne0$，本质左理想 $\operatorname{Ann}_l(a)$ 与 $Aa^n$ 有非零交，取 $0\ne xa^n$ 在其中，则 $x a^{n+1}=0$ 迫使 $x a^n=0$，矛盾。于是每个 $a$ 幂零，再用左 Noether 环中的 Levitzki 定理（题引《代数》习题）得 $\mathfrak a$ 幂零。

在题给的例子中，记 $y,x_i$ 为各类。由于关系是单项式关系，每个元素唯一写成 $f(y)+\sum_{i\ge2}x_i f_i(x_i,y)$（有限和，且每个 $f_i$ 的 $y$ 次数 $<i-1$）。若 $f\ne0$，置 $r=\operatorname{ord}_y f$，取足够大的 $i$，避开和中的指标且 $i-2\ge r$。将原元素乘 $x_i y^{i-2-r}$，所得非零元被 $y$ 湮灭：只有 $f$ 的最低次项保留，其他指标的项积为零。若 $f=0$，选非零的第 $i$ 项，令 $r=\operatorname{ord}_y f_i$，再乘以 $x_i y^{i-2-r}$，同样得到非零且被 $y$ 湮灭的元。于是由逐元素判准，$y$ 的零化子本质，$y\in\mathfrak a$。但在 $A/(x_i:i\ge1)=K[Y]$ 中它仍为 $Y$，故不幂零。

**(b)** 由 Zorn 引理取与 $\mathfrak m$ 交为零的极大左理想 $\mathfrak n$（链并仍交零）。如果 $\mathfrak m+\mathfrak n$ 不是本质的，取非零左理想 $L$ 与它交为零。则 $\mathfrak n+L$ 真包含 $\mathfrak n$，而与 $\mathfrak m$ 仍交为零：若 $m=n+\ell$，则 $\ell=m-n$ 同时属于 $L$ 与 $\mathfrak m+\mathfrak n$，所以为零，随后 $m=0$。这违背极大性。

**(c)** 若 $\mathfrak l\in\mathcal F\mathcal F$，选 $\mathfrak n\in\mathcal F$ 使 $\mathfrak n/\mathfrak l$ 可忽略。对任一非零左理想 $\mathfrak m$，取 $0\ne x\in\mathfrak m\cap\mathfrak n$。有某个 $\mathfrak r\in\mathcal F$ 满足 $\mathfrak r x\subseteq\mathfrak l\cap\mathfrak m$，且 $\mathfrak r x\ne0$，否则 $x\in\mathfrak a=0$。故 $\mathfrak l$ 本质，得到 $\mathcal F\mathcal F\subseteq\mathcal F$，反向显然。

---
