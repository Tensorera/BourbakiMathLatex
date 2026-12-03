## 题面

¶ 设 A 是一个交换环，E 是一个 A-模。A-模 $E_{n}$ 由下式归纳地定义：

$$
\mathbf {E} _ {1} = \mathbf {E}, \quad \mathbf {E} _ {n} = \bigoplus_ {p + q = n} \left(\mathbf {E} _ {p} \otimes_ {\mathbf {A}} \mathbf {E} _ {q}\right) \quad \text { for } n \geqslant 2.
$$

我们记 $\mathbf{ME} = \bigoplus_{n=1}^{\infty} \mathbf{E}_n$ ，并在 ME 上按下述规则定义一个 A-代数结构：对 $x_p \in \mathbf{E}_p$ 和 $x_q \in \mathbf{E}_q$ ， $x_p x_q = x_p \otimes x_q \in \mathbf{E}_{p+q}$ 。

(a) 证明：对每个 A-代数 B 和每个 A-线性映射 $f: \mathbf{E} \to \mathbf{B}$ ，存在唯一的代数的 A-同态 $\mathbf{ME} \to \mathbf{B}$ 延拓 $f$ 。ME 称为 A-模 E 的自由代数。

(b) 整数 $a(n)$ 由下列公式对 $n$ 归纳地定义

$$
a (1), \quad a (n) = \sum_ {p + q = n} a (p) a (q) \quad \text { if } n \geqslant 2.
$$

证明 $E_{n}$ 同构于 $a(n)$ 个同构于 $E^{\otimes n}$ 的模的直和。

(c) 设 $f(\mathbf{T})$ 是形式幂级数 $\sum_{n=1}^{\infty} a(n)\mathbf{T}^n$ 。证明

$$
f (\mathbf {T}) = \mathbf {T} + (f (\mathbf {T})) ^ {2}.
$$

\*由此推出公式

$$
f (\mathrm{T}) = \frac {1 - \sqrt {1 - 4 \mathrm{T}}}{2} \quad \text { and } \quad a (n) = 2 ^ {n - 1} \frac {1 . 3 . 5 \dots (2 n - 1)}{n !}. *
$$

(d) 若 I 是任意集合且 $E = A^{(I)}$ ，证明 $\operatorname{Lib}_{\mathbf{A}}(\mathbf{I})$ 可与 ME 等同。存在典范同态 $\mathbf{M}(\mathbf{I}) \xrightarrow{w} \mathbf{N}^{(\mathbf{I})} \xrightarrow{l} \mathbf{N}$ ，其复合是 $\mathbf{M}(\mathbf{I})$ 中的长度； $\omega(m)$ 称为 $m \in \mathbf{M}(\mathbf{I})$ 的多重次数；映射 $\omega$ 在 $\operatorname{Lib}_{\mathbf{A}}(\mathbf{I})$ 上定义了一个类型为 $N^{(I)}$ 的分次。证明在此分次下，集合 $(\operatorname{Lib}_{\mathbf{A}}(\mathbf{I}))_{\alpha}$ （由多重次数为 $\alpha \in N^{(I)}$ 的齐次元素组成）是一个自由 A-模，其秩等于

$$
a (\alpha) = a (n) \frac {n !}{\alpha !} = 2 ^ {n - 1} \frac {1 . 3 . 5 \dots (2 n - 1)}{\alpha !}
$$

（其中 $\alpha! = \prod_{i \in I} (\alpha(i))!$ ，而 $n = \sum_{i \in I} \alpha(i) = l(\alpha)$ 是 $\alpha$ 的长度。

## 解答

**(a)** 对每个 $n$ 归纳定义 $f_n:E_n\to B$。令 $f_1=f$。对 $p+q=n$，双线性映射 $(x,y)\mapsto f_p(x)f_q(y)$ 通过张量积诱导 $E_p\otimes_A E_q\to B$。把这些映射在直和上合并，得到 $f_n$。各 $f_n$ 再合成 $ME\to B$，由构造保持每两个齐次元素的乘积，因而保持任意两个元素的乘积。纯张量生成每个张量积，各 $E_n$ 又由这些张量积的直和组成，所以一个延拓在每一步都被乘法性唯一确定。

**(b)** 递推的初值应为 $a(1)=1$。若 $E_p$、$E_q$ 分别是 $a(p)$、$a(q)$ 份 $E^{\otimes p}$、$E^{\otimes q}$ 的直和，分配张量积并用张量积的结合同构，得到 $E_p\otimes_A E_q$ 是 $a(p)a(q)$ 份 $E^{\otimes n}$ 的直和。对 $p+q=n$ 求和即得归纳结论。

**(c)** 逐项比较系数，递推恰为 $f(T)=T+f(T)^2$。唯一常数项为零的解是

$$
f(T)=\frac{1-\sqrt{1-4T}}2.
$$

在 $\mathbf Q[[T]]$ 中按二项式级数展开，对 $n\geqslant1$ 得

$$
a(n)=-\tfrac12\binom{1/2}{n}(-4)^n
=\frac1n\binom{2n-2}{n-1}
=2^{n-1}\frac{1\cdot3\cdots(2n-3)}{n!}.
$$

当 $n=1$，分子中的奇数积为空积，取为 $1$。题面把积的末项写成 $2n-1$，但例如递推给出 $a(2)=1$，按题面公式则得 $3$。

**(d)** 若 $E=A^{(I)}$，给定 $I\to B$ 等价于给定 $E\to B$ 的 $A$-线性映射，故 (a) 的泛性质等同于 $\operatorname{Lib}_A(I)$ 的泛性质。也可从基直接得到此同构：$ME$ 的基由用 $I$ 中字母标记的满二叉树组成，乘法连接两棵树作为新根的两个孩子。

对一棵树 $m$，令 $\omega(m)(i)$ 为标记 $i$ 的叶子数。连接两树时该计数逐点相加，故 $\omega:M(I)\to\mathbf N^{(I)}$ 是同态，其复合 $\ell(\omega(m))=\sum_i\omega(m)(i)$ 正是叶子数。以 $\omega$ 给基元素分度就得到所述分次。对总次数 $n\geqslant1$ 的 $\alpha$，树形有 $a(n)$ 种，按叶的顺序放置各重数为 $\alpha(i)$ 的字母有 $n!/\alpha!$ 种，故相应次数的基数为

$$
a(\alpha)=a(n)\frac{n!}{\alpha!}
=2^{n-1}\frac{1\cdot3\cdots(2n-3)}{\alpha!}.
$$

自由广群没有零叶子的元素，所以 $\alpha=0$ 的齐次部分为零。

---
