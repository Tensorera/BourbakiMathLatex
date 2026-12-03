## 题面

设 $\mathbf{T}$ 是一个具有 $k$ 个元素的有限集。我们用 $\mathbf{D}_k$ 表示所有元素 $(\alpha_1, \ldots, \alpha_k)$（属于 $\mathbb{N}^k$，满足 $\alpha_1 + \ldots + \alpha_k = k$ 且 $\alpha_1 \geqslant \alpha_2 \geqslant \ldots \geqslant \alpha_k$）组成的集合。对 T 中的每个等价关系 R，我们按如下方式关联元素 $\lambda(R)$ （属于 $D_k$）：若 $U_1, \ldots, U_l$ 是 R 下的等价类，编号使得 $\operatorname{Card}(U_1) \geqslant \ldots \geqslant \operatorname{Card}(U_l)$，令 $\lambda(R) = (\alpha_1, \ldots, \alpha_k)$，其中 $\alpha_i = \operatorname{Card}(U_i)$ （若 $1 \leqslant i \leqslant l$），而 $\alpha_i = 0$ （若 $l < i \leqslant k$）。设 $X_n (n \in N)$ 为不定元；对每个 $R \in \mathcal{R}(T)$，令 $r(R) = \sum_{f} \prod_{t \in T} X_{f(t)}$，其中求和遍及映射 $f: T \to N$ （使得 R 是与 $f$ 相伴的等价关系）组成的集合。令 $s(R) = \sum_{S \geqslant R} r(S)$ 。

a) 证明 $r(\mathbf{R}) = \prod_{i=1}^{k} r_i \cdot \mathbf{M}(\lambda(\mathbf{R}))$，如果有 $r_i$ 个 $\mathbf{R}$ 下的等价类的

基数为 $i$，对 $1 \leqslant i \leqslant k$。（$\mathbf{M}(\alpha)$ 的定义参见 IV 第 65 页公式 (11)。）

b) 证明关系式 $S(R) = \prod_{i=1}^{k} p_i^{r_i}$，其中 $r_i$ 如 a) 中所定义，而 $p_m = \sum_{n \in N} X_n^m$ 对每个整数 $m \geqslant 1$ 。

c) 证明 $r(\mathbf{R}) = \sum_{\mathbf{S} \geqslant \mathbf{R}} \mu(\mathbf{R}, \mathbf{S}) s(\mathbf{S})$，其中 $\mu(\mathbf{R}, \mathbf{S})$ 如练习 14 中那样定义。

d) 由此推出把 $s_k$ 表示为 $p_1, \ldots, p_k$ 的系数为有理数的多项式的一个表达式，其中 $s_k = \sum_{i_1 \leq \ldots \leq i_k} X_{i_1} \ldots X_{i_k}$ 。

e) 对 $\alpha \in \mathbf{D}_k$，令 $S'(\alpha) = \prod_{i=1}^{k} s_{\alpha_i}$。证明 $S'(\alpha) = \sum_{\beta \in D_k} c_{\alpha\beta}' \cdot M(\beta)$，其中整数 $c_{\alpha\beta}'$ 定义如下：设有 $r_i$（相应地 $s_i$）个 $\alpha$（相应地 $\beta$）的分量等于 $i$（对 $1 \leqslant i \leqslant k$）。则 $c_{\alpha\beta}'$ 是乘积 $Nr_1!... r_k!s_1!... s_k!/k!$，其中 N 是 T 上满足下列条件的等价关系对 (R, S) 的数目：$\lambda(R) = \alpha, \lambda(S) = \beta$，且 R 下的一个等价类与 S 下的一个等价类的交集至多含有一个元素。由此推出对称关系 $c_{\alpha\beta}' = c_{\beta\alpha}'$ 。

f) 证明存在一个对合 $\alpha \mapsto \tilde{\alpha}$（在 $D_k$ 中），它由下述事实刻画：关系 $i \leqslant \alpha_j$ 与 $j \leqslant \tilde{\alpha}_i$（对 $i$ , $j$ ，范围从 1 到 $k$）是等价的。证明 $S'(\alpha) = S(\tilde{\alpha})$ 且 $c_{\alpha\beta}' = c_{\tilde{\alpha}\beta}$。由此得到关系式 $c_{\alpha\beta} = c_{\tilde{\alpha}\tilde{\beta}}$（采用 IV 第 66 页的记号）。

