## 题面

**第 12 题** ¶

设 $A = \prod_{i=1}^{n} A_i$ 是有限多个局部环 $A_i$ 组成的族的乘积，这些局部环典范地等同于 $A$ 的理想。设 $B$ 是 $A$ 的一个子环，使得 $\text{pr}_i B = A_i$ 对 $1 \leqslant i \leqslant n$ 成立。证明 $B$ 是至多 $n$ 个局部环的直复合，并且是 $n$ 个局部环的直复合仅当 $B = A$ 时才可能。（对 $n$ 作归纳，考虑由 $a_i = B \cap A_i$ 给出的 $B$ 的理想。相继考察 $a_i = A_i$ 至少对一个指标 $i$ 成立的情形，以及 $a_i \neq A_i$ 对所有 $i$ 成立的情形。注意：若 $a_i \neq A_i$ ，则 $B$ 的每个极大理想都包含 $a_i$ ，并且通过考虑环 $B / a_i$ ，断言至多存在 $n - 1$ 个属于 $B$ 的互不相同的极大理想；若这时 $B$ 不是局部环，则利用归纳假设与习题 1 (b) 归结到 $a_j = A_j$ 对某个 $j \neq i$ 成立的情形。）给出一个例子，其中 $n > 1$ 且 $B$ 是局部环，但不与任何 $A_t$ 同构（取诸 $A_t$ 为同一域 $K$ 上的代数，其极大理想 $m_t$ 的平方为零）。

## 解答

令 $\mathfrak n_i=\ker(B\to A_i)$，$\mathfrak m_i$ 为 $A_i$ 的唯一极大理想在 $B$ 中的逆像。由 §1 练习 7(b)，$B$ 的所有极大理想正是这些 $\mathfrak m_i$。对每个不同的 $\mathfrak m$，将索引按 $\mathfrak m_i=\mathfrak m$ 分组，并令 $\mathfrak b_\mathfrak m=\bigcap_{\mathfrak m_i=\mathfrak m}\mathfrak n_i$。若某个极大理想包含 $\mathfrak b_\mathfrak m$，由有限乘积及素性它包含该组的某个 $\mathfrak n_i$，于是只能是 $\mathfrak m_i=\mathfrak m$。因此不同组的 $\mathfrak b_\mathfrak m$ 两两互素，且它们的交为 $\bigcap_i\mathfrak n_i=0$。中国剩余定理给
$$
B\simeq\prod_{\mathfrak m}B/\mathfrak b_\mathfrak m,
$$
各因子恰有一个极大理想，故局部。因子数等于极大理想数，至多 $n$。若恰为 $n$，则每组只含一个坐标，分解就是给定 $B\to\prod_i A_i$，故 $B=A$。

例取 $A_1=A_2=k[\epsilon]/(\epsilon^2)$，令 $B$ 为同余于相同常数项的两坐标所成的子环。坐标投影都满，且两极大理想的逆像相同，故 $B$ 局部。其极大理想平方为零，且在 $k$ 上维数二；$A_i$ 的极大理想在剩余域上维数一。此不变量排除了环同构。

---
