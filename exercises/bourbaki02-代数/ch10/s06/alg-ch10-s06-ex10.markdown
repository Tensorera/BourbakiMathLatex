## 题面

设 G 和 H 是两个群， $u: H \to G$ 一个同态，M 一个 $\mathbf{Z}^{(G)}$ -模。对于每一个 $q \geqslant 0$ ，我们从同态 $\alpha$ 和 $\beta$ （练习1中的）推导出同态

$$
u _ {q} ^ {\mathrm{M}}: \mathrm{H} _ {q} (\mathrm{H}, \mathrm{M}) \rightarrow \mathrm{H} _ {q} (\mathrm{G}, \mathrm{M}) \quad u _ {\mathrm{M}} ^ {q}: \mathrm{H} ^ {q} (\mathrm{G}, \mathrm{M}) \rightarrow \mathrm{H} ^ {q} (\mathrm{H}, \mathrm{M})
$$

当关于 M 没有歧义时，我们将其简记为 $u_q$ 和 $u^q$ 。

a) 对于 $f \in \mathbf{C}^q(\mathbf{G}, \mathbf{M})$ ，我们用 $f_u$ 表示 $\mathbf{C}^q(\mathbf{H}, \mathbf{M})$ 中满足 $f_u(h_1, \ldots, h_q) = f(u(h_1), \ldots, u(h_q))$ （对 $h_1, \ldots, h_q \in \mathbf{H}$ ）的元素。证明映射 $f \mapsto f_u$ 是从 $\mathbf{C}'(\mathbf{G}, \mathbf{M})$ 到 $\mathbf{C}'(\mathbf{H}, \mathbf{M})$ 的一个复形态射，它在同调上诱导出同态 $\bigoplus_{q} u^q$ 。类似地，定义一个从 $\mathbf{C}'(\mathbf{H}, \mathbf{M})$

到 C'(G, M) 中的态射，它诱导出（ $\oplus u_{q}$ ）。

b) 假设H = G，并取u为G的一个内自同构。证明同态 $u_{q}$ 和 $u^{q}$ 等于恒等映射（通过对q进行归纳论证）。

## 解答

**(a)** 把 $M$ 限制为 $H$-模，即 $h\cdot m=u(h)m$。在标准分解上，逐个将齐次顶点 $h_j$ 送到 $u(h_j)$；它与各删除面交换并提升平凡模恒等，正是第 1 题所用的比较映射。应用 Hom 得到题给 $f\mapsto f_u$。在非齐次链上，对应的映射为
$$
m[h_1|\cdots|h_q]\longmapsto m[u(h_1)|\cdots|u(h_q)].
$$
其中链的左系数约定可由 $m\cdot g=g^{-1}m$ 看作右系数得到。比较映射在同调上给出 $\bigoplus_q u^q$ 及 $\bigoplus_q u_q$。

**(b)** 设 $u(h)=aha^{-1}$。在 (a) 中的限制模与原来的模由 $m\mapsto a^{-1}m$ 识别。因而自作用在上链上为 $f(h_1,\ldots,h_q)\mapsto a^{-1}f(ah_1a^{-1},\ldots,ah_qa^{-1})$；在同调方向先将系数改为 $am$，再逐个对群参数施 $u$。在齐次坐标，上链的等变性将前式变成预合成右平移 $(h_j)\mapsto(h_j a^{-1})$。同样，若链用右系数书写，则
$$
am\otimes(ah_j a^{-1})_j=m\otimes(h_j a^{-1})_j .
$$
这个右平移在左标准分解上是提升 $1_{\mathbb Z}$ 的链映射，故与恒等同伦，两个诱导映射都是恒等。若系数模非平凡，固定同一个作用而只对群参数共轭一般不是链映射，系数识别是这两个自映射定义的一部分。

---