## 解答

**a)** 核关系恰为 $R$ 的映射，等价于给 $R$ 的各块指派互不相同的指标。其单项式的指数由各块大小给出，因而属于 $M(\lambda(R))$ 的单项式轨道。固定一个这样的单项式，在大小为 $i$ 的 $r_i$ 个块之间可自由置换对应指标，有 $r_i!$ 种选择。故系数是 $\prod_i r_i!$，题面遗漏阶乘。例如三个单元块对应的轨道和系数为 $3!=6$。

**b)** $s(R)$ 数的是核关系包含 $R$ 的映射，即在每个 $R$ 块上为常值但不同块允许取同一指标的映射。一个大小为 $i$ 的块对和贡献 $p_i$，各块可独立选择，故 $s(R)=\prod_i p_i^{r_i}$。

**c)** 在有限的等价关系格上，定义式 $s(R)=\sum_{S\ge R} r(S)$ 就是 ζ 变换。由习题 14(b) 反演，得到 $r(R)=\sum_{S\ge R}\mu(R,S)s(S)$。

**d)** 取 $R$ 为离散关系，$r(R)=k!e_k$，其中 $e_k$ 是严格递增指标定义的初等对称式。由 b)、c) 得

$$
e_k=\frac1{k!}\sum_{S\in\mathcal R(T)}\mu(R,S)\prod_i p_i^{r_i(S)}.
$$

题面 d) 写弱递增指标，对应的则是完全对称式 $h_k$。也可直接从 c) 得到它的有理系数表达：$h_k=\sum_{\alpha\in D_k}M(\alpha)$。每个 $M(\alpha)$ 由 a) 写成任取 $\lambda(R)=\alpha$ 的 $r(R)/\prod_i r_i!$，再用 b)、c) 表示。等价地，由 $\sum_k h_k T^k=\prod_i(1-X_iT)^{-1}$ 得 $h_k=[T^k]\exp(\sum_{j\ge1} p_jT^j/j)$。以下 e)、f) 沿用本书的 $s_k=e_k$；它们的互交至多一元条件正对应严格递增。

**e)** 固定一个指数族为 $\beta$ 的代表单项式。从每个因子 $s_{\alpha_i}$ 选一组互不相同的变元。因此该单项式的系数是行和为各正 $\alpha_i$、列和为各正 $\beta_j$ 的 $0$–$1$ 矩阵数，行表示因子，列表示所用的变元。

给每对满足条件的等价关系的块按大小编号，来自两边的编号选法分别为 $\prod_i r_i!$、$\prod_i s_i!$。这些编号把非空的块交集排成上述 $0$–$1$ 矩阵。反过来，固定这样一张矩阵，它的 $k$ 个占据格可与 $T$ 的元素任意一一对应，给出 $k!$ 个带编号的分划对。两种计数相等，除以 $k!$ 即得题给公式。交换两种分划，也就是转置矩阵，说明 $c'_{\alpha\beta}=c'_{\beta\alpha}$。

**f)** 令 $\tilde\alpha_i=\#\{j:\alpha_j\ge i\}$。这些数递减，总和为 $k$，且由定义 $i\le\alpha_j$ 当且仅当 $j\le\tilde\alpha_i$。交换两个方向即知 $\tilde{\tilde\alpha}=\alpha$。又 $\tilde\alpha_i-\tilde\alpha_{i+1}$ 正是 $\alpha$ 中值为 $i$ 的分量数，所以 $S(\tilde\alpha)=\prod_i s_i^{\tilde\alpha_i-\tilde\alpha_{i+1}}=S'(\alpha)$，进而 $c'_{\alpha\beta}=c_{\tilde\alpha,\beta}$。

由系数的对称性得到 $c_{\tilde\alpha,\beta}=c_{\tilde\beta,\alpha}$，即 $c_{\alpha\beta}=c_{\tilde\beta,\tilde\alpha}$。题面的最后一式没有交换两项，一般不成立。取 $k=2$，有 $S((2))=s_1^2=M((2))+2M((1,1))$，但 $S((1,1))=s_2=M((1,1))$。所述两系数分别为 $2$ 与 $0$。

---
