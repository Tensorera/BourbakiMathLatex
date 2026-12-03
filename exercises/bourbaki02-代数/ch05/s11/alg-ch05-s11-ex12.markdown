## 题面

设 K 是一个特征为 q 的域， $\Omega$ 为 K 的一个代数闭扩张，x 为 $\Omega$ 的一个元素，使得 $x \notin K$ ，且 M 为 $\Omega$ 的不包含 x 的子扩张所成集合的一个极大元（V，第 156 页，习题 9）；进一步假设 M 是完全域，使得 $\mathbf{M}(x)$ 是素数次数 p 的 M 的伽罗瓦扩张（同上）。

a) 证明：要么 $p = 2$ 且 $\Omega = M(i)$ ，要么对于每个整数 $r \geqslant 1$ ，存在唯一一个次数为 $p^r$ 的、关于 $M$ 的扩张；该扩张 $M_r$ 在 $M$ 上是循环的， $\Omega$ 是诸 $M_r$ 的并，且诸 $M_r$ 是 $M$ 的仅有的有限次扩张。（注意，如果一个 $p$ -群 $\Gamma$ 的阶为 $p^r$ ，且它只有一个阶为 $p^{r-1}$ 的子群，则它必然是循环的；可对 $r$ 作归纳论证，并利用 I，第 133 页，习题 10，以及 I，第 77 页，命题 11 的推论）。

b) 假设 $\Omega \neq \mathbf{M}(i)$ 且 $p \neq q$ 。证明 $\mathbf{M}$ 包含 $p$ 次单位根；于是我们有 $\mathbf{M}(x) = \mathbf{M}_1 = \mathbf{M}(\alpha)$ ，其中 $\alpha^p \in \mathbf{M}$ 。证明若 $\alpha$ 是一个 $p$ 次幂（ $\mathbf{M}_1$ 中某个元素的），则 $\mathbf{M}_1 = \mathbf{M}(\zeta)$ ，其中 $\zeta$ 是一个 $p^2$ 次单位根（若 $\alpha = \beta^p$ ，其中 $\beta \in \mathbf{M}_1$ ，考虑 $\beta$ 在 $\mathbf{M}[\mathbf{X}]$ 中的极小多项式）。

c) 在 $b$ ) 的假设下，证明若 $\alpha$ 不是一个 $p$ 次幂（ $\mathbf{M}_1$ 中某个元素的），则 $\mathbf{M}_r$ 是多项式 $\mathbf{X}^{p^{r-1}} - \alpha$ （ $\mathbf{M}_1[\mathbf{X}]$ 中的）的分裂域（利用 $b$ )).

$d)$ 在 $b$ ) 的假设下，证明若 $\alpha$ 是一个 $p$ 次幂（ $\mathbf{M}_1$ 中某个元素的），则存在 $\gamma \in \mathbf{M}_1$ 使得 $\gamma \notin \mathbf{M}$ 且 $\mathbf{M}_2$ 是 $\mathbf{X}^p - \gamma$ 的分裂域；证明 $\gamma$ 不是一个 $p$ 次幂（ $\mathbf{M}_2$ 中某个元素的），并由此推出 $\mathbf{M}_r$ 是多项式 $\mathbf{X}^{p^{r-1}} - \gamma$ （ $\mathbf{M}_1[\mathbf{X}]$ 中的）的分裂域。

## 解答

**a)** 极大性保证 $\Omega$ 内每个严格大于 $M$ 的中间域都包含 $M_1=M(x)$。若 $t$ 在 $M$ 上超越，$M(t)$ 中在 $M$ 上代数的元素全在 $M$ 中，因为任意非常值的有理函数 $u(t)$ 都使 $t$ 在 $M(u(t))$ 上代数。于是 $M(t)$ 不能包含 $x$，所以 $\Omega/M$ 是代数扩张。任取有限伽罗瓦子扩张 $L/M$（$L\ne M$）。其群的每个真子群均包含于 $\operatorname{Gal}(L/M_1)$。此指数为 $p$ 的子群之外的任何元素因而生成全群。循环群若有唯一极大子群，其阶为素数幂，所以 $[L:M]=p^r$。$M$ 完全，故任一有限扩张包含于其有限伽罗瓦正规闭包，并因此也是循环扩张。若有两个同次数的扩张，放入它们的复合中，循环群在给定指数仅有一个子群，二者相同。若指数有界，则 $\Omega/M$ 有限，由习题 11 得 $p=2$ 且 $\Omega=M(i)$。若无界，则在循环扩张中取子域即可得到每一 $p^r$，并且这些子域之并等于 $\Omega$。

**b)** 伴随 $p$ 次单位根的扩张次数既整除 $p-1$ 又是 $p$ 的幂，故单位根在 $M$ 中。Kummer 理论给出 $M_1=M(\alpha)$，其中 $\alpha^p\in M$。若 $\alpha=\beta^p$，并取生成元 $\sigma$ 使 $\sigma\alpha=\zeta_p\alpha$，则 $\zeta=\sigma\beta/\beta$ 满足 $\zeta^p=\zeta_p$，故为本原 $p^2$ 次单位根。它不能属于 $M$，因为 $N_{M_1/M}(\sigma\beta/\beta)=1$，而若 $\zeta\in M$ 则其范数为 $\zeta^p=\zeta_p\ne1$。因此 $M(\zeta)=M_1$。

**c)** 对 $r>1$，习题 5 说明 $X^{p^{r-1}}-\alpha$ 在 $M_1$ 上不可约。判别法中唯一需额外检查的是 $p=2$ 且 $r\ge3$ 时的 $-4$ 倍四次幂。此时 $i$ 属于 $M$ 或其唯一二次扩张 $M_1$，所以这些元素在 $M_1$ 中本身已经是平方。任取一根，它生成 $M_1$ 上次数为 $p^{r-1}$ 的扩张，即 $M_r$。由于 $M_r/M$ 正规，该扩张已含全部根。$r=1$ 时分裂域就是 $M_1$。

**d)** 题面所说“$\gamma$ 不是 $\mathbf M_2$ 中元素的 $p$ 次幂”与 $\mathbf M_2$ 是 $X^p-\gamma$ 的分裂域矛盾，此处应为“$\mathbf M_1$ 中”。由 Kummer 理论取 $u\in M_1^\times$ 使 $M_2=M_1(\sqrt[p]{u})$，其中 $u\notin M_1^p$。若 $u\in M$，换成 $\gamma=u(1+\alpha)^p$。确有 $(1+\alpha)^p\notin M$，否则 $\sigma(1+\alpha)/(1+\alpha)$ 属于 $\mu_p\subset M$，而 $1+\zeta_p\alpha$ 与 $1+\alpha$ 由 $1,\alpha$ 的线性无关性不可能成 $M$-比例。若 $u\notin M$，取 $\gamma=u$ 即可。两种情况下 $\gamma\notin M$、$\gamma\notin M_1^p$，且给出同一分裂域。对 $\gamma$ 应用 c) 的二项式判别论证，即得所有 $M_r$。

---
