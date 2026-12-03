## 题面

设 M 是一个 A-模，I 是一个良序集， $(\mathbf{M}_{\alpha})_{\alpha \in I}$ 是 M 的子模的一个递增族，使得 $M = \bigcup M_{\alpha}$ 。我们设 $M_{\alpha}^{\prime} = \bigcup M_{\beta}$ （$\alpha \in I$ ）。

a) 证明不等式 dpA(M) ≤ sup dpA(Mα/Mα')。

b) 假设存在一个整数 $n$ 使得 $\mathrm{dp}_{\mathbf{A}}(\mathbf{M}_{\alpha}') \leqslant n$ 对所有 $\alpha \in I$ 成立。证明我们有

$$
\mathrm{dp} _ {\mathbf {A}} (\mathbf {M}) \leqslant n + 1.
$$

## 解答

按印本的下标，$M'_\alpha=\bigcup_{\beta<\alpha}M_\beta$。

**a)** 若右端有限且为 $d$，对各 $M_\alpha/M'_\alpha$ 取长 $d$ 的投射分解。按良序构造各 $M_\alpha$ 的分解，使它与前面分解的并之间逐次数分裂。具体而言，已经构造出前面各模的分解时，取其逐项并作为 $M'_\alpha$ 的分解；滤过并正合，且每个分解项是先前逐次所添投射模的直和。对短正合列
$$
0\to M'_\alpha\to M_\alpha\to M_\alpha/M'_\alpha\to0
$$
使用马蹄引理，构造下一分解并使嵌入逐次数分裂。最后再取并，得到 $M$ 的长 $d$ 投射分解。右端无穷时不等式直接成立。

**b)** 若 $I$ 没有最大元，或更一般地 $M=\bigcup_\alpha M'_\alpha$，可将 a) 用于递增族 $M'_\alpha$。在极限位次没有新的商；若 $\alpha$ 是 $\beta$ 的后继，新的商是 $M'_\alpha/M'_\beta$，其投射维数由两项的短正合列至多为 $n+1$。因此 $\operatorname{dp}_A M\le n+1$。

印本没有排除 $I$ 有最大元，这时 b) 照字面不成立。可取 $I$ 只含一个元素，$M'_0=0$，$A=k[t]/(t^2)$，$M=A/(t)$。此时前项投射，而 $M$ 的投射维数由乘 $t$ 的周期自由分解知为无穷。

---
