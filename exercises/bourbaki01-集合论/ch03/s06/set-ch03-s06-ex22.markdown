## 题面

称基数 $\aleph_{\alpha}$ 是不可达的，如果序数 $\omega_{\alpha}$ 是不可达的（练习16（b））。于是有 $\omega_{\alpha} = \alpha$ （如果 $\omega_{\alpha} \neq \omega_{0}$ ）. 如果基数 $a$ 既不可达又是支配基数，就称它是强不可达的（练习21）。

(a) 广义连续统假设蕴涵每个不可达基数都是强不可达的。

(b) 对于基数 $\mathfrak{a} \geqslant 3$ 要成为强不可达的，必要且充分条件是，对于每个由基数组成的族 $(\mathfrak{a}_i)_{i \in I}$ ，使得

$$
\text { Card } (I) <   a \quad \text { 且 } \quad a _ {i} <   a
$$

对于所有 $\iota \in I$ ，我们应当有 $\prod_{\iota \in I} a_{\iota} < a$ .

(c) 对于一个无穷基数 $\mathfrak{a}$ 要成为强不可达基数，当且仅当它是支配的（习题21）并且满足以下两个条件之一：（i） $\mathfrak{a}^{\mathfrak{b}} = \mathfrak{a}$ 对于每一个基数 $\mathfrak{b}$ 使得 $0 < \mathfrak{b} < \mathfrak{a}$ ；(ii) $\mathfrak{a}^{\mathfrak{b}} = \mathfrak{a}.2^{\mathfrak{b}}$ 对于每一个基数 $\mathfrak{b} > 0$ 。（利用习题20和21。）

## 解答

**(a)** 若 $\kappa$ 不可达，则它是正则无限基数，且是极限基数或 $\aleph_0$。假设广义连续统假设，对每个无限 $\mu<\kappa$ 有 $2^\mu=\mu^+<\kappa$，对有限 $\mu$ 也有 $2^\mu<\kappa$。由第 21 题 (a)，$\kappa$ 支配，遂强不可达。

**(b)** 设 $\kappa$ 强不可达。正则性使少于 $\kappa$ 个较小因子有一个共同上界 $\lambda<\kappa$，故其积至多 $\lambda^{|I|}<\kappa$。反过来，若积判据成立，$\kappa$ 不能是有限的 $\ge3$，因为两个 $\kappa-1$ 的乘积已经至少为 $\kappa$。在常值因子上应用判据给出支配性。若 $\kappa$ 奇异，选不到 $\kappa$ 项的共尾非零较小基数族；其积至少为各项的上确界 $\kappa$，违背判据。故 $\kappa$ 正则，且支配性排除后继基数（$2^\lambda\ge\lambda^+$）。所以它强不可达，按本书约定也包括 $\aleph_0$。

**(c)** 若 $\kappa$ 强不可达，且 $0<\mu<\kappa$，由正则性每个 $\mu\to\kappa$ 有有界值域。在每个上界内映射数小于 $\kappa$（支配性），所以总数至多 $\kappa$，常值映射给反向，得 (i)。因 $2^\mu<\kappa$，(i) 与 (ii) 在所有 $0<\mu<\kappa$ 时等价；若 $\mu\ge\kappa$，$\kappa^\mu=2^\mu=\kappa\,2^\mu$ 总成立。因此两性质等价。反过来，(i) 由第 20 题 (b) 蕴含正则性；再加支配性，仍排除后继基数，故强不可达。

---
