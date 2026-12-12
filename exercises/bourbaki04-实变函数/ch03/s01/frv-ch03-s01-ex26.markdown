## 题面

\* a) 设 $\mathrm{F} \subset \mathrm{M}(\Delta)$ 是一个微分域，$\mathbf{K}$ 是 $\mathbf{F}$ 的一个有限伽罗瓦扩张，且是某个 $\mathrm{M}(\Delta_1)$ 的子域。设 $t$ 是 $\mathbf{F}$ 中某个函数的原函数或原函数的指数式；试证：若 $t$ 在 $\mathbf{F}$ 上超越，则不存在函数 $u \in \mathbf{K}$ 使得 $t' = u'$ 。（分别考虑 $t' = a \in \mathbf{F}$ 与 $t' = bt$ （ $b \in \mathbf{F}$ ）两种情形；考虑变换 $\sigma.u$ （ $u$ 在 $\mathbf{K}$ 于 $\mathbf{F}$ 上的伽罗瓦群作用下）及其导数 $\sigma.u'$ ，由此得出矛盾；在第一种情形，证明将有 $t' = c'$ （对某个 $c \in \mathbf{F}$ ）；在第二种情形，令 $\mathrm{N} = [\mathrm{K}: \mathrm{F}]$ ，将有 $(t^{N}/c)' = 0$ （对某个 $c \in \mathrm{F}$ ）。）

b) 设 t 在 F 上超越且 $t' = bt$ （ $b \in F$ ）；试证：K 中不存在任何 $c \neq 0$ 使得 $(ct^{m})' = 0$ （同样的方法）。*

## 解答

题面需对常数作出约定。若 $F$ 不包含所有复常数，按题面原样，取 $F=K=\mathbb Q(z)$、$t=z+\pi$，就有 $t$ 在 $F$ 上超越而 $t'=z'$。指数情形取 $t=\pi$（常函数，有 $t'=0t$）也能反驳原断言。以下采用下一题中的条件 $\mathbb C\subset F$。b) 中还应要求 $m$ 是非零整数，否则 $c=1,m=0$ 即反例。

a) 设 $t'=a\in F$ 且 $t'=u'$，$u\in K$。记 $N=[K:F]$。由自同构与微分交换，$c=\operatorname{Tr}_{K/F}(u)/N$ 满足 $c'=a$。于是 $t-c$ 是复常数，故 $t\in F$，矛盾。

若 $t'=bt$，则 $b\ne0$，否则 $t$ 为常数。假如 $t'=u'$，直接得到 $t=u'/b\in K$，违反超越性。也可证明在下一题所用的更强断言，即不存在 $u\in K^*$ 使 $t'/t=u'/u$。若有，令 $c=\operatorname{Nm}_{K/F}(u)$；对各共轭对数求导并相加，有 $c'/c=Nb$，于是 $(t^N/c)'=0$。该商为非零复常数，仍与超越性矛盾。

b) 若非零整数 $m$ 满足 $(ct^m)'=0$，则 $c'/c=-mb$。取范数 $d=\operatorname{Nm}_{K/F}(c)$，得 $d'/d=-Nmb$，从而 $dt^{Nm}$ 是非零复常数。即使 $Nm<0$，取倒数也给出 $t$ 在 $F$ 上的代数方程，矛盾。

---
