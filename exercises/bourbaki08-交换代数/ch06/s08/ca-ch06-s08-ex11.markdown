## 题面

**第 11 题** ¶

设 K 为域，L 为 K 的有限 Galois 扩张，G 为其 Galois 群。令 v 为 L 上的赋值，其剩余域为 k、阶群为 Γ；假设 v 在 G 下不变，且 v| K 的限制与 v 具有相同的剩余域 k，于是 $G = G^{Z} = G^{T}$（习题 8 的记号）。

**(a)** 令 、$x \in \mathbf{L}^*$。证明 $\sigma \in \mathcal{G}$ 是 v 的单位，且它在 $x^{-1}\sigma(x)$ 中的像  只依赖于赋值 $v$$\varepsilon_{\sigma}(x)$ 以及 $k^*$$v(x)$ 模 $\sigma$ 的换位子群  的类，因而定义了一个 Z-双线性映射（也记作 $\mathcal{G}'$）$\mathcal{G}$$\varepsilon$，它在 $(\mathcal{G}/\mathcal{G}') \times \Gamma \to k^*$ 上等于 1。$(\mathcal{G}/\mathcal{G}') \times v(\mathbf{K}^*)$ 上等于 1。

**(b)** 对所有 ，令 $\sigma \in \mathcal{G}$ 为从 $\phi(\sigma)$ 到  的同态，它将  映到 $\Gamma / v(\mathbf{K}^*) \to k^*$$\varepsilon_{\sigma}(x)$（对所有 $v(x)$）；于是定义了同态$x \in \mathbf{L}^*$）；于是定义了同态

$$
\phi \colon \mathcal {G} \to \operatorname{Hom} _ {\mathbf {Z}} (\Gamma / v (\mathrm{K} ^ {*}), k ^ {*}).
$$

证明：若 p 是 k 的特征指数，则  的核  的阶是 p 的幂。（否则， 中存在 $p$$k$$\mathcal{N}$ 以及素数 $\phi$$p$$\sigma \neq e$，使得 $\mathcal{N}$$q \neq p$；对 L - K 中某个整元 x，写成 $\sigma^q = e$，其中 $x$$L - K$$\sigma(x) = x + y$，并计算 $v(y) > v(x)$ 得到矛盾。）推出 $\sigma^q(x)$ 是可解群。$\mathcal{G}$ 是可解群。

**(c)** 假设  与 p 互素；证明 $n = [\mathbf{L} : \mathbf{K}]$ 是双射，$p$$\phi$，并且若 $e(\mathbf{L} / \mathbf{K}) = n$ 是 $\nu$ 中元素的阶的最小公倍数，则 $lcm$$\mathcal{G}$ 含有 $k^*$ 次单位根。（使用 (b) 及第 1 节的引理 2。）$\nu$ 次单位根。（使用 (b) 及第 1 节的引理 2。）

## 解答

**(a)** 因 $v$ 对 $G$ 不变，$\sigma(x)/x$ 为单位。若 $v(x)=v(y)$，则 $x/y$ 为单位，而它的剩余类被所有 $\sigma$ 固定，故 $\overline{\sigma(x)/x}=\overline{\sigma(y)/y}$。乘法说明它对值群为同态；对 $\sigma\tau$，分解为
\[
\frac{\sigma\tau(x)}{x}=\sigma\!\left(\frac{\tau(x)}x\right)\frac{\sigma(x)}x
\]
并取剩余类，也得到乘法性。因值域 $k^\times$ 交换，对 $G$ 的同态经过交换化。对 $x\in K^\times$ 该值为 $1$，故配对消去 $v(K^\times)$。

**(b)** 若核含阶为素数 $q\ne p$ 的 $\sigma$，取 $x$ 不被 $\sigma$ 固定，并置 $y=\sigma(x)-x\ne0$。核的性质给出 $v(\sigma^j(y)-y)>v(y)$。另一方面 $\sum_{j=0}^{q-1}\sigma^j(y)=0$，而左边同 $qy$ 相差值严格大于 $v(y)$ 的元；$v(q)=0$，矛盾。由 Cauchy 定理，核为 $p$-群（特征零时为平凡群）。有限 $p$-群可解，商又交换，所以 $G$ 可解。

**(c)** 此时核平凡。若 $D=\Gamma/v(K^\times)$，则 $\#\operatorname{Hom}(D,k^\times)\le |D|$（在各循环直因子上取单位根），而基本不等式给 $|D|=e\le n$。于是
\[
n=|G|\le\#\operatorname{Hom}(D,k^\times)\le e\le n.
\]
故处处取等，$\phi$ 为同构。将 $D$ 分解为循环因子，等号表明各阶数相应的全部单位根都在 $k$ 中。因此也有阶为这些阶数最小公倍数的单位根（取每个素幂部分后相乘）。此最小公倍数是角色群、因而 $G$ 的指数 $\nu$，故 $k^\times$ 含全部 $\nu$ 次单位根。

---
