## 题面

**第 2 题** ¶

设 K 为域，v 为 K 上的赋值，L 为 K 的扩张， 为 L 上延拓 v 的赋值；若 $v'$，则称 L（相对于 ）为立即扩张。K 的完备化 $v'$ 是 K 的立即扩张。$e(v'/v) = f(v'/v) = 1$$\hat{K}$ 是 K 的立即扩张。

**(a)** $\mathbf{L}$ 是 $\mathbf{K}$ 的立即扩张的充要条件是：对所有 $x \in \mathbf{L} - \mathbf{K}$，存在 $y \in \mathbf{K}$，使得 $v'(x - y) > v'(x)$。

**(b)** 对每个域 K，证明存在 K 的最大立即扩张 L，即不允许存在不同于自身的立即扩张（使用 § 3，习题 3 (b)）。

**(c)** 证明若 K 关于由 v 定义的拓扑线性紧，则它除自身外不允许有立即扩张（使用 (a)，并注意在 (a) 的记号中， 时的  所成集合在 $v'(x - y)$ 的取值群中没有最大元）。$y \in K$$v'$ 的取值群中没有最大元）。

**(d)** 假设 $\mathbf{K}$ 不是线性紧的；令 $\mathbf{B}$ 为 $v$ 的阶群的一个良序子集，$(a_{\beta})_{\beta \in \mathbb{B}}$ 为 $\mathbf{K}$ 的一个元素族，满足当 $\lambda < \mu < \nu$ 时，

$$
v (a _ {\lambda} - a _ {\mu}) <   v (a _ {\mu} - a _ {v}),
$$

但不存在 ，使得对满足 $x \in \mathbf{K}$ 的每个指标有序对 ，都有 。对 $v(x - a_{\lambda}) = v(a_{\lambda} - a_{\mu})$ 的每个扩张  以及 v 到  的每个延拓 $(\lambda, \mu)$$\lambda < \mu$$\mathbf{E}$，令 $\mathbf{K}$$w$ 表示由满足 $v$$\mathbf{E}$$\mathrm{D}_{\mathbf{E}}(\lambda)$ 且 $z \in \mathbf{E}$ 的 z 所成的集合，其中 $v(z - a_{\lambda}) \geqslant \gamma_{\lambda}$ 是当 $\gamma_{\lambda}$ 时  的共同值；因此假设为 $v(a_{\lambda} - a_{\mu})$（§ 5，习题 5 (a)）。令 $\lambda < \mu$$\bigcap_{\beta \in \mathbf{B}} \mathrm{D}_{\mathbf{K}}(\beta) = \varnothing$ 为 $\Omega$ 的代数闭包，令 $\mathbf{K}$ 为 v 到 $v_0$ 的延拓；证明：若 $v$$\Omega$ 是 $\mathbf{P}$ 中的多项式，则存在 $\mathbf{K}[\mathbf{X}]$ 使得对所有 $\lambda \in \mathbf{B}$ 有  的充要条件是 $v(\mathrm{P}(a_{\mu})) = v(\mathrm{P}(a_{\lambda}))$ 在 $\lambda \leqslant \mu$$\mathbf{P}$ 中没有零点属于 $\Omega$。若 $\bigcap_{\beta \in \mathbf{B}} \mathrm{D}_{\Omega}(\beta)$ 具有此性质，且 $\mathbf{P}$、w 的含义同上，证明对所有 $\mathbf{E}$，当  足够大时，有 $w$$z \in \bigcap_{\beta \in \mathbf{B}} \mathrm{D}_{\mathbf{E}}(\beta), w(\mathrm{P}(z) - \mathrm{P}(a_{\mu})) > w(\mathrm{P}(z)) = v(\mathrm{P}(a_{\mu}))$$\mu$（将  分解为 $\mathrm{P}(\mathbf{X})$ 中的因子）。推出下列情形之一：$\Omega[\mathbf{X}]$ 中的因子）。推出下列情形之一：

**(1)** 或者 $\bigcap_{\beta \in B} D_{\Omega}(\beta) \neq \varnothing$，并且若 $\theta$ 是该交集中的元素且其在 $K$ 上的次数尽可能小，则 $K(\theta)$ 是不同于 $K$ 的 $K$ 的立即扩张。

**(2)** 或者 ；则 K(X) 上存在延拓 v 的赋值 $\bigcap_{\beta \in B} D_{\Omega}(\beta) = \varnothing$，使得当 $v'$ 足够大时 ，并且带有 $v$$v(P(X)) = v(P(a_\mu))$ 的 K(X) 是 K 的立即扩张（使用 (a) 中的判据）。$\mu$$v'$ 的 K(X) 是 K 的立即扩张（使用 (a) 中的判据）。

