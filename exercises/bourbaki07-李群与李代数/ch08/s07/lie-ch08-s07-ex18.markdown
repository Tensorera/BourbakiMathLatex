## 题面

**第 18 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

选取一个正定非退化对称双线性形式 $(\cdot|\cdot)$ 在 $\mathfrak{h}_{\mathbf{R}}^{*}$ 上 W-不变。令 $\lambda \in P_{++}$。

**a)** 令 $\mu$ 为 $\mathrm{E}(\lambda)$ 的一个权。将 $\lambda - \mu$ 写成 $\sum_{\alpha \in \mathrm{B}} k_{\alpha} \alpha$ 的形式。令 $\alpha \in \mathrm{B}$ 满足 $k_{\alpha} \neq 0$。证明存在 $\alpha_{1}, \ldots, \alpha_{n} \in \mathrm{B}$，使得 $(\lambda | \alpha_{1}) \neq 0$、$(\alpha_{1} | \alpha_{2}) \neq 0, \ldots, (\alpha_{n-1} | \alpha_{n}) \neq 0$、$(\alpha_{n} | \alpha) \neq 0$。

**b)** 令 $v$ 为 $\mathrm{E}(\lambda)$ 的本原元，并令 $\alpha_1, \ldots, \alpha_n \in \mathrm{B}$ 满足下列条件：

**(i)** $(\alpha_{i}|\alpha_{i+1})\neq0$ 对 $i=1,2,\ldots,n-1;$

**(ii)** $(\alpha_{i}|\alpha_{j}) = 0$ 对 $j > i + 1$；

**(iii)** $\lambda(H_{\alpha_{1}})\neq0$ 且 $\lambda(H_{\alpha_{2}})=\cdots=\lambda(H_{\alpha_{n}})=0.$

证明 $X_{-\alpha_n}X_{-\alpha_{n-1}} \ldots X_{-\alpha_1}v \neq 0$。(注意，对于 $1 \leq s \leq n$，

$$
\lambda - \alpha_ {1} - \dots - \alpha_ {s - 1} + \alpha_ {n}
$$

不是 $\mathrm{E}(\lambda)$ 的权，并由归纳法（以 $X_{\alpha_s}X_{-\alpha_s}X_{-\alpha_{s-1}}\ldots X_{-\alpha_1}v\neq 0$ 为归纳变量）推出 $s$。) 若 $\sigma \in \mathfrak{S}_n$ 且 $\sigma \neq 1$，则 $X_{-\alpha_{\sigma(n)}}X_{-\alpha_{\sigma(n-1)}}\ldots X_{-\alpha_{\sigma(1)}}v = 0$。(令 $r$ 为满足 $\sigma(r)\neq r$ 的最小整数。利用 $a$ ) 证明 $\lambda -\alpha_{\sigma(1)} - \ldots -\alpha_{\sigma(r)}$ 不是 $\mathrm{E}(\lambda)$ 的权。)

