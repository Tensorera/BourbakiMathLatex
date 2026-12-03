## 题面

设 $\mathbf{K}$ 是特征为 $p, n$ 一个不是 $p$ 的倍数的整数，且 $\mathbf{N}$ 为多项式 $\mathbf{X}^n - a$ （ $\mathbf{K}[\mathbf{X}]$ 的）的一个分裂域.

a) 证明群 $\operatorname{Gal}(\mathbf{N} / \mathbf{K})$ 同构于群 $\Gamma$ （由矩阵 $\left( \begin{array}{cc}x & y\\ 0 & 1 \end{array} \right)$ ，其中 $x\in (\mathbf{Z} / n\mathbf{Z})^*$ 且 $y\in \mathbf{Z} / n\mathbf{Z}$ ，所组成的）的一个子群。若 $n$ 是素数，群

Gal(N/K) 仅当 $\mathrm{R}_{n}(\mathrm{K})=\mathrm{K}$ 或者 a 是 K 中某个元素的 n 次幂时才是交换的。b) 如果 K=Q 且 n 是素数，证明若 a 不是某个有理数的 n 次幂，则 Gal(N/K) 同构于整个 $\Gamma$ .

c) 如果 $\mathbf{K} = \mathbf{Q}$ ，确定 $\operatorname{Gal}(\mathbf{N} / \mathbf{K})$ （当 $a$ 是一个无平方因子整数时）。

## 解答

**(a)** 若 $a=0$，分裂域为 $K$，结论直接成立。对 $a\ne0$，取 $\theta^n=a$ 和本原 $n$ 次单位根 $\zeta$，则 $N=K(\zeta,\theta)$。每个 $s\in\operatorname{Gal}(N/K)$ 唯一由

$$
s(\zeta)=\zeta^x,\qquad s(\theta)=\zeta^y\theta
$$

确定，其中 $x\in(\mathbf Z/n\mathbf Z)^\times$、$y\in\mathbf Z/n\mathbf Z$。复合的参数律为 $(x,y)(x',y')=(xx',y+xy')$，就是题给仿射矩阵的乘法，故得到单射。

设 $n$ 为素数，$L=K(\zeta)$。限制到 $L$ 的核为平移子群，阶为 $1$ 或 $n$。若核阶为 $n$ 且全群交换，则每个 $(x,y)$ 必中心化所有平移，而共轭作用把平移量乘以 $x$。于是 $x=1$ 对每个群元成立，故 $L=K$。若核平凡，则 $N=L$，$\theta\in L$。由 $N_{L/K}(\theta)^n=a^{[L:K]}$ 且 $[L:K]\mid n-1$，裴蜀等式表明 $a\in K^{\times n}$。反过来，若 $L=K$，全群是平移子群。若 $a\in K^n$，可从 $K$ 取一个根，故 $N=L$。两种情形都交换。

**(b)** 对 $K=\mathbf Q$，限制到 $L$ 的像为整个 $(\mathbf Z/n\mathbf Z)^\times$。若 $a$ 不是有理数的 $n$ 次幂，上述范数论证表明平移核非平凡，故阶为 $n$。群阶于是为 $n(n-1)$，等于 $\Gamma$ 的阶，故等于整个仿射群。

**(c)** 若 $a=1$，$N=\mathbf Q(\zeta_n)$；若 $a=-1$，$N=\mathbf Q(\zeta_{2n})$。相应群分别为模 $n$、模 $2n$ 的可逆剩余类群。若允许 $a=0$，分裂域为 $\mathbf Q$。以下设无平方因子整数 $|a|>1$，记 $L=\mathbf Q(\zeta_n)$。结论是：除非 $n$ 偶且 $\sqrt a\in L$，全群就是 $\Gamma$。在该例外情形，全群为指数二的子群

$$
\{(x,y)\in\Gamma : (-1)^y=\chi_a(x)\},
$$

其中 $\chi_a(x)$ 是 $\zeta_n\mapsto\zeta_n^x$ 在 $\sqrt a$ 上的符号。

为证断言，设平移核的阶为 $d$。它把 $\theta$ 分别乘以全体 $d$ 次单位根，所以 $\theta^d$ 属于 $L$，且是 $X^{n/d}-a$ 的一个根。证明 $X^m-a$ 在阿贝尔扩张中有根只可能于 $m\leqslant2$。该多项式对 $m>1$ 总由整除 $a$ 的任何素数作艾森斯坦判别，故不可约。若有根在阿贝尔扩张中，该根域在 $\mathbf Q$ 上正规。若 $a>0$ 或 $m$ 为奇数，它含有实根，实根本身的域也必须正规；当 $m>2$，多项式却有非实根，矛盾。若 $a<0$ 且 $m$ 偶，设一个根为 $z$，其正规根域含 $z\bar z=|a|^{2/m}$。同样的正实根论证应用于 $X^{m/2}-|a|$，给出 $m/2\leqslant2$。若 $m=4$，该根域必含 $i$（两个根之比）和 $\sqrt{|a|}$，故按次数等于 $\mathbf Q(i,\sqrt{|a|})$。固定 $i$ 而改变 $\sqrt{|a|}$ 符号的自同构会将 $z$ 送到 $\pm iz$，因为 $z^2=\pm i\sqrt{|a|}$。于是该自同构的平方把 $z$ 送到 $-z$，与双二次域中每个非平凡自同构为二阶矛盾。因此 $m=4$ 也不可能。

所以 $n/d=1$ 或 $2$。$\theta^{n/2}=\pm\sqrt a$ 在 $L$ 中的情形恰使 $n/d=2$。此时对 $\theta^{n/2}$ 的作用同时等于乘 $(-1)^y$ 和乘 $\chi_a(x)$。该条件定义至多含 $n\varphi(n)/2$ 个元素的子群，恰等于实际群阶，故给出全群。非例外时阶为 $n\varphi(n)$，因而是整个仿射群。

若要只用整数判定例外，设 $D=a$ 当 $a\equiv1\pmod4$，否则设 $D=4a$。则 $\sqrt a\in\mathbf Q(\zeta_n)$ 当且仅当 $|D|\mid n$。以下给出理由。对奇素数 $\ell$，模 $\ell^h$ 单位群的唯一非平凡二次特征来自模 $\ell$。令 $\chi$ 为模 $\ell$ 的二次特征，则高斯和 $G=\sum_{u\ne0}\chi(u)\zeta_\ell^u$ 满足 $\bar G=\chi(-1)G$ 和 $G\bar G=\ell$，后式把双和按两个非零指标的比值分组即可得到。因此对应的二次子域是 $\mathbf Q(\sqrt{(-1)^{(\ell-1)/2}\ell})$。模 $2^h$ 的单位群在 $h\leqslant1$ 时无二次特征，$h=2$ 时给出 $\mathbf Q(i)$，$h\geqslant3$ 时给出 $\mathbf Q(i),\mathbf Q(\sqrt2),\mathbf Q(\sqrt{-2})$，由 $\zeta_8+\zeta_8^{-1}=\sqrt2$ 及单位群结构可见。由中国剩余定理，所有二次特征都是这些分量的积，对应根的平方类也是相应各平方类的积。因此奇素因子必须整除 $n$。若 $a$ 奇且 $a\equiv3\pmod4$，还须乘 $-1$ 的平方类，需要 $4\mid n$；若 $a$ 偶，还须乘 $\pm2$ 的平方类，需要 $8\mid n$。这正是所述判别式条件。

---
