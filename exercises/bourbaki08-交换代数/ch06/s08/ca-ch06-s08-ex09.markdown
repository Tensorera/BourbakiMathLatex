## 题面

**第 9 题**

设 K 为域，L 为 K 的有限代数扩张，$v'$ 为 L 上的赋值，A' 为其环，v 为 $v'$ 到 K 的限制，$A = A' \cap K$ 为其环。

**(a)** 假设 A 是 Hensel 环（习题 6）；证明乘积  整除 $e(v'/v)f(v'/v)$，且商 $n = [\mathbf{L}:\mathbf{K}]$ 是 v 的剩余域 k 的特征指数的幂。（将其归结为 L 是 K 的 Galois 扩张的情形；使用习题 6 (e)、习题 7 以及第五章 §2 的定理 2 与命题 5。）$n / e(v'/v)f(v'/v)$$k$$v$ 是 v 的剩余域 k 的特征指数的幂。（将其归结为 L 是 K 的 Galois 扩张的情形；使用习题 6 (e)、习题 7 以及第五章 §2 的定理 2 与命题 5。）

**(b)** 进一步假设 n 不被 v 的剩余域 k 的特征指数整除，且 。证明：对于群 $n$$k$$v$$f(v' / v) = 1$ 中元素  的阶所等于的每个整数 m，都存在 $m$$\gamma$，使得 $\Gamma_{v'} / \Gamma_v$$x \in \mathbf{L}$ 的类等于 $v'(x) \mod \Gamma_v$，且 $\gamma$。$x^m \in \mathbf{K}$。

## 解答

**(a)** 记 $p$ 为剩余域特征指数；特征零时所有以下“$p$ 的幂”均为 $1$。先设 $L/K$ 有限 Galois。因 $K$ Hensel，赋值唯一延拓。设 $F=L^{G^T}$ 是惯性群的固定域，由第 8 题及惯性群定理，$[F:K]=f_s$ 为剩余域的可分次数，$e(F/K)=1$，且 $k_L/k_F$ 纯不可分，次数 $f_i$ 为 $p$ 的幂。

写 $H=\operatorname{Gal}(L/F)$、$D=\Gamma_L/\Gamma_F$。$H$ 在 $k_L$ 上作用平凡，故有同态
\[
H\longrightarrow\operatorname{Hom}(D,k_L^\times),\qquad
\sigma\longmapsto\left(v(x)\bmod\Gamma_F\longmapsto\overline{\sigma(x)/x}\right).
\]
值相同的两个代表之比为单位，且其剩余类被固定，故定义良好。核是 $p$-群：若其中存在素阶 $q\ne p$ 的非平凡 $\sigma$，取 $y=\sigma(x)-x\ne0$。因 $\sigma$ 在核中，$v(\sigma^j y-y)>v(y)$ 对每个 $j$ 成立；但 $\sum_{j=0}^{q-1}\sigma^j y=0$，而它同 $qy$ 相差更高值的元，矛盾。

这个配对在 $D$ 的素于 $p$ 部分也是非退化的。若 $0\ne d$ 的阶为素于 $p$ 的 $m$，取 $x$ 代表 $d$，并取 $a\in F$ 使 $v(a)=mv(x)$。单位 $x^m/a$ 的剩余类的某个 $p^r$ 次幂来自 $k_F^\times$，选择单位 $b\in F$ 提升它。于是 $x^{mp^r}/(a^{p^r}b)$ 在 $L$ 的剩余类为 $1$，Hensel 引理给出剩余类为 $1$ 的 $m$ 次根 $z$。$y=x^{p^r}/z$ 满足 $y^m\in F$ 且值类为 $p^r d\ne0$。若 $d$ 被所有角色消去，则每个 $\sigma(y)/y$ 是剩余类为 $1$ 的 $m$ 次单位根，故等于 $1$（同一 Hensel 单根的唯一性）。这迫使 $y\in F$，矛盾。

由于特征 $p$ 域没有非平凡 $p$ 幂阶单位根，像的阶至多为 $|D|$ 的素于 $p$ 部分；由非退化性将该部分嵌入像群的角色群，反向不等式也成立。故 $|H|$ 与 $e(L/F)=|D|$ 的素于 $p$ 部分相同。乘上 $[F:K]=f_s$ 并用 $f_i$ 为 $p$ 幂，得 $[L:K]/(ef)$ 为某个整数幂的 $p$；由 $ef\le[L:K]$，指数非负。

若 $L/K$ 可分，取有限 Galois 正规闭包 $N/K$，同时对 $N/K$ 和 $N/L$ 用已证结论。次数、$e$、$f$ 在塔中乘法，所以商之比是 $p$ 的幂，且仍由基本不等式非小于 $1$。一般情形再取 $L$ 中最大可分子扩张；其余为纯不可分扩张，次数、值群指数和剩余次数皆为 $p$ 幂（取元素的足够高 $p$ 次幂便落于基域），同样处理。

**(b)** 这里次数应理解为素于 $p$。设 $\gamma$ 的阶为 $m$，由 (a) 知 $m$ 整除 $e$ 且素于 $p$。取 $y\in L^\times$ 使 $v'(y)$ 代表 $\gamma$，选 $a\in K$ 使 $v(a)=m v'(y)$。因 $f=1$，可取 $b\in A^\times$ 使 $y^m/(ab)$ 的剩余类为 $1$。由 Hensel 引理有单位 $z$ 满足 $z^m=y^m/(ab)$。取 $x=y/z$，则值类保持且 $x^m=ab\in K$。

---