**c)** 令 $\lambda' \in \mathrm{P}_{++}$。连接 $\lambda$ 与 $\lambda'$ 的链是 B 中元素的序列 $(\alpha_1, \ldots, \alpha_n)$，满足 $n \geq 1$、$(\lambda|\alpha_1) \neq 0$、$(\alpha_1|\alpha_2) \neq 0, \ldots, (\alpha_{n-1}|\alpha_n) \neq 0$、$(\alpha_n|\lambda') \neq 0$。若这样的链的 $(\alpha_1, \ldots, \alpha_n)$ 没有连接 $\lambda$ 与 $\lambda'$ 的真子序列，则称其为极小链。在此情形，有：$(\alpha_i|\alpha_j) = 0$（若 $|i - j| \geq 2$）；若 $(\lambda|\alpha_i) = 0$，则 $i \geq 2$；若 $(\lambda'|\alpha_i) = 0$，则 $i \leq n - 1$。

$d$ ) 令 $(\alpha_{1},\ldots ,\alpha_{n})$ 为连接 $\lambda$ 与 $\lambda^{\prime}$ 的极小链。若 $v^{\prime}$ 是 $\operatorname {E}(\lambda ')$ 中的本原向量，置：

$$
v _ {s} = X _ {- \alpha_ {s}} X _ {- \alpha_ {s - 1}} \ldots X _ {- \alpha_ {1}} v (s = 0, 1, \ldots , n)
$$

$$
v _ {s} ^ {\prime} = X _ {- \alpha_ {s + 1}} X _ {- \alpha_ {s + 2}} \dots X _ {- \alpha_ {n}} v ^ {\prime} (s = 0, 1, \ldots , n)
$$

$a_0 = (\lambda |\alpha_1), a_n = (-1)^n (\lambda '|\alpha_n), a_s = (-1)^{s + 1}(\alpha_s|\alpha_{s + 1}), 1 \leq s \leq n - 1.$ 证明

$$
\sum_ {s = 0} ^ {n} a _ {s} v _ {s} \otimes v _ {s} ^ {\prime}
$$

是 $\mathrm{E}(\lambda)\otimes\mathrm{E}(\lambda')$ 中权为 $\lambda+\lambda'-\alpha_{1}-\cdots-\alpha_{n}$ 的本原元，并且在相差一个伸缩的意义下唯一。

（使用 b) 和 c) 证明 $\mathrm{E}(\lambda) \otimes \mathrm{E}(\lambda')$ 中每个权为

$$
\lambda + \lambda^ {\prime} - \alpha_ {1} - \dots - \alpha_ {n}
$$

的是 $v_{s} \otimes v_{s}^{\prime}$ 的线性组合。然后写出这种线性组合成为本原向量的条件。）

推出 $\mathrm{E}(\lambda) \otimes \mathrm{E}(\lambda')$ 含有唯一一个同构于

$$
\operatorname{E} \left(\lambda + \lambda^ {\prime} - \alpha_ {1} - \dots - \alpha_ {n}\right).
$$

（当 $n = 1$ 时，我们得到习题17。）

**e)** 令 w 为 $\mathrm{E}(\lambda)\otimes\mathrm{E}(\lambda')$ 的本原元。假设 w 的权 $\nu$ 异于 $\lambda+\lambda'$。证明存在一个 $(\alpha_{1},\ldots,\alpha_{n})$，它连接 $\lambda$ 与 $\lambda'$，使得

$$
\nu \leq \lambda + \lambda^ {\prime} - \alpha_ {1} - \dots - \alpha_ {n}.
$$

(令 C 为由 $\alpha \in \mathrm{B}$ 中满足 $\alpha$ 在 $\lambda + \lambda' - \nu$ 中的指标为 $\neq 0$ 的元素组成的集合。令 D（分别地，D'）为满足下述条件的 $\alpha \in \mathrm{C}$ 的集合：存在 $\gamma_1, \ldots, \gamma_t \in \mathrm{C}$，使得 $(\lambda|\gamma_1) \neq 0$（分别地，$(\lambda'|\gamma_1) \neq 0$）、$(\gamma_1|\gamma_2) \neq 0, \ldots, (\gamma_{t-1}|\gamma_t) \neq 0$、$(\gamma_t|\alpha) \neq 0$。令 Y（分别地，Y'）为 E( $\lambda$ )（分别地，E( $\lambda'$ )）中形如 $\lambda - \sum_{\alpha \in \mathrm{C}} k_\alpha\alpha$（分别地，$\lambda' - \sum_{\alpha \in \mathrm{C}} k_\alpha\alpha$）且 $k_\alpha \in \mathbf{N}$ 的权的集合。证明 $w$ 属于 $\left(\sum_{\mu \in \mathrm{Y}}\mathrm{E}(\lambda)^{\mu}\right)\otimes \left(\sum_{\mu^{\prime}\in \mathrm{Y}^{\prime}}\mathrm{E}(\lambda^{\prime})^{\mu^{\prime}}\right)$。利用 $a$ ) 以及 $\nu \neq \lambda +\lambda '$ 这一事实，证明 $\mathrm{D}\cap \mathrm{D}'\neq \emptyset .$)

$f$ ) 证明下列性质等价：

**(i)** $\mathrm{E}(\lambda)\otimes \mathrm{E}(\lambda^{\prime})$ 同构于 $\mathrm{E}(\lambda +\lambda^{\prime})$

**(ii)** $\mathrm{E}(\lambda) \otimes \mathrm{E}(\lambda')$ 是单模。

**(iii)** 不存在连接 $\lambda$ 与 $\lambda'$ 的链。

**(iv)** R 是两个根系 $R_{1}$ 和 $R_{1}^{\prime}$ 的直和，使得 $\lambda \in \mathrm{P}(\mathrm{R}_{1})$ 且 $\lambda^{\prime} \in \mathrm{P}(\mathrm{R}_{1}^{\prime})$。

**(v)** $\mathfrak{g}$ 是两个理想 $\mathfrak{s}$ 和 $\mathfrak{s}'$ 的直积，使得 $\mathfrak{s}'$ .E(λ) = 0 且 $\mathfrak{s}$ .E(λ') = 0。

（使用 $d$ ) 证明 (ii) 与 (iii) 等价。）$^{15}$

## 解答

**a)** 写非零权向量为负单根字的线性组合，其中至少一个字非零。其使用的单根恰为题给下降的支撑（含重数）。若支撑有一个连通分支与 $\lambda$ 的支撑不相交，第一次用到其中一个负单根算子时，它可与此前各算子交换，并杀掉最高权向量，矛盾。所以每个支撑结点都在该支撑内与某个 $\lambda(H_\beta)>0$ 的结点连通。

**b)** 正算子 $X_{\alpha_s}$ 杀掉 $v_{s-1}$，因为它与此前用到的负算子交换。$v_{s-1}$ 的 $H_{\alpha_s}$ 权在 $s=1$ 时是正的，对 $s>1$ 是 $-\alpha_{s-1}(H_{\alpha_s})>0$。由 $[X_{\alpha_s},X_{-\alpha_s}]=-H_{\alpha_s}$ 得 $v_s\ne0$。若字的前 $r-1$ 项按指定顺序而第 $r$ 项跳到更后的结点，下降支撑在该点有一个与最高权支撑不连通的分支。a) 使这一步为零。

**c)** 若有非相邻结点之间的边，可以把两者中间的结点删去；若 $\lambda$ 接触后置结点或 $\lambda'$ 接触前置结点，可以删开头或结尾。最短性排除这三种情形，也排除重复结点。

**d)** 每个链根只下降一次，故每个因子分到一个互补子集。由 a) 第一个因子只能分到连续前缀，第二个只能分到连续后缀；由 b) 各相应权空间为一维，所以题给张量是该权空间的一组基。置 $c_0=(\lambda|\alpha_1)$、$c_n=(\lambda'|\alpha_n)$、$c_i=(\alpha_i|\alpha_{i+1})$。正算子 $X_{\alpha_i}$ 只检验切口 $i-1,i$。令系数为 $a_s$，共同的 $-2/(\alpha_i|\alpha_i)$ 因子去掉后，方程是
$$
a_i p_i+a_{i-1}q_i=0,\qquad
p_1=c_0,\quad p_i=-c_{i-1}\ (i>1),\quad
q_n=c_n,\quad q_i=-c_i\ (i<n).
$$
各系数非零，递推给一维解，题给的 $a_s$ 正好满足递推（$n=1$ 时为 $a_0c_1+a_1c_0=0$）。链外的正算子与出现的负算子交换而杀掉最高权。因此唯一原始线给出唯一所求单子模。

**e)** 下降支撑为 $C$。由 PBW 或负单根字，只需考察两个由 $C$ 的负生成元从各自最高权向量生成的空间。对 $C$ 的半单子代数，这两个空间都是单的最高权模，因为它们各由一条最高权线生成，而且有限维完全可约。若 $D\cap D'=\varnothing$，各 $C$-连通分支至多作用在一个因子上，故这两模的张量简单。低于顶权的原始向量 $w$ 不可能在其中出现。这一矛盾说明 $C$ 中有共同可达结点，于是有一条由互异 $C$ 中结点组成的两端连接链。每项下降的系数至少为一，给所求根序不等式。

**f)** 最高权和的原始线唯一。d) 说明存在链时还有另一个单因子，e) 说明没有链时没有别的单因子。无链恰表示两个最高权的支撑所遇到的不可约分支互不相交，可把全部分支分到两个集合，给 (iv)。根系与简单理想的分解对应，而且最高权对一分支为零当且仅当该分支作用平凡，给 (v)。

---
