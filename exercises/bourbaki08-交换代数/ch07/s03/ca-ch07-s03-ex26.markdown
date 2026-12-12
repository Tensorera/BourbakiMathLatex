## 题面

**第 26 题**

设 A 是一个因子分解整环，K 是其分式域。要$i$使$1 \leqslant i \leqslant r$ B {=}$_{1}$ …[$_{n}${}X  , , X  $\sum_{i=1}^{r} \text{Bf}_i$] 中的元素 （）满足理想  等于 B，必要且充分$v_{i}$条$1 \leqslant i \leqslant r$件是$\mathbf{K}[\mathbf{X}_1, \ldots, \mathbf{X}_n]$存在  $\sum_{i=1}^{r} v_i f_i = 1$中的多项式 （），使得 ，并且满足以下附加条$v_i = w_i / d$件：若$d \in \mathbf{A}$写 ，其中 $w_i$，多项式$\mathbf{A}[\mathbf{X}_1, \ldots, \mathbf{X}_n]$  属于 ，且所有  的系数集合的最$w_i$大$1 \leqslant i \leqslant r$公因子（）等于 1，则对于 A 的$p$每个整除 $d$d 的极端元 p， 在环  中$f_i$的类所生成$(\mathrm{A} / \mathrm{A}p)[\mathrm{X}_1, \ldots, \mathrm{X}_n]$的理想就是整个环。

## 解答

若 $(f_1,\ldots,f_r)=B$，选取 $v_i\in B$ 使 $\sum v_if_i=1$，可用 $d=1$ 作为公分母。全部 $v_i$ 的系数若有一个非单位公因子，则它还整除上式左边的每个系数，因而整除 $1$，矛盾。

反过来，记 $I=(f_1,\ldots,f_r)$。将题给恒等式清分母，得 $d=\sum_i w_i f_i\in I$。若 $I$ 为真理想，取包含它的极大理想 $\mathfrak m$，则 $d\in\mathfrak m$。若 $d$ 是单位已矛盾，否则由唯一分解和 $\mathfrak m$ 的素性，存在整除 $d$ 的不可约元 $p\in\mathfrak m$。题设要求 $f_i$ 的像在 $B/(p)$ 中生成单位理想，即 $I+pB=B$，与 $I+pB\subseteq\mathfrak m$ 矛盾。故 $I=B$。

---
