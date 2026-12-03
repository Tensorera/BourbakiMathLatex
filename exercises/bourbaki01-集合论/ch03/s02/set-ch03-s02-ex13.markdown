## 题面

(a) 让 $\operatorname{Is}(\Gamma, \Gamma')$ 为关系“ $\Gamma$ 是（E 上的）一个序，且 $\Gamma'$ 是（E' 上的）一个序，且存在一个从按 $\Gamma$ 排序的 E 到按 $\Gamma'$ 排序的 E' 上的一个同构”。证明 $\operatorname{Is}(\Gamma, \Gamma')$ 是每个元素为序关系的集合上的一个等价关系。术语 $\tau_{\Delta}(\operatorname{Is}(\Gamma, \Delta))$ 是一个序，称为 $\Gamma$ 的序型，并且用 $\operatorname{Ord}(\Gamma)$ 表示，或 $\operatorname{Ord}(\mathbf{E})$ 通过滥用记号。两个有序集同构当且仅当它们的序型相等。

(b) 让 $\mathbb{R}\{\lambda, \mu\}$ 是如下关系：“ $\lambda$ 是一个序型，且 $\mu$ 是一个序型，且存在一个从按 $\lambda$ 排序的集合到按 $\mu$ 排序的集合的一个子集上的同构”。证明 $\mathbb{R}\{\lambda, \mu\}$ 是 $\lambda$ 与 $\mu$ 之间的预序关系。它将被记为 $\lambda \prec \mu$ 。

(c) 令 I 为一个有序集，且令 $(\lambda_{t})_{t\in I}$ 为一个由I指标化的序型族。由按 $\lambda_{t}(t\in I)$ 排序的集合所成的族（§1，习题3）的序数和的序型被称为诸序型 $\lambda_{t}(t\in I)$ 的序数和，并且用 $\sum_{i\in I}\lambda_{i}$ 表示。如果 $(E_{i})_{i\in I}$ 是一个有序集的族，则 $\sum_{i\in I}E_{i}$ 的序型是 $\sum_{i\in I}\operatorname{Ord}(E_{i})$ 。如果 I 是一个族 $(J_{x})_{x\in K}$ 的序数和，证明

$$
\sum_ {x \in K} \left(\sum_ {i \in J _ {x}} \lambda_ {i}\right) = \sum_ {i \in I} \lambda_ {i}.
$$

(d) 设 I 是一个良序集，且 $(\lambda_{t})_{i\in I}$ 是一个由I索引的序型族。由按 $\lambda_{t} (t\in I)$ 排序的集合所成的族的字典序乘积的序型被称为该族 $(\lambda_{t})_{i\in I}$ 的序数积，并且用 $\mathsf{P}_{i\in I}\lambda_{t}$ 表示。如果 $(E_{t})_{i\in I}$ 是一个有序集族，族 $(E_{t})_{i\in I}$ 的字典序乘积的序型是 $\mathsf{P}_{i\in I}\operatorname{Ord}(E_{t})$ 。如果 I 是一族良序集 $(J_{x})_{x\in K}$ （由一个良序集 $K$ 索引）的序数和，证明

$$
\underset {x \in \mathbf {K}} {\mathsf {P}} \left(\underset {i \in J _ {x}} {\mathsf {P}} \lambda_ {i}\right) = \underset {i \in I} {\mathsf {P}} \lambda_ {i}.
$$

(e) 我们用 $\lambda + \mu$ （相应地， $\mu\lambda$ ）表示族 $(\xi_{i})_{i \in J}$ 的序数和（相应地，序数积），其中 $J = \{\alpha, \beta\}$ 是一个具有两个不同元素的集合，其序关系的图是 $\{(\alpha, \alpha), (\alpha, \beta), (\beta, \beta)\}$ ，并且其中 $\xi_{\alpha} = \lambda$ , $\xi_{\beta} = \mu$ 。证明：若 I 是一个序型为 $\lambda$ 的良序集，并且如果 $(\mu_{i})_{i \in I}$ 是序型的一个族，使得 $\mu_{i} = \mu$ 对于每一个 $i \in I$ ，那么 $\sum_{i \in I} \mu_{i} = \mu\lambda$ 。我们有 $(\lambda + \mu) + \nu = \lambda + (\mu + \nu)$ , $(\lambda\mu)\nu = \lambda(\mu\nu)$ ，以及 $\lambda(\mu + \nu) = \lambda\mu + \lambda\nu$ （但一般地， $\lambda + \mu \neq \mu + \lambda$ , $\lambda\mu \neq \mu\lambda$ , $(\lambda + \mu)\nu \neq \lambda\nu + \mu\nu$ ).

(f) 让 $(\lambda_{t})_{t\in I}$ 和 $(\mu_{t})_{t\in I}$ 是由同一有序集 $I$ 索引的两个序型族。证明：如果 $\lambda_{t} \prec \mu_{t}$ 对于每一个 $t \in I$ ，那么 $\sum_{i \in I} \lambda_{t} \prec \sum_{i \in I} \mu_{t}$ 并且（如果 $I$ 是良序的） $\mathsf{P}_{t} \lambda_{t} \prec \mathsf{P}_{t \in I} \mu_{t}$ 。如果 $J$ 是 $I$ 的一个子集，证明 $\sum_{i \in J} \lambda_{t} \prec \sum_{i \in I} \lambda_{t}$ 并且（如果 $I$ 是良序的，且 $\lambda_{t}$ 是非空的） $\mathsf{P}_{t \in J} \lambda_{t} \prec \mathsf{P}_{t \in I} \lambda_{t}$ 。

(g) 让 $\lambda^{*}$ 表示按与序 $\lambda$ 相反的序关系排序的集合的序型。于是我们有

$$
(\lambda^ {*}) ^ {*} = \lambda \quad \text { 且 } \quad \left(\sum_ {i \in I} \lambda_ {i}\right) ^ {*} = \sum_ {i \in I ^ {*}} \lambda_ {i},
$$

其中 I* 表示集合 I 赋予与 I 上给定序关系相反的序关系。

## 解答

---
