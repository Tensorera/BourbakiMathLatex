## 题面

¶ 设 G 为有限群，p 为素数。元素 $s \in G$ 称为 p-幂单（相应地，p-正则），如果其阶为 p 的幂（相应地，不被 p 整除）。

(a) 设 $x \in G$。证明存在唯一的有序对 $(u, t)$（由 $G$ 的元素组成），满足以下条件：$u$ 是 $p$-幂单的，$t$ 是 $p$-正则的，$x = ut = tu$。（首先考虑 $G$ 是由 $x$ 生成的循环群的情形。）

(b) 设 P 为 G 的西罗 p-子群，C 为其中心化子，E 为 G 的 p-正则元素所成的集合。证明

$$
\operatorname{Card} (\mathbf {E}) \equiv \operatorname{Card} (\mathbf {E} \cap \mathbf {C}) \pmod {p}.
$$

由此推出 $\operatorname{Card}(\mathbf{E}) \not\equiv 0 (\bmod p)$。（通过对 $\operatorname{Card}(\mathbf{G})$ 进行归纳论证，并将其归结为 $\mathbf{C} = \mathbf{G}$ 的情形；然后利用 $(a)$ 证明 $\operatorname{Card}(\mathbf{E}) = (\mathbf{G}:\mathbf{P}).$）

## 解答

**(a)** 写 $\operatorname{ord}(x)=p^am$，其中 $\gcd(p,m)=1$。用中国剩余定理选 $i,j$，使 $i\equiv1\pmod{p^a}$、$i\equiv0\pmod m$，而 $j\equiv0\pmod{p^a}$、$j\equiv1\pmod m$。则 $u=x^i$ 为 $p$-幂单元素，$t=x^j$ 为 $p$-正则元素，且 $ut=tu=x$。若已给任何这样的交换分解 $x=u't'$，因为 $u',t'$ 的阶互素，$\operatorname{ord}(u't')$ 恰为两阶之积。事实上，若 $(u't')^k=e$，则 $(u')^k=(t')^{-k}$ 落在两个阶互素的循环群之交，只能为单位元。所以两阶分别为 $p^a,m$。由选取的 $i,j$ 立即有 $x^i=u'$、$x^j=t'$，故分解唯一。

**(b)** $P$ 通过共轭作用在 $E$ 上。长度大于 $1$ 的轨道都是 $p$ 的倍数，固定点集为 $E\cap C$，所以 $|E|\equiv|E\cap C|\pmod p$。用归纳进一步证明这个余数非零。若 $C<G$，它的 $p$-正则元素正是 $E\cap C$，可对 $C$ 应用归纳。若 $C=G$，则 $P$ 在中心内，因而为唯一的西罗 $p$-子群。所有 $p$-幂单元素都在 $P$。依 (a)，每个 $x\in G$ 唯一写为 $ut$，其中 $u\in P,t\in E$，且这样的任意一对都交换。于是 $|E|=|G|/|P|$，不被 $p$ 整除。这也涵盖 $p\nmid |G|$ 时 $P=\{e\}$ 的情形。

---
