## 题面

**第 7 题** ¶

a) 令 l 为整数 ≥ 1，且 n ∈ N。证明存在唯一的递减整数序列：$a_{l,l}(n) \geqslant a_{l,l-1}(n) \geqslant \cdots \geqslant a_{l,1}(n) \geqslant 0$，使得

$$
n = \sum_ {i = 1} ^ {l} \binom {a _ {l, i} (n) + i - 1} {i}.
$$

证明 $n \leqslant m$，当且仅当按照字典序，$(a_{l,l}(n), a_{l,l-1}(n), ..., a_{l,1}(n))$ 小于或等于 $(a_{l,l}(m), ..., a_{l,1}(m))$。

置

$$
\partial_ {l} (n) = \sum_ {i = 1} ^ {l} \binom {a _ {l, i} (n) + i} {i + 1},
$$

并且当 $l \geqslant 2$ 时，记 $\partial_l^*(n)$ 为最小整数 $p$，使得 $\partial_{l-1}(p) \geqslant n$。

求 $a_{l+1,i}(\partial_l(n)), a_{l-1,i}(\partial_l^*(n))$ 关于 $a_{l,i}(n)$ 的表达式。

**b)** 若映射 H:N → N 满足

$$
\left\{ \begin{array}{l l} \mathrm{H} (0) = 1, \\ \mathrm{H} (l + 1) \leqslant \partial_ {l} (\mathrm{H} (l)) & \text {for all} \quad l \geqslant 1. \end{array} \right.
$$

证明这等价于

$$
\left\{ \begin{array}{l} \mathrm{H} (0) = 1, \\ \partial_ {l} ^ {*} \mathrm{H} (l) \leqslant \mathrm{H} (l - 1) \quad \text {for all} \quad l \geqslant 2. \end{array} \right.
$$

令 H : N → N 为 Macaulay 函数。证明只可能有两种情形：α) 存在 r ∈ N，使得对所有 j ≥ r 都有 H(j) = 0。

β) 存在 $r \in \mathbf{N}$ 和一个有限的整数序列

$$
b _ {0} \geqslant b _ {1} \geqslant \dots \geqslant b _ {r} \geqslant 0
$$

使得对于所有 $j \geqslant r$，都有

$$
(*) \quad \mathrm{H} (j) = \sum_ {n = 0} ^ {r} \binom {b _ {n} - n + j} {b _ {n}}.
$$

证明 $r$ 和序列 $b_0 \geqslant b_1 \geqslant \cdots \geqslant b_r \geqslant 0$ 由函数 $H$ 唯一确定。置 $d(H) = 0$ 于情形 $\alpha$，置 $d(H) = b_0 + 1$ 于情形 $\beta$，于是 $d(H) - 1$ 是关于变量 $j$ 的多项式 (*) 的次数。令 $a(H) \frac{j^{d(H)-1}}{(d(H) - 1)!}$ 为多项式 (*) 的最高次项。证明 $a(H)$ 是整数 $> 0$。

证明：一个关于变量 $j$、系数属于 $\mathbf{Q}$ 的多项式，若在整数上取整数值且对足够大的 $j$ 严格为正，则不一定具有形式 (*)。

**c)** 令 H: N → N 为 Macaulay 函数。置

$$
\mathrm{S} _ {\mathrm{H}} (\mathrm{T}) = \sum_ {n = 0} ^ {\infty} \mathrm{H} (n) \mathrm{T} ^ {n},
$$

从而 $S_{H}(T) \in Z[[T]]$。证明 $S_{H}(T) \in Z[T]$，或者存在一个有限的整数序列

$$
c _ {0} \geqslant c _ {1} \geqslant \dots \geqslant c _ {r} > 0
$$

该序列由 H 唯一确定，并存在多项式 $P \in Z[T]$，使得

$$
(* *) \mathrm{S} _ {\mathrm{H}} (\mathrm{T}) = \sum_ {n = 0} ^ {r} \frac {\mathrm{T} ^ {n}}{(1 - \mathrm{T}) ^ {c _ {n}}} + \mathrm{P}.
$$

证明 $c_0 = d(\mathbf{H})$，且 $a(\mathbf{H})$ 是整数 $c_i$ 的个数，其中 $c_i = d(\mathbf{H})$。

有理分式 $\sum_{n=0}^{r}\frac{T^n}{(1-T)^{c_n}}$ 称为 $H$ 的渐近展开。令 $A_1, ..., A_d$ 为整数，满足 $A_d \neq 0$，使得有理分式

