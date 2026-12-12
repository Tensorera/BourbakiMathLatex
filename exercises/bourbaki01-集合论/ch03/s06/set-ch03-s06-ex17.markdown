## 题面

基数 $\aleph_{\alpha}$ 被称为正则的（相应地，奇异）如果初始序数 $\omega_{\alpha}$ 是正则的（相应地，奇异）。对于 $\aleph_{\alpha}$ 要成为正则的，必要且充分条件是对于每个由基数组成的族 $(a_{i})_{i\in I}$ ，使得 Card (I) $< \aleph_{\alpha}$ 并且 $a_{i} < \aleph_{\alpha}$ 对于所有 $i\in I$ ，我们有

$$
\sum_ {i \in I} a _ {i} <   \aleph_ {\alpha}.
$$

$\aleph_{\omega}$ 是最小的奇异基数。

## 解答

设 $\kappa=\aleph_\alpha$。若它正则，则任意少于 $\kappa$ 个较小基数有小于 $\kappa$ 的共同上界；否则在 $\omega_\alpha$ 中得到一个较小的共尾子集。因此 $\sum_{i\in I}a_i\le |I|\cdot\sup_i a_i<\kappa$（有限情形直接，若有无限则积等于最大者，空族为零）。

反之，若 $\omega_\alpha$ 奇异，取一个长度 $|\!I\!|<\kappa$ 的共尾序列 $(\xi_i)$，各 $\xi_i<\omega_\alpha$。取 $a_i=|\xi_i|$。这些序数作为集合的并是 $\omega_\alpha$，因此其基数至多为 $\sum_i a_i$，后者不小于 $\kappa$，反驳所给性质。最小奇异无限基数是 $\aleph_\omega$，由第 16 题 (a)。

---
