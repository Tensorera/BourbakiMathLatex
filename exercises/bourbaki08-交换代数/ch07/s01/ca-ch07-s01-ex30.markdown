## 题面

**第 30 题** ¶

若在幺半群 D(A) 中，每个有限生成除子（习题 11）都是正则元，则称整环 A 为正则整闭的。每个完全整闭整环都是正则整闭的；每个伪 Bézout 整环（习题 21）都是正则整闭的。

**(a)** 若 A 是正则整闭的，且 $d, d', d''$ 是三个有限生成除子，则关系 $d + d'' \leqslant d' + d''$ 蕴含 $d \leqslant d'$。

**(b)** 由 (a) 推出，整环 A 为正则整闭的充要条件是：对 A 的每个分式理想 a，只要 $\text{div}(a)$ 是有限生成除子，就有 $a: a = A$；特别地，A 是整闭的（习题 6 (b)）。（使用事实 A: (bc) = (A: b): c，其中 b、c 是 A 的两个分式理想，并取 b = a、c = A: a。）此外，$\text{div}(a)$ 在 D(A) 中是可逆的。

**(c)** 设 A 为正则整闭整环，K 为其分式域；A 的有限生成除子幺半群 $\mathrm{D}_{f}(\mathrm{A})$ 在 $\mathrm{D}(\mathrm{A})$ 中生成一个格序群 $\mathrm{G}_{f}(\mathrm{A})$。对每个多项式 $p \in K[X]$，令 $d(p)$ 表示 A 的由 p 的系数生成的分式理想的除子；对 $\mathrm{K}(\mathrm{X})$ 中的每个有理函数 r = p/q，其中 p、q 属于 $K[X]$ 且 $q \neq 0$，$d(p) - d(q)$ 在 $\mathrm{G}_{f}(\mathrm{A})$ 上是良定义的（与将 r 表示为两个多项式之商的方式无关）；记为 $d(r)$（参见习题 12 (c)）。若记 $\gamma(r) = ((r), d(r))$，其中 (r) 是 $K[X]$ 中由 r 生成的分式主理想，则 $\gamma$ 是有序群 $\mathcal{P}^{*}(\mathrm{A}[\mathrm{X}])$（§3 第 2 节的记号）到乘积有序群的一个子群的同构

$$
\mathscr {P} ^ {*} (\mathrm{K} [ \mathrm{X} ]) \times \mathrm{G} _ {f} (\mathrm{A}) \subset \mathscr {P} ^ {*} (\mathrm{K} [ \mathrm{X} ]) \times \mathrm{D} (\mathrm{A}).
$$

证明 $\mathbf{A}[\mathbf{X}]$ 是正则整闭整环，且 $\mathrm{D}_f(\mathbf{A}[\mathbf{X}])$ 同构于 $\mathcal{P}^* (\mathbf{K}[\mathbf{X}])\times \mathrm{D}_f(\mathbf{A})$（使用 (a)、(b) 以及习题 29 (b)）。

**(d)** 设 B 为整闭整环，K 为其分式域，A 为多项式环 K[X, Y] 的子环，由常数项属于 B 的多项式组成。证明若 $B \neq K$，则 A 整闭但不是正则整闭（证明除子 $\inf(\text{div}(X), \text{div}(Y))$ 对应于某个除性理想 a，使 $a: a \neq A$）。

## 解答

完全整闭时 $\mathrm D(A)$ 本身是群，所以每个除子正则（即可以消去）；伪 Bézout 时有限生成除子的除性包为主，也可消去。这先验证题首两个断言。

