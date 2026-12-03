## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

假设群 G 是单模的。记 $\widehat{G}_{d} \subset \widehat{G}$ 为 G 的不可约酉平方可积表示的等价类集。对于 $\pi \in \widehat{G}_{d}$，记 $p_{\pi}$ 为 $L^{2}(G)$ 上的正交投影，其像是 G 的右正则表示的 $\pi$-同型分量。

$a)$ 令 $f \in \mathcal{L}^2(\mathrm{G})$ 且 $\pi \in \widehat{\mathrm{G}}_d$。记 E 为 $\pi$ 的表示空间。映射 $g \mapsto f(g)\pi(g)$ 属于 $\mathrm{L}^1(\mathrm{G};\mathcal{L}(\mathrm{E}))$；自同态

$$
v = \int_ {\mathrm{G}} f (g) \pi (g) d \mu (g)
$$

是希尔伯特–施密特自同态，记为 $v = \pi(f)$。

**b)** 令 $f \in \mathcal{L}^2(\mathrm{G})$。有 $\| \pi(\overline{f}) \|_2 = \| p_\pi(f) \|$。

**c)** 令 $L_{d}^{2}(G)$ 为 $L^{2}(G)$ 的闭子空间，它由 $\pi$-同型分量生成，这些分量属于 $L^{2}(G)$，且 $\pi \in \widehat{G}_{d}$。它是各正交投影 $p_{\pi}$ 的像（对 $\pi \in \widehat{G}_{d}$）的希尔伯特直和。对于每个 $f \in L_{d}^{2}(G)$，有

$$
\| f \| ^ {2} = \sum_ {\pi \in \widehat {\mathrm{G}} _ {d}} c (\pi) \| \pi (f) \| _ {2} ^ {2}
$$

其中 $c(\pi)$ 是 $\pi$ 相对于 $\{e\}$ 的形式次数。

## 解答

固定不可约平方可积表示 $\pi$，写 $c=c(\pi)$，采用 $\langle x,y\rangle$ 对第二变量线性的约定。其系数记作 $c_{x,y}(g)=\langle x,\pi(g)y\rangle$。由正文正交关系，若 $(e_i)$ 为标准正交基，则 $\bigl(\sqrt c\,c_{e_i,e_j}\bigr)_{i,j}$ 是一族正交归一函数。

**(a)** 题面的强 $L^1$ 断言一般不成立，因为 $\|f(g)\pi(g)\|=|f(g)|$，而 $L^2(G)$ 未必包含于 $L^1(G)$。可用矩阵系数积分精确定义所需算子：
$$
\langle x,\pi(f)y\rangle
=\int_G f(g)c_{x,y}(g)\,d\mu(g).
$$
Cauchy–Schwarz 与 $\|c_{x,y}\|_2=c^{-1/2}\|x\|\|y\|$ 使其成为有界半双线性形式，故唯一给出有界算子。这与 $f\in L^1\cap L^2$ 时通常的强向量积分一致。对基向量求和，由 Bessel 不等式得
$$
c\sum_{i,j}|\langle e_i,\pi(f)e_j\rangle|^2
=\sum_{i,j}|\langle \sqrt c\,c_{e_i,e_j},\overline f\rangle_{L^2}|^2
\le\|f\|_2^2.
$$
从而 $\pi(f)$ 是 Hilbert–Schmidt 算子。

**(b)** 这些系数的闭线性张成正是右正则的 $\pi$-同型分量。一方向，固定 $x$ 并变动 $y$，$y\mapsto c_{x,y}$ 交织 $\pi$ 与右平移，且由正交关系是等距映射的非零倍。反过来，对任意交织等距嵌入 $J:E\to L^2(G)$，令 $L_\phi$ 为与 $\phi\in\mathcal K(G)$ 作左卷积。它与右平移交换，并把 $L^2$ 送到具有连续代表的函数（将 $(L_\phi h)(g)$ 写成 $h$ 与 $x\mapsto\overline{\phi(gx^{-1})}$ 的配对；该核关于 $g$ 在 $L^2$ 中连续）。在单位元取值给出 $y\mapsto (L_\phi Jy)(1)$ 的有界线性形式，因此对某个 $x_0\in E$ 有 $(L_\phi Jy)(g)=c_{x_0,y}(g)$。令 $\phi$ 遍历左近似恒等核，$L_\phi Jy\to Jy$ 于 $L^2$，所以该表示副本已在系数闭张成中。

因此在 (a) 对 $\overline f$ 用正交投影的 Parseval 恒等式，得
$$
\|p_\pi(f)\|_2^2=c(\pi)\|\pi(\overline f)\|_{\rm HS}^2 .
$$
题面省略了 $\sqrt{c(\pi)}$。例如对紧群取 Haar 总质量 $m\ne1$，当 $\pi$ 平凡且 $f=1$ 时，两边未经此修正的范数分别为 $m$ 与 $\sqrt m$。

**(c)** 不同不可约类的右同型分量正交，所以它们的闭张成为希尔伯特直和。复共轭把 $\pi$ 的系数空间送到共轭表示的系数空间，故保持 $L_d^2(G)$，并保持 $L^2$ 范数。在 $\overline f$ 上应用 (b) 并对各投影求和，得到
$$
\|f\|_2^2=\sum_{\pi\in\widehat G_d}c(\pi)\|\pi(f)\|_{\rm HS}^2.
$$
任意指标集上的求和按有限部分和的上确界理解。

---