$$
\sum_ {n = 1} ^ {d} \frac {\mathrm{A} _ {n}}{(1 - \mathrm{T}) ^ {n}} - \mathrm{S} _ {\mathrm{H}} (\mathrm{T})
$$

是多项式。证明序列 $(\mathrm{A}_{n})_{1\leq n\leq d}$ 由 $H$ 的渐近展开唯一确定，并且唯一决定 H 的渐近展开。特别地，有 $d=d(\mathrm{H})$，$\mathrm{A}_{d}=a(\mathrm{H})$。更详细地考察 $d(\mathrm{H})=2$ 的情形。

**d)** 令 $\mathbf{H}:\mathbf{N}\to\mathbf{N}$ 为 Macaulay 函数。证明以下条件等价：

**(i)** $\partial_l^*\mathrm{H}(l) = \mathrm{H}(l - 1)$ 对每个 $l\geqslant 2$

**(ii)** H 是具有与 H 相同渐近展开的最小 Macaulay 函数。

这样的 Macaulay 函数称为极值的。令 $c_{0} \geqslant c_{1} \geqslant \cdots \geqslant c_{r} > 0$ 为整数序列。证明存在唯一一个渐近展开为 $\sum_{n=0}^{r} \frac{\mathrm{T}^{n}}{(1 - \mathrm{T})^{c_{n}}}$ 的极值 Macaulay 函数。证明若 H 是极值 Macaulay 函数，则 $\mathrm{H}(1) = d(\mathrm{H})$ 或 $\mathrm{H}(1) = d(\mathrm{H}) + 1$。由此推出对于每个 Macaulay 函数 H，都有 $\mathrm{H}(1) \geqslant d(\mathrm{H})$。

**e)** 令 H: N → N 为 Macaulay 函数。证明以下性质等价：

**(i)** 有 $\mathrm{S_H(T)} = \frac{1}{(1 - T)^{d(H)}}$

**(ii)** $\mathbf{H}(1) = d(\mathbf{H})$

**(iii)** $\partial_{l}\mathbf{H}(l) = \mathbf{H}(l + 1)$ 对每个 $l\geqslant 1$

特别地，任何满足 $\mathrm{H}(1)=d(\mathrm{H})$ 的函数都是极值的。

## 解答

**a)** 写 $s_i=a_{\ell,i}+i-1$，则 $0\le s_1<\cdots<s_\ell$。用组合进位法：令 $s_\ell$ 为满足 $\binom{s_\ell}{\ell}\le n$ 的最大整数；余数严格小于 $\binom{s_\ell}{\ell-1}$，由 Pascal 式可逐级选下一 $s_i<s_{i+1}$。若余数为零，剩余项依次取最小可能值。该过程给唯一性：固定最大的 $s_\ell$ 时，低位总和小于 $\binom{s_\ell}{\ell-1}$（由同样的二项式求和，最大低位是紧邻的 $\ell-1$ 个整数），故不同最高位块按字典序排列；各块内部归纳。因此数字序和整数序相同。

$\partial_\ell(n)$ 在 $\ell+1$ 位的数字，按从高到低，就是原数字后补一个 $0$。因此 $\partial_\ell$ 严格递增。对 $n$ 的 $\ell$ 位数字，先删最低位 $a_{\ell,1}$，以余下的 $\ell-1$ 位构成整数 $u$。若删去的是 $0$，$\partial_\ell^*(n)=u$；若删去的是正数，则为 $u+1$，因为 $\partial_{\ell-1}$ 的像恰是最低位 $0$ 的数字列。求 $u+1$ 的数字时，从低到高取第一处 $b_j<b_{j+1}$（最高位之上置 $+\infty$），将 $b_j$ 加一，较低位清零，较高位保持。这个操作给该弱增数字列在字典序中的紧邻后继，故确为加一。也得到
$$
\partial_\ell(n+1)-\partial_\ell(n)=a_{\ell,1}(n)+1,
$$
因为在两个相邻的 $\partial_\ell$ 之像之间，允许把同一高位串的末尾 $0$ 按次序换成 $1,\ldots,a_{\ell,1}(n)$。