**(a)** 除子的下确界与加法相容，因为下确界对应理想的和。若 $d+d''\le d'+d''$，则
$$
d+d''=\inf(d+d'',d'+d'')=\inf(d,d')+d'' .
$$
消去正则元 $d''$，得 $d=\inf(d,d')$，即 $d\le d'$。

**(b)** 若 $x\mathfrak a\subseteq\mathfrak a$ 且 $d=\operatorname{div}\mathfrak a$ 有限生成，则 $\operatorname{div}(x)+d\ge d$。由 (a) 得 $\operatorname{div}(x)\ge0$（对 $x=0$ 显然），故 $x\in A$。这给所需的自传递子等式。反之，若该等式处处成立，将它用于任一有限生成除子所对应的除性理想。由习题 6 (a)（或用 $A:(\mathfrak a(A:\mathfrak a))=(A:(A:\mathfrak a)):\mathfrak a$）知该除子可逆，特别可消去。对有限生成整理想的自传递子应用习题 6 (b)，得 $A$ 整闭。

**(c)** $\mathrm D_f(A)$ 对加法、有限下确界都封闭；其所有元素由 (b) 在 $\mathrm D(A)$ 中可逆。故它们生成的群是格序的，因为对两个差的下确界可先加公共项化为 $\mathrm D_f(A)$ 内的下确界，再减回。习题 12 (c) 给 $d(pq)=d(p)+d(q)$（分式系数清分母即可），从而 $d(r)=d(p)-d(q)$ 与表示无关，且是乘法到加法的同态。对 $r\in K(X)^\times$，
$$
r\in A[X]\quad\Longleftrightarrow\quad
r\in K[X]\ \text{且}\ d(r)\ge0.
$$
后一个条件在 $r$ 为多项式时等价于系数理想包含于 $A$。因此 $\gamma$ 检测整除序，且其核恰为 $A[X]^\times$，给出所需序嵌入。

为算有限生成除子，令 $I$ 是 $A[X]$ 中由有限个非零分式生成的分式理想，取其在 $K[X]$ 中扩张所生成的分式主理想的首一代表 $h$（首一多项式之商）。则 $J=h^{-1}I$ 的生成元 $p_i$ 在 $K[X]$ 中生成单位理想。令 $\mathfrak a$ 为各 $p_i$ 的全部系数生成的 $A$ 分式理想。我们有
$$
\widetilde J=\widetilde{\mathfrak a}[X].
$$
一方面，所有含 $\mathfrak a$ 的主分式理想 $uA$ 均给出包含 $J$ 的 $uA[X]$；对它们取交，得 $\widetilde J$ 的成员必须是系数在 $\widetilde{\mathfrak a}$ 中的多项式。另一方面，若 $vA[X]$ 包含 $J$，则 $p_i/v\in A[X]$，因各 $p_i$ 在 $K[X]$ 中生成单位理想而 $1/v\in K[X]$。并且 $d(v)\le d(p_i)$ 对所有 $i$，故 $d(v)\le\operatorname{div}\mathfrak a$。若 $p$ 的系数在 $\widetilde{\mathfrak a}$，则 $d(p)\ge\operatorname{div}\mathfrak a$ 且 $p/v\in K[X]$，由上式得 $p/v\in A[X]$。故 $p$ 属于所有这些包含 $J$ 的主分式理想，证得相反包含。

这样 $(\,(h),\operatorname{div}\mathfrak a\,)$ 唯一描述 $\widetilde I=h\widetilde{\mathfrak a}[X]$，且每一对均可实现：取 $\mathfrak a$ 的有限生成理想代表，先用其常数生成 $J$，再乘 $h$。对两个归一化的 $J$ 相乘，其 $K[X]$ 扩张还为单位理想，乘积各生成多项式的系数除子由 $d(pq)=d(p)+d(q)$ 给出；对各乘积取下确界，所得是两原除子之和。首一代表 $h$ 的乘法也相容。因此这是所称
$\mathrm D_f(A[X])\simeq\mathcal P^*(K[X])\times\mathrm D_f(A)$ 的幺半群同构。其序可用前面的 $\gamma$ 逐项检验：例如 $h\widetilde{\mathfrak a}[X]\subseteq h'\widetilde{\mathfrak a'}[X]$ 恰当 $h/h'\in K[X]$ 且 $d(h/h')+\operatorname{div}\mathfrak a\ge\operatorname{div}\mathfrak a'$。

最后若 $r$ 稳定一个除子有限生成的理想，亦稳定其除性包 $h\widetilde{\mathfrak a}[X]$。用其中一个非零常数（消去 $h$ 后）可知 $r\in K[X]$；每一系数都稳定 $\widetilde{\mathfrak a}$，因而按 (b) 在 $A$ 中。所以 $r\in A[X]$，再用 (b)，$A[X]$ 正则整闭。

**(d)** 设 $M=(X,Y)K[X,Y]$，则 $A=B+M$，其分式域为 $K(X,Y)$。若一个元素整于 $A$，它先属于整闭的 $K[X,Y]$；取其常数项，得一个在 $K$ 中整于 $B$ 的元素，故在 $B$。因此 $A$ 整闭。令 $I=AX+AY$。若 $uA$ 包含 $I$，则 $X/u,Y/u\in K[X,Y]$，而 $X,Y$ 在该唯一分解整环互素，故 $1/u\in K[X,Y]$。于是 $M/u\subseteq M\subseteq A$，所以 $M\subseteq\widetilde I$。反过来，对 $A$ 中任何常数项 $b\ne0$ 的多项式 $f$，取 $c\in K$ 使 $cb\notin B$（因 $B\ne K$）。$c^{-1}A$ 包含 $I$，却不含 $f$，故 $\widetilde I=M$。但 $M:M$ 包含 $K[X,Y]$，严格大于 $A$。由 (b)，有限生成除子 $\operatorname{div}I$ 反驳正则整闭性。

---
