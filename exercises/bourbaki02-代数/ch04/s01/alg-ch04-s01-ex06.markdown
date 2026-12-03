## 题面

设 K 为一个交换域， I 为一个集合， L 为环 K 上由集合 I 生成的自由结合代数（III，第448页，定义2），带有III第458页所定义的分次。我们按照IV第2页的方式定义 L 中元素的次数以及齐次元的概念。a) 证明 $\deg(uv) = \deg(u) + \deg(v)$ 且 $\deg(u + v) \leqslant \sup(\deg(u), \deg(v))$ （对 $u, v \in L$ ）。

b) 给定 $u, v, q, q' \in L$ 满足 $\deg(u) \geqslant \deg(v)$ 且 $\deg(qu - q'v) < \deg(ku)$ ；证明存在 $q'' \in L$ 使得 $\deg(u - q''v) < \deg(u)$ 。

c) 给定 $u, v, q, q' \in L$ ，满足 $\deg u \geqslant \deg v > \deg (qu - q'v)$ ；证明存在 $q'' \in L$ 使得 $\deg (u - q''v) < \deg v$ 。

d) 给定 $u, v, u', v' \in L$ ，齐次且满足 $uv = u'v'$ 及 $\deg v \geqslant \deg v' \geqslant 0$ ；存在 $t \in L$ 使得 $u' = ut, v = tv'$ 。

e) 给定 $u, v \in L$ ，齐次，满足 $uv = vu$ ；存在 $w \in L$ 、 $a, b \in K$ 与 $m, n \in K$ ，使得 $u = aw^m$ , $v = bw^n$ 。

f) 设 $u, v \in L$ 使得存在 $a, b \in L$ （非零）满足 $au = bv$ ；则存在 $m, d \in L$ ，使得 $u$ 与 $v$ 公有的左倍式（相应地，右因式）是 $m$ 的左倍式（相应地， $d$ 的右因式）。

## 解答

令 $V$ 是以 $I$ 为基的 $K$-空间。自由结合代数按词长分解为 $L_j=V^{\otimes j}$，$L_0=K$，相乘就是连接张量。记非零元素的最高次齐次分量为 $\operatorname{in}(u)$，并约定 $\deg0=-\infty$。

**(a)** 非零 $u,v$ 的最高次乘积分量是 $\operatorname{in}(u)\otimes\operatorname{in}(v)$，其两个因子在域上均非零，故它非零。因此 $\deg(uv)=\deg u+\deg v$。相加不能产生原来没有的更高次数，故 $\deg(u+v)\leqslant\max(\deg u,\deg v)$。零元的情形由约定涵盖。

**(d)** 先证明分解所需的齐次结论。需要假设 $u\ne0$，否则可取 $u=u'=0$，$v,v'$ 为不同的一次基字母，结论一般不成立。设 $a=\deg u$、$c=\deg v'$、$b=\deg v-c\geqslant0$。由 (a)，$\deg u'=a+b$，已给关系可写成

$$
u\otimes v=u'\otimes v'
\quad\text{于 }L_a\otimes L_b\otimes L_c.
$$

取 $L_a$ 上满足 $\ell(u)=1$ 的线性形式，并作用在第一因子。得到 $v=t\otimes v'$，其中 $t=(\ell\otimes1)u'\in L_b$。因 $v'\ne0$，再从原式消去第三因子的 $v'$，得 $u'=u\otimes t$。即所求的 $v=tv'$、$u'=ut$。

**(b)** 右边的 $\deg(ku)$ 应读作 $\deg(qu)$。严格不等式意味着 $qu\ne0$，且 $q'v$ 具有与它相同的最高次分量。故

$$
\operatorname{in}(q)\operatorname{in}(u)
=\operatorname{in}(q')\operatorname{in}(v).
$$

由于 $\deg u\geqslant\deg v$，(d) 给出 $\operatorname{in}(u)=t\operatorname{in}(v)$。取 $q''=t$，即可消去 $u$ 的最高次分量。

**(c)** 这里需要 $q\ne0$。若允许 $q=q'=0$，取不同字母 $u=X,v=Y$ 就是反例。设 $q\ne0$，记 $D=qu-q'v$。只要当前的 $u_0$ 次数不小于 $\deg v$，则 $\deg(qu_0)\geqslant\deg v>\deg D$，可由 (b) 减去适当左倍式 $t v$ 降低其次数。同时将当前的 $q'_0$ 改为 $q'_0-qt$，便保持 $qu_0-q'_0v=D$ 不变。重复此步有限次，得到次数小于 $\deg v$ 的 $u-q''v$。

**(e)** 指数应为非负整数。若一个元素为零或标量，可用指数 $0$ 表示标量，并取另一个元素为 $w$。否则设 $u,v$ 的次数都为正，不妨设 $\deg u\geqslant\deg v$。把 (d) 应用于 $vu=uv$，得 $u=vt=tv$，且 $t$ 齐次，$\deg t=\deg u-\deg v$。若 $t$ 为标量，则两者是同一个元素的标量倍。否则 $\deg v+\deg t<\deg u+\deg v$，对可交换的 $v,t$ 归纳，可把两者写成同一个齐次元素 $w$ 的幂乘以标量。于是 $u=vt$ 也有同一形式。归纳至此完成。

**(f)** 若 $u=v=0$，可取 $m=d=0$。若恰一个为零，因 (a) 的无零因子性，不可能满足假设。其余设都非零，不妨 $\deg u\geqslant\deg v$。由 (c) 可写 $u=tv+r$，其中 $\deg r<\deg v$ 或 $r=0$。此时 $Lu+Lv=Lr+Lv$。若 $r\ne0$，已给关系变成 $ar=(b-at)v$，两系数仍非零。于是可在 $(v,r)$ 上递归。当余式为零，$Lu+Lv$ 由当时的除式生成。故最终 $Lu+Lv=Ld$。因此 $d$ 是二者的公有右因式，而任一公有右因式也整除左理想 $Lu+Lv$ 中的每个元素，特别整除 $d$。

对交理想同样归纳。若 $r=0$，则 $Lu\cap Lv=Lu$。若 $r\ne0$，映射 $xr\mapsto xu$ 给出 $Lr\cap Lv$ 到 $Lu\cap Lv$ 的左 $L$-模同构。表示 $xr$ 或 $xu$ 的系数因无零因子性而唯一，且 $xr\in Lv$ 与 $xu\in Lv$ 等价。由归纳，较小的交理想由一个元素生成，其像生成原来的交，故 $Lu\cap Lv=Lm$。这给出所求的 $m,d$。

---
