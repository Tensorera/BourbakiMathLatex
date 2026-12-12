## 题面

让 $(\mathfrak{a}_t)_{t\in I}$ 和 $(\mathfrak{b}_t)_{t\in I}$ 是两族基数，使得 $\mathfrak{b}_t\geqslant 2$ 对于每一个 $t\in I$ .

(a) 证明，如果 $a_{\iota} \leqslant b_{\iota}$ 对于每一个 $\iota \in I$ ，那么

$$
\sum_ {i \in I} a _ {i} \leqslant \underset {i \in I} {\mathbf {P}} b _ {i}.
$$

(b) 证明：如果 $\mathfrak{a}_{\iota} < \mathfrak{b}_{\iota}$ 对于每一个 $\iota \in \mathbf{I}$ ，那么

$$
\sum_ {i \in I} a _ {i} <   \underset {i \in I} {\mathbf {P}} b _ {i}.
$$

(注意，一个乘积 $\prod_{i\in I}E_i$ 不能是一个族 $(A_i)_{i\in I}$ 的并集，使得 Card $(A_i) < \text{Card}(E_i)$ 对于所有 $i\in I$ ，通过观察 Card $(\text{pr}_i(A_i)) < \text{Card}(E_i).$

## 解答

**(a)** 可先将每个大小为 $a_i$ 的集合嵌入一个大小为 $b_i$ 的集合 $B_i$，只需把各 $B_i$ 的不交并嵌入其乘积。对每个 $i$ 选 $0_i,1_i\in B_i$，两者不同，并取一个指标 $i_0$。将第 $i_0$ 块中的 $b$ 送到除 $i_0$ 坐标取 $b$ 外全部取参考元 $0_j$ 的点。对 $i\ne i_0$，若 $b\ne0_i$，把 $(i,b)$ 送到只在 $i$ 处取 $b$ 的点；若 $b=0_i$，则在 $i$ 处取 $1_i$、在 $i_0$ 处取 $1_{i_0}$，其余仍为参考元。所给点不同：除 $i_0$ 的块外，唯一非参考的其他坐标确定 $i$，而 $i_0$ 坐标区分了 $b=0_i$ 的特例。故得所需单射。若 $I$ 为空，左边为 $0$，右边为 $1$，也成立。

**(b)** 若存在从各大小为 $a_i$ 的集合的不交并到乘积的满射，令 $C_i$ 为第 $i$ 块的像。因 $|C_i|\le a_i<b_i$，其第 $i$ 个坐标的投影漏掉至少一元，选一这样的 $u_i$。点 $(u_i)_i$ 不在任何 $C_i$ 中，矛盾。因此不能等势，再由 (a) 知严格小于。空指标同样严格。

---