**(e)** 由 (c) 和 (d) 推出 K 为线性紧的充要条件是 K 除自身外没有立即扩张。

## 解答

**(a)** 若 $L/K$ 立即，对 $x\ne0$ 先取 $t\in K$ 同值，再取 $u\in K$ 的单位，提升 $x/t$ 的剩余类。$y=tu$ 即满足 $w(x-y)>w(x)$。反之，这个不等式给出 $w(y)=w(x)$，故值群没有增加；对单位它还给出同一个剩余类，故剩余域没有增加。完备化中这两条判据由稠密性直接成立。

**(b)** 立即扩张的值群和剩余域固定为 $\Gamma,k$，由 §3 第 3 题 (b)，其基数一律不超过固定基数 $\kappa=|S(\Gamma,k)|$。取一个含 $K$ 且大小严格大于 $\kappa$ 的集合，把所有这类扩张重命名到它的子集上，按保持 $K$ 的带赋值结构的包含关系排序。链之并仍为立即扩张，故有极大元。若该极大元还有立即真扩张，它的基数仍不超过 $\kappa$，因而可固定已有元素将新增元素重命名到剩余位置，违背极大性。

**(c)** 若 $x\in L\setminus K$，集合 $\Lambda=\{w(x-a):a\in K\}$ 没有最大元：对 $x-a\notin K$ 用 (a) 即可严格提高逼近值。$K$ 中的闭球
\[
a+\{y\in K:v(y)\ge w(x-a)\}\qquad(a\in K)
\]
成链且有有限交性质。线性紧性产生交点 $b\in K$，那么 $w(x-b)$ 不小于 $\Lambda$ 的每一元，矛盾。

**(d)** 这里 $D_E(\lambda)$ 用延拓赋值 $w$ 定义，并且多项式判据对非零 $P$ 而言。无伪极限的族没有末项（末项本身会给出伪极限），$\gamma_\lambda$ 严格递增。某个 $\alpha$ 若不属于球的总交，则存在 $\lambda$ 使 $v_0(\alpha-a_\lambda)<\gamma_\lambda$，此后 $v_0(\alpha-a_\mu)$ 恒等于这个较小值。若属于总交，则对每个 $\lambda$ 用一个 $\mu>\lambda$ 可知 $v_0(\alpha-a_\lambda)=\gamma_\lambda$。将 $P$ 在 $\Omega$ 中分成一次因子（计重数），可见充分靠后的 $\mu$ 上，$v(P(a_\mu))$ 等于一个常量加上 $m\gamma_\mu$，其中 $m$ 是落在球总交中的根数。因此最终稳定恰等价于 $m=0$。零多项式的值恒为 $+\infty$，不能纳入该等价及下面的严格不等式。

若 $P$ 的值最终稳定，在任意包含 $E$ 和 $P$ 的分裂域的带赋值代数扩张中，上一判据照样适用（稳定性是关于 $K$ 的内部条件）。对每个根 $\alpha$，若 $z$ 属于球总交，则充分靠后的 $\mu$ 有
\[
w(z-a_\mu)=\gamma_\mu>w(a_\mu-\alpha)=w(z-\alpha).
\]
因此 $(a_\mu-\alpha)/(z-\alpha)$ 的剩余类为 $1$；对所有因子相乘，得到 $P(a_\mu)/P(z)$ 的剩余类为 $1$，即所求的值相等与差值严格增大。

若 $\Omega$ 的球总交非空，取其中次数最小的 $\theta$，次数为 $d$。任一非零 $P$ 若 $\deg P<d$，它的任何根都不能在这个交中，所以有上述逼近。每个 $K(\theta)$ 元素都可由次数小于 $d$ 的 $P(\theta)$ 表示，因此 (a) 说明这是立即扩张；因原来的球在 $K$ 中无交，它是真扩张。

若 $\Omega$ 的球总交为空，定义 $v'(P(X))$ 为 $v(P(a_\mu))$ 的最终稳定值，且 $v'(0)=+\infty$。有限多个多项式可同时选足够大的 $\mu$，由原赋值得到乘法性及超度量不等式，故能延拓到 $K(X)$。有 $v'(X-a_\lambda)=\gamma_\lambda$，于是 $X$ 在球总交中，且 $P(a_\mu)/P(X)$ 对非零 $P$ 最终具有剩余类 $1$。取两个多项式之商也具有同一逼近性质，所以 (a) 给出 $K(X)/K$ 为立即真扩张。

**(e)** 由 (c) 得必要性；若不线性紧，§5 第 5 题给出 (d) 的伪收敛族，(d) 又构造一个立即真扩张，得逆向。

---
