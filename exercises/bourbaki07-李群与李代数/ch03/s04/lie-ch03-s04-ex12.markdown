## 题面

**第 12 题**

设 G 是有限维连通实或复李群, $\alpha$ 是 G 上 p 次左不变微分形式. $\alpha$ 同时右不变, 当且仅当 $d\alpha = 0$. (注意右不变性的条件可写成

$$
\wedge^ {p} (^ {t} \mathrm{Ad} (s)). \alpha (e) = \alpha (e)
$$

对所有 $s \in G$ 都成立, 因而等价于条件

$$
\sum_ {j = 1} ^ {f} \left\langle \alpha (e), u _ {1} \wedge \dots \wedge u _ {j - 1} \wedge [ u, u _ {j} ] \wedge u _ {j + 1} \wedge \dots \wedge u _ {p} \right\rangle = 0
$$

对 $u, u_1, \ldots, u_p$$\mathrm{L}(\mathrm{G})$ 中的所有  都成立. 特别地, $\mathbf{G}$ 上 1 次左右不变微分形式构成维数为

$$
\dim \mathrm{L} (\mathrm{G}) - \dim [ \mathrm{L} (\mathrm{G}), \mathrm{L} (\mathrm{G}) ].
$$

## 解答

在一般次数下，原文的充要断言不成立。正确的是左、右双不变必推出闭，而闭推出双不变在题末的一次情形成立，在一般次数下失败。

先证正向。设 $\iota(g)=g^{-1}$。反演把左平移变为右平移，故双不变的 $p$ 形式的拉回仍双不变，且在单位的值乘以 $(-1)^p$；左不变形式由单位处的值唯一决定。因此 $\iota^*\alpha=(-1)^p\alpha$。$d\alpha$ 也是双不变的，所以同理 $\iota^*d\alpha=(-1)^{p+1}d\alpha$。另一方面 $d$ 与拉回交换，给出 $\iota^*d\alpha=(-1)^p d\alpha$，比较知 $d\alpha=0$。

反例取连通的 $\mathrm{SL}(2,\mathbb R)$，在李代数中取 $H,E,F$，满足 $[H,E]=2E$、$[E,F]=H$。取左不变一次形式 $\eta$，其在单位上满足 $\eta(H)=1,\eta(E)=\eta(F)=0$。令 $\alpha=d\eta$，则 $\alpha$ 闭且左不变，且 $\alpha(E,F)=-1$。但将题给无穷小不变性条件应用到 $u=E,u_1=H,u_2=F$，得
$$
\alpha([E,H],F)+\alpha(H,[E,F])=2\ne0 .
$$
故 $\alpha$ 不右不变。

当 $p=1$ 时，$d\alpha(a,b)=-\alpha([a,b])$，而题给无穷小右不变条件正是 $\alpha([a,b])=0$。连通性使这一条件与全群的右不变性等价（指数邻域生成全群）。故双不变一次形式对应 $L(G)/[L(G),L(G)]$ 的对偶，维数为所列之差。

---
