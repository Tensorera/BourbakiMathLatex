## 题面

**第 13 题** ¶

设 $(W, S)$ 为 Coxeter 系统。对 $s, s' \in S$，按以下规则定义序列 $\mathbf{a}(s, s')$：

**(i)** 若 $ss'$ 的阶为无穷，则 $\mathbf{a}(s, s')$ 是空序列；

**(ii)** 若 $ss'$ 的阶为有限数 m，则序列 $\mathbf{a}(s, s')$ 的长度为 m，且其偶数编号项（分别为奇数编号项）等于 $s'$（分别为 s）。

以 $a(s, s')$ 表示序列 $\mathbf{a}(s, s')$ 的乘积。

**a)** 证明生成集 S 以及关系 $s^{2}=1$ 和 $\mathbf{a}(s,s')=\mathbf{a}(s',s)$ 构成群 W 的一个表示。

**b)** 令 $q$ 为一个整数 $\geqslant 1$。令 $\Sigma_q$ 为由 $q$ 个 $S$ 的元素组成的序列的集合，并令 $R_q$ 为 $\Sigma_q$ 上的最小等价关系，使得形如 $(A, \mathbf{a}(s, s'), B)$ 和 $(A, \mathbf{a}(s', s), B)$ 的序列（其中 $s, s' \in S$，且 $A$ 和 $B$ 是由 $S$ 的元素组成的序列）等价。令 $\Sigma_q^r$ 为序列 $\mathbf{s} = (s_1, \ldots, s_q)$ 的集合，其中 $w(\mathbf{s}) = s_1 \ldots s_q$ 的长度为 $q$。证明序列 $\mathbf{s}, \mathbf{s}' \in \Sigma_q^r$ 模 $R_q$ 等价，当且仅当 $w(\mathbf{s}) = w(\mathbf{s}')$（按 $q$ 归纳，并应用第 5 项命题 5）。

**c)** 证明序列 $\mathbf{s} \in \Sigma_q$ 不属于 $\Sigma_q^r$，当且仅当 $\mathbf{s}$ 模 $R_q$ 等价于一个含有两个相邻相等项的序列。（按 $q$ 归纳，并归结为序列 $(s_1, \ldots, s_q)$ 的情形：它不属于 $\Sigma_q^r$，但 $(s_1, \ldots, s_{q-1})$ 和 $(s_2, \ldots, s_q)$ 属于 $\Sigma_{q-1}^r$；使用习题 1 证明 $s_1 \ldots s_{q-1} = s_2 \ldots s_q$，再应用 b)。

## 解答

---