**b)** 由最小反函数的定义，$\partial_{\ell-1}(p)\ge n$ 当且仅当 $p\ge\partial_\ell^*(n)$，两写法等价。对各 $\ell\ge1$，把 $H(\ell)$ 的数字按从高到低排列并在末端补无限个零。由 a) 及增长条件，这些序列按字典序不升。首位有上界 $H(1)$，所以对每个正数字，记录它的出现次数，从最大数字向小数字依次看。这些有限维非负整数元组按字典序不升，必稳定：先稳定首坐标，再稳定下一坐标，有限次即可。因此最终数字列为固定正数列 $c_0\ge\cdots\ge c_r>0$ 后接零，或者全零。全零给 $\alpha$；否则二项式展开给
$$
H(j)=\sum_{i=0}^r\binom{j-i+c_i-1}{c_i-1}
$$
对所有充分大的 $j$ 成立，即 $b_i=c_i-1$。题中「所有 $j\ge r$」不能按字面保留。例如取 $H(0)=1$、$H(j)=2$（$1\le j\le N$）、其后为 $1$；它满足增长条件，最终多项式为常数 $1$，其唯一表示有 $r=0$，但 $H(1)=2$。

唯一性由最终多项式比较：次数给 $b_0$，最高项乘 $b_0!$ 给初始相等的 $b_i$ 的个数；去掉这一段已知项，再逐次用较低次数确定其余各段。这也说明最高系数的整数 $a(H)$ 为首段长度且正。反例可以取最终严格为正的整数多项式 $2j$；若有该表示，前两项必须是 $(j+1)+j=2j+1$，余下项均最终非负，不可能。

**c)** 对 $c_i=b_i+1$，$T^i/(1-T)^{c_i}$ 的第 $j\ge i$ 项恰给 b) 中第 $i$ 个二项式。最终相等就是生成级数之差为多项式。全零稳定时 $S_H$ 本身为多项式。否则序列唯一性由 b)；$c_0=d(H)$，$a(H)$ 是首段 $c_i=c_0$ 的项数。把 $T^i=(1-(1-T))^i$ 展开，即得在 $T=1$ 处的有限主部 $\sum_{n=1}^d A_n/(1-T)^n$，系数都是整数，其唯一性是 Laurent 展开的唯一性。主部决定终端系数多项式，后者由 b) 再决定渐近展开。最高极阶是 $c_0$，最高系数为首段项数。若 $d=2$，设 $a$ 项等于 $2$，另有 $b$ 项等于 $1$，则 $A_2=a$、$A_1=b-\binom a2$，最终 $H(j)=a(j+1)+A_1$。所以可能的主部恰由 $a\ge1$、$A_1\ge-\binom a2$ 给出（存在性见 d)）。

**d)** 对给定 $c_i$，令 $H_*(j)$ 为对应纯渐近级数的全部系数。$H_*(0)=1$。证明每一步取最小反像。对 $\ell\ge2$，若 $r<\ell-1$，$H_*(\ell)=\partial_{\ell-1}(H_*(\ell-1))$，因为数字就是同一个正数前缀后补零。若 $r\ge\ell-1$，令 $u$ 的 $\ell-1$ 位数字为 $c_0,\ldots,c_{\ell-2}$（从高到低）。则
$$
H_*(\ell-1)=u+1,\qquad
H_*(\ell)=\partial_{\ell-1}(u)+c_{\ell-1}+\mathbf1_{\{r\ge\ell\}}.
$$
后面的增量严格为正并至多 $c_{\ell-2}+1$。用 a) 的相邻像间距公式，故 $\partial_\ell^*(H_*(\ell))=u+1$。零渐近展开时，令 $H_*=(1,0,0,\ldots)$，也满足所有这些等式。因此 $H_*$ 是 Macaulay 函数。若 $H$ 具有同一渐近展开，任意给定次数都可从一个双方相等的更高次数反向迭代不等式，得到 $H(j)\ge H_*(j)$。若各不等式取等，同样逐级得到 $H=H_*$。这证明两条件等价以及存在唯一性。非零展开的 $H_*(1)=c_0+\mathbf1_{\{r\ge1\}}$，零展开时为 $0$，给全部断言。

**e)** 若 iii) 成立，则从度数 $1$ 的唯一数字 $H(1)$ 出发，每步后补一个零，故 $H(j)=\binom{H(1)+j-1}{j}$（$H(1)=0$ 时正次全零），生成级数即 i)，且 $d(H)=H(1)$。i) 显然给 ii) 与 iii)。若 ii) 成立，任意正次的数字列至多是首位 $d(H)$ 后全零。若某时严格较小，则该次的首位已经小于 $d(H)$，此后首位不能增大，与最终数字列的首位相矛盾；$d(H)=0$ 的情形也由增长条件直接给全零尾。故 iii) 成立。极值性由 d)（使用严格递增的 $\partial_\ell$）即得。

---
