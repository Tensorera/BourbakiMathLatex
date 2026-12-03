## 题面

**第 5 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

a) 令 $a \in \operatorname{Aut}(\mathfrak{g})$，令 $\mathfrak{n}$ 为 $a - 1$ 的幂零空间。证明下列条件等价：

**(i)** $\operatorname{Ker}(a - 1)$ 是 $\mathfrak{g}$ 的嘉当子代数。

**(ii)** $\mathfrak{n}$ 是 $\mathfrak{g}$ 的嘉当子代数，且 $a\in \mathrm{Aut}_0(\mathfrak{g})$。

**(iii)** $\dim\mathfrak{n}=\operatorname{rk}(\mathfrak{g})$，且 $a\in\operatorname{Aut}_{0}(\mathfrak{g})$。

**b)** 从现在起假设 k 是代数闭的。设 V 是向量空间，R 是 V 中的根系，$T_{Q}$ 是群 $\operatorname{Hom}(Q(R), k^{*})$，n 是一个 $\geq 1$ 的整数，而 $T_{n}$ 是 $T_{Q}$ 的子群，由阶整除 n 的元素组成。~设 $\zeta$ 是本原 $n$ 次单位根，属于 $k$。对于所有 $H \in \mathrm{P}(\mathrm{R}^{\vee})$，令 $\psi(H)$ 为 $\gamma \mapsto \zeta^{\gamma(H)}$ 所表示的 $\mathrm{T}_{\mathrm{Q}}$ 中元素。映射 $\psi$ 是从 $\mathrm{P}(\mathrm{R}^{\vee})$ 到 $\mathrm{T}_n$ 的同态，其核为 $n\mathrm{P}(\mathrm{R}^{\vee})$。令 $t \in \mathrm{T}_n$，令 $\mathrm{C}$ 为 $\mathrm{P}(\mathrm{R}^{\vee}) \otimes \mathbf{R}$ 中的一个单房。存在 $w \in \mathrm{W}(\mathrm{R})$ 和 $H \in \mathrm{P}(\mathrm{R}^{\vee})$，使得 $\frac{1}{n} H \in \overline{\mathrm{C}}$ 且 $\psi(wH) = t$。（使用第VI章§2第1节。）

**c)** 令 $\mathfrak{h}$ 为 $\mathfrak{g}$ 的嘉当子代数，令 $\mathbb{R}$ 为 $(\mathfrak{g},\mathfrak{h})$ 的根系。令 $n,\zeta ,\psi$ 如 $b$ ) 中，令 $f$ 如第2节中。令 $H\in \mathrm{P}(\mathrm{R}^{\vee})$。在 $\mathfrak{g}$ 中，$f(\psi (H))$ 不变的元素集合为 $\mathfrak{h}\oplus \sum_{\alpha \in \mathbb{R}'}\mathfrak{g}^\alpha$，其中 $\mathbb{R}'$ 是由 $\alpha \in \mathbb{R}$ 且满足 $\alpha (H)\in n\mathbf{Z}$ 的元素组成的集合；并且 $f(\psi (H))$ 满足 $a$ ) 中的条件，当且仅当 $\frac{1}{n} H$ 属于一个单房。

$d$ ) 从现在起假设 $\mathfrak{g}$ 是单的。令 $\mathfrak{h}$ 和 $\mathbb{R}$ 如 $c$ ) 中，令 $(\alpha_{1},\ldots ,\alpha_{l})$ 为 $\mathbb{R}$ 的一个基，令 $h$ 为 $\mathbb{R}$ 的 Coxeter 数，令 $\zeta$ 为本原 $h$ 次单位根，属于 $k$，并令 $H$ 为 $\mathfrak{h}$ 中满足 $\alpha_{i}(H) = 1$（$i = 1,\dots,l$）的元素。证明下列性质：

**(i)** 同态 $\gamma \mapsto \zeta^{\gamma (H)}$ 从 Q(R) 到 $k^{*}$ 定义了 $\operatorname {Aut}(\mathfrak{g},\mathfrak{h})$ 中的一个元素，该元素满足 $a$ ) 中的条件，且阶为 $h$。（使用 $c$ )、第VI章§2的命题5和第VI章§1的命题31。）

**(ii)** $\mathfrak{g}$ 的每个有限阶自同构都满足 $a$ ) 中的条件，且其阶 $\geq h$。

**(iii)** $\mathfrak{g}$ 的阶为 $h$ 且满足 $a$ ) 中条件的自同构在 $\mathrm{Aut}_e(\mathfrak{g})$ 中构成一个共轭类。（使用第3节的命题5。）

**e)** 令 $\mathfrak{h}$ 和 $\mathrm{R}$ 如 $c$ ) 中，令 $w$ 为 $\mathrm{W(R)}$ 中的 Coxeter 变换。令 $s \in \operatorname{Aut}(\mathfrak{g}, \mathfrak{h})$ 满足 $\varepsilon(s) = w$。证明 $s$ 满足 $a$ ) 中的条件，且阶为 $h$。（使用第VI章§1的命题33、第V章§6第2节和第VII章§4的命题9。）

$f)$ 若 $s \in \operatorname{Aut}(\mathfrak{g})$，则下列条件等价：

**(i)** $s$ 满足 $a$ ) 中的条件，且阶为 $h$；

**(ii)** 存在一个 $\mathfrak{h}$，它是 $\mathfrak{g}$ 的在 $s$ 下稳定的嘉当子代数，使得 $s|\mathfrak{h}$ 是 $(\mathfrak{g},\mathfrak{h})$ 的 Weyl 群中的 Coxeter 变换。（使用 $d$ ) 和 $e$ )。）

$g$ ) $d$ ) (i) 中的自同构的特征多项式为

$$
\mathrm{A} (\mathrm{T}) = (\mathrm{T} - 1) ^ {l} \prod_ {\alpha \in \mathrm{R}} (\mathrm{T} - \zeta^ {\alpha (H)}).
$$

自同构 $s$ 在 $e$ ) 中的特征多项式为

$$
\mathrm{B} (\mathrm{T}) = \left(\mathrm{T} ^ {h} - 1\right) ^ {l} \prod_ {i = 1} ^ {l} \left(\mathrm{T} - \zeta^ {m _ {i}}\right) \quad \left(m _ {i} \text { being   the   exponents   of } \mathrm{R}\right).
$$

（使用第VI章§1第11节的命题33 (iv)。）由关系 $\mathrm{A(T)} = \mathrm{B(T)}$ 推出，对于所有 $j \geq 1$，满足该条件的 $i$（即 $m_i \geq j$）的个数等于满足条件 $\alpha\in R_{+}$ 且 $\alpha(H)=j$ 的元素个数；从而重新得到第VI章§4的习题6 c) 的结果。$^{12}$

## 解答

---
